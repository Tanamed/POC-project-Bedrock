# เอกสารการออกแบบ (Design): Project 01
## ระบบ AI วิเคราะห์เครื่องจักรขัดข้อง (AI-Powered Machine Breakdown Investigation)

อ้างอิง: `requirementP1.md` | สถานะ: ร่างสำหรับหารือทางเทคนิค (ยังไม่ได้ตรวจสอบกับนโยบาย tenant ของลูกค้า)

---

## 1. เป้าหมายการออกแบบ

| หลักการ | แนวทาง |
|---|---|
| ตอบ webhook เร็ว | API Gateway + Lambda ตรวจ signature แล้วใส่ SQS ทันที ไม่วิเคราะห์ใน request |
| ไม่สูญหาย ไม่ซ้ำ | SQS + DLQ (at-least-once) ร่วมกับ idempotency ด้วย DynamoDB conditional write |
| รอคนโดยไม่เปลืองทรัพยากร | Step Functions Standard + `waitForTaskToken` |
| AI ต้องมีหลักฐาน | RAG จาก Bedrock Knowledge Bases และผลลัพธ์เป็น structured JSON พร้อม citation |
| ความปลอดภัยเชิงปฏิบัติการ | สาเหตุเป็น "ชั่วคราว" จนกว่าคนยืนยัน ไม่มี tool ที่สั่งควบคุมเครื่องจักร |
| ตรวจสอบย้อนกลับได้ | เก็บทุกข้อความ รูป และ finding ผูกกับ Case ID |

## 2. สถาปัตยกรรมภาพรวม

```mermaid
flowchart LR
  T[ช่างเทคนิค ~20 คน<br/>LINE group] --> L[LINE Platform]
  L -->|Webhook POST| APIGW[API Gateway]
  APIGW --> RCV[Lambda: Webhook Receiver<br/>verify signature]
  RCV --> SQS[(SQS + DLQ)]
  SQS --> MP[Lambda: Message Processor<br/>dedup / download media / correlate case]
  MP --> DDB[(DynamoDB)]
  MP --> S3[(S3 evidence)]
  MP --> SFN[Step Functions Standard<br/>Case Workflow]
  SFN --> AGT[Lambda: Agent Invoker]
  AGT --> AC[Bedrock AgentCore<br/>custom agent]
  AC --> CL[Claude on Bedrock<br/>multimodal]
  AC --> KB[Bedrock Knowledge Bases]
  SP[SharePoint manuals] -->|sync| S3M[(S3 manuals)] --> KB
  SFN -->|ข้อมูลไม่พอ| PUSH[Lambda: LINE Push<br/>+ task token]
  PUSH --> L
  SFN -->|พอ| FIND[บันทึก findings]
  FIND --> DDB
  EB[EventBridge Scheduler<br/>daily / weekly] --> RPT[Step Functions: Report Workflow]
  RPT --> BR[Bedrock: สร้างรายงาน]
  RPT --> S3R[(S3 reports)]
  RPT --> GR[Lambda: Graph sendMail]
  GR --> MGR[Head Technical / Manager<br/>Microsoft 365]
```

เส้นทางหลัก 2 เส้น แยกจากกัน
1. **Case flow** ขับเคลื่อนด้วยเหตุการณ์ (event-driven) จาก LINE
2. **Report flow** ขับเคลื่อนด้วยตารางเวลา (EventBridge Scheduler)

## 3. รายละเอียดส่วนประกอบ

### 3.1 Intake (FR-01, FR-03)
- **API Gateway (HTTP API)** เปิด `POST /line/webhook`
- **Webhook Receiver Lambda**
  - ตรวจ header `X-Line-Signature` ด้วย HMAC-SHA256 ของ raw body กับ channel secret (ดึงจาก Secrets Manager และ cache ใน execution environment)
  - ถ้า signature ผิดให้ตอบ 401 และไม่ใส่คิว
  - ส่ง event แต่ละรายการเข้า SQS แล้วตอบ 200 ทันที
- ต้องส่ง raw body ไปตรวจ signature ก่อน parse JSON

### 3.2 Reliability (FR-04, NFR-02)
- **SQS Standard** + **DLQ** (`maxReceiveCount` เริ่มต้นที่ 5 ปรับได้)
- **Message Processor Lambda** (SQS trigger, ใช้ partial batch response)
  1. Dedup: `PutItem` ลงตาราง `ProcessedEvents` ด้วย `attribute_not_exists` โดยใช้ `webhookEventId` เป็นคีย์ (TTL ตามกำหนด)
  2. ดาวน์โหลดรูปจาก LINE Content API (ใช้ message id) เก็บใน S3
  3. Case correlation (ดูหัวข้อ 4)
  4. เริ่มหรือส่งสัญญาณต่อ Step Functions
- CloudWatch Alarm เมื่อ DLQ มีข้อความ (NFR-07)

### 3.3 Case Store (FR-05, NFR-05)
ดูโครงสร้างข้อมูลในหัวข้อ 5

### 3.4 Orchestration (FR-08 ถึง FR-11)
**Step Functions Standard** หนึ่ง execution ต่อหนึ่งเคส (ดูหัวข้อ 6) รับผิดชอบ branch, wait, timeout, escalation และ finalization

### 3.5 Agent / Model (FR-06, FR-07, FR-12)
- **Agent Invoker Lambda** เรียก Bedrock AgentCore agent พร้อมบริบทเคส (ข้อความ รูปจาก S3 ประวัติ)
- **Tools ที่อนุญาตให้ agent เรียก (allow-list)**
  | Tool | หน้าที่ |
  |---|---|
  | `search_knowledge` | ค้นคู่มือ/SOP/รหัสข้อผิดพลาดจาก Knowledge Base |
  | `search_case_history` | ค้นประวัติซ่อมบำรุงที่เกี่ยวข้อง |
  | `get_case_context` | อ่านข้อความและรูปของเคส |
  | `submit_assessment` | ส่งผลเป็น structured JSON (ไม่เขียนข้อมูลตรง) |
- **ไม่มี tool ที่สั่งงานอุปกรณ์** (NFR-01)
- **Claude (multimodal)** วิเคราะห์รูปและข้อความ ผลลัพธ์ต้องตรง schema ด้านล่าง

```json
{
  "caseId": "string",
  "sufficient": true,
  "missingInfo": [{"field": "string", "question": "string"}],
  "rootCauses": [
    {"hypothesis": "string", "confidence": "low|medium|high",
     "evidence": [{"type": "manual|history|photo|message", "ref": "string", "excerpt": "string"}]}
  ],
  "recommendedActions": [{"action": "string", "rationale": "string", "evidenceRefs": ["string"]}],
  "status": "PROVISIONAL"
}
```

Lambda ตรวจ schema และบังคับ `status = PROVISIONAL` ก่อนบันทึก ถ้า JSON ผิดรูปให้ retry จำกัดจำนวนครั้ง แล้ว escalate

### 3.6 Knowledge (FR-17)
- ซิงก์เอกสารจาก SharePoint ไป S3 ด้วย Lambda + Graph API (ตามตารางเวลา) แล้วสั่ง Knowledge Base ingestion
- เก็บ metadata ต่อเอกสาร: รุ่นเครื่อง เวอร์ชัน ภาษา แหล่งที่มา เพื่อ filter และ citation
- คุณภาพคู่มือ (สแกน/OCR) เป็นเงื่อนไขหลักของความแม่นยำ ต้องทดสอบกับตัวอย่างจริง

### 3.7 Reporting (FR-14 ถึง FR-16)
- **EventBridge Scheduler** ทริกเกอร์รายวันและรายสัปดาห์
- **Report Workflow (Step Functions)**: ดึงเคสในช่วงเวลา → Bedrock สรุป → ตรวจตัวเลขและลิงก์หลักฐาน → สร้าง HTML/PDF พร้อมรูป → เก็บ S3 → ส่งอีเมลด้วย Graph `sendMail` (หรือแนบ pre-signed link หากไฟล์ใหญ่)
- รายงานเก็บสถานะ `PENDING_REVIEW` จนกว่า Head Technical อนุมัติ

## 4. การจับคู่ข้อความกับเคส (Case Correlation)

| ลำดับ | เงื่อนไข | ผลลัพธ์ |
|---|---|---|
| 1 | ข้อความอ้าง Case ID (เช่นตอบกลับข้อความ push ของระบบ) หรือเป็น reply/quote ต่อข้อความของระบบ | ผูกกับเคสนั้น |
| 2 | ช่างคนเดียวกันมีเคสที่ `WAITING_FOR_TECHNICIAN` อยู่ | ผูกกับเคสนั้น |
| 3 | ไม่เข้าเงื่อนไข | เปิดเคสใหม่ (`NEW`) |

เมื่อกำกวม (เช่นช่างมีหลายเคสรอตอบ) ให้ระบบถามกลับให้ระบุ Case ID แทนการเดา

## 5. โครงสร้างข้อมูล

**DynamoDB** (On-Demand, เข้ารหัสด้วย KMS, เปิด PITR)

| ตาราง | Partition key | Sort key | ข้อมูลสำคัญ |
|---|---|---|---|
| `Cases` | `caseId` | - | `status`, `technicianId`, `machineId`, `createdAt`, `taskToken`, `waitDeadline`, `executionArn` |
| `CaseEvents` | `caseId` | `ts#eventId` | ประเภท (message/photo/system), ข้อความ, `s3Key`, `lineMessageId` |
| `Findings` | `caseId` | `version` | JSON ผลวิเคราะห์, `status`, `approvedBy`, `approvedAt` |
| `ProcessedEvents` | `webhookEventId` | - | `ttl` |
| `Technicians` | `lineUserId` | - | ชื่อ ทีม สถานะใช้งาน |

GSI: `Cases` ตาม `technicianId + status` (หาเคสที่รออยู่) และตาม `status + createdAt` (รายงาน)

**S3** (เปิด SSE-KMS, Block Public Access, Versioning)

| Prefix | เนื้อหา |
|---|---|
| `evidence/{caseId}/` | รูปและไฟล์จากช่าง |
| `manuals/` | คู่มือและ SOP สำหรับ Knowledge Base |
| `reports/{yyyy}/{mm}/` | รายงานที่สร้างแล้ว |

กำหนด lifecycle ตามนโยบายการเก็บรักษาข้อมูลที่ลูกค้าระบุ

## 6. Case Workflow (Step Functions Standard)

```mermaid
stateDiagram-v2
  [*] --> NEW
  NEW --> ANALYZING: เริ่ม execution
  ANALYZING --> WAITING_FOR_TECHNICIAN: ข้อมูลไม่พอ
  WAITING_FOR_TECHNICIAN --> ANALYZING: LINE reply (SendTaskSuccess)
  WAITING_FOR_TECHNICIAN --> ESCALATED: timeout
  ANALYZING --> FINDINGS_READY: ข้อมูลพอ
  FINDINGS_READY --> MANAGER_REVIEW
  MANAGER_REVIEW --> [*]
  ESCALATED --> MANAGER_REVIEW
```

ขั้นตอนใน execution
1. `AnalyzeCase` เรียก Agent Invoker
2. `Choice`: `sufficient == true` ไป `SaveFindings` มิฉะนั้นไป `AskTechnician`
3. `AskTechnician` ใช้ `lambda:invoke.waitForTaskToken` ส่ง LINE Push (ใส่ Case ID ในข้อความ) และบันทึก task token ใน `Cases`
4. เมื่อ Message Processor พบ reply ที่ตรงเคส เรียก `SendTaskSuccess` พร้อมข้อความ แล้ววนกลับ `AnalyzeCase`
5. `HeartbeatSeconds`/`TimeoutSeconds` กำหนดเวลารอ ถ้าหมดเวลาให้เตือนหนึ่งครั้ง แล้ว escalate ไปผู้จัดการ
6. จำกัดจำนวนรอบถามติดตามสูงสุด (ค่าเริ่มต้นเสนอ 3 รอบ) กัน loop ไม่จบ
7. `SaveFindings` เขียน `Findings` และเปลี่ยนสถานะเป็น `FINDINGS_READY`

Retry/Catch: ทุก task มี retry แบบ exponential backoff และ Catch ไปสถานะล้มเหลวที่แจ้งเตือนผู้ดูแล

## 7. การรวมระบบ (Integration)

| ระบบ | วิธีเชื่อมต่อ | หมายเหตุ |
|---|---|---|
| LINE Messaging API | Webhook รับ, Push API ส่ง, Content API ดึงรูป | ต้องมี LINE OA ที่เข้ากลุ่มได้ และตรวจ rate limit |
| Microsoft Graph | App-only (client credentials) `sendMail` | ต้องมี admin consent และจำกัดสิทธิ์ให้ mailbox ที่ใช้ส่งด้วย policy |
| SharePoint | Graph Drive API | อ่านอย่างเดียว ใช้ delta query |
| Bedrock | Claude, Knowledge Bases, AgentCore | ตรวจความพร้อมในภูมิภาคก่อน |

## 8. ความปลอดภัย

| หัวข้อ | แนวทาง |
|---|---|
| Secrets | LINE channel secret/token และ Graph client secret ใน Secrets Manager |
| IAM | แยก role ต่อ Lambda ใช้สิทธิ์ขั้นต่ำ ระบุ resource ARN |
| เข้ารหัส | KMS (customer managed key) สำหรับ S3, DynamoDB, SQS, CloudWatch Logs |
| เครือข่าย | API Gateway เปิดสาธารณะเฉพาะ webhook ใช้ WAF และ throttling |
| ข้อมูลส่วนบุคคล | ภาพและข้อความอาจมีข้อมูลบุคคล ต้องกำหนดการเก็บรักษาและสิทธิ์ตาม PDPA |
| Prompt injection | ข้อความจากช่างและเนื้อหาเอกสารถือเป็นข้อมูล ไม่ใช่คำสั่ง จำกัด tool แบบ allow-list ตรวจ output ด้วย schema |
| Guardrails | ใช้ Bedrock Guardrails ตามความเหมาะสม และบังคับ `PROVISIONAL` |

## 9. การเฝ้าระวังและการปฏิบัติการ

- **Metrics**: ความลึกคิว อายุข้อความเก่าสุด จำนวนข้อความใน DLQ เวลาตั้งแต่รับข้อความถึงตอบครั้งแรก จำนวน execution ล้มเหลว ค่า token ของ Bedrock
- **Alarms**: DLQ > 0, execution failed, Lambda error rate, Graph/LINE 4xx-5xx
- **Logging**: structured JSON ที่มี `caseId` และ `correlationId` ห้ามบันทึก secret
- **X-Ray/Tracing** เปิดที่ Lambda และ Step Functions
- **IaC**: เสนอ AWS CDK หรือ Terraform (ยืนยันกับทีม) แยก environment dev/prod

## 10. ความสอดคล้องกับ Requirement

| Requirement | ส่วนที่รองรับ |
|---|---|
| FR-01, FR-03 | 3.1 |
| FR-02 (อีเมลช่องทางเสริม) | **ยังไม่อยู่ในแผนภาพสถาปัตยกรรม** เสนอเพิ่ม Graph mail delta sync แบบเดียวกับ Project 2 หากลูกค้ายืนยัน |
| FR-04, FR-05 | 3.2, 4, 5 |
| FR-06 ถึง FR-13 | 3.5, 6 |
| FR-14 ถึง FR-16 | 3.7 |
| FR-17 | 3.6 |
| NFR-01 | 3.5, 8 |
| NFR-02 | 3.2 |
| NFR-04 | 8 |
| NFR-07 | 9 |

## 11. ประเด็นเปิดและความเสี่ยง

| ความเสี่ยง/ประเด็น | ผลกระทบ | แนวทาง |
|---|---|---|
| ต้องมี LINE OA ที่อ่านข้อความในกลุ่มได้ | ระบบรับข้อมูลไม่ได้ | ยืนยันสิทธิ์ตั้งแต่ต้น |
| คุณภาพคู่มือ (OCR/ภาษา) | RAG ตอบไม่แม่น | ทดสอบ retrieval กับชุดคำถามจริง |
| เป้าหมาย latency ยังไม่กำหนด | เลือกโมเดล/ขนาดไม่ได้ | ตกลง SLA แล้ววัดด้วย PoC |
| การจับคู่เคสผิด | ข้อมูลปนเคส | ถามยืนยัน Case ID เมื่อกำกวม |
| Hallucination | ให้คำแนะนำผิด | บังคับ citation, `PROVISIONAL`, คนยืนยัน |
| แหล่งประวัติซ่อมบำรุง | ไม่ทราบรูปแบบ/ที่เก็บ | ระบุแหล่งข้อมูลและวิธีนำเข้า |
| นโยบาย tenant ของลูกค้า | อาจบล็อก Graph/SharePoint | ตรวจสอบกับทีมไอที |
| ภูมิภาค ap-southeast-7 | บริการ Bedrock/AgentCore อาจไม่พร้อม | ตรวจสอบแล้ว fallback เป็น ap-southeast-1 |
| ต้นทุน | ยังไม่ประเมิน | จัดทำแยกด้วย Pricing Calculator ตามกฎ pricing-rules |
