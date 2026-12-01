# เอกสารการออกแบบ (Design): Project 02
## ระบบ AI ติดตามความคืบหน้าโครงการ (AI-Powered Project Progress Tracking)

อ้างอิง: `requirementP2.md` | สถานะ: ร่างสำหรับหารือทางเทคนิค (สิทธิ์ข้อมูลและกฎ stage ต้องยืนยัน)

---

## 1. เป้าหมายการออกแบบ

| หลักการ | แนวทาง |
|---|---|
| AI สกัดข้อเท็จจริง กฎคำนวณตัวเลข | Bedrock ออก structured JSON ส่วน Lambda (deterministic) คำนวณ % ความคืบหน้า |
| ไม่แต่งตัวเลข | ไม่มีกฎ/น้ำหนัก ให้รายงาน "Not Quantified" |
| สองช่องทาง หนึ่งคิว | LINE (event) และอีเมล (hourly delta) เข้า SQS เดียวกัน |
| สืบย้อนได้ | ทุก update เก็บ source reference และใช้ idempotency key |
| ข้อมูลกำกวมต้องถึงคน | Exceptions เข้า manual review |

## 2. สถาปัตยกรรมภาพรวม

```mermaid
flowchart TB
  subgraph ING[1 Ingestion]
    LINE[LINE Group] --> APIGW[API Gateway] --> RCV[Lambda Receiver<br/>verify / enqueue]
    O365[M365 mailbox] --> EBH[EventBridge hourly] --> SYNC[Lambda + Graph delta query]
  end
  RCV --> Q[(SQS + DLQ)]
  SYNC --> Q
  subgraph PRC[2 Processing]
    Q --> MP[Lambda Message Processor<br/>dedup / map project-task / download]
    MP --> DDB[(DynamoDB)]
    MP --> S3[(S3)]
    PM[Project Master Sync<br/>Excel / SharePoint via Graph] --> DDB
  end
  subgraph DAY[3 Daily batch]
    EBD[EventBridge Scheduler daily] --> ORC[Lambda Orchestrator]
    ORC --> BR[Bedrock Claude<br/>extract JSON]
    BR --> RULE[Lambda Business Rules<br/>stage / weighted progress]
    RULE --> SNAP[(DynamoDB Daily Snapshot)]
    RULE --> EXC[(Exceptions)]
  end
  subgraph REP[4 Report]
    SNAP --> RB[Lambda + Bedrock Report]
    RB --> VAL[Report Validation]
    VAL --> S3R[(S3 report + evidence)]
    S3R --> GR[Graph sendMail] --> MGR[Manager / Stakeholders]
  end
  DDB --> ORC
```

## 3. รายละเอียดส่วนประกอบ

### 3.1 Ingestion (FR-01, FR-02, FR-03)
**LINE**
- API Gateway HTTP API + Receiver Lambda ตรวจ `X-Line-Signature` (HMAC-SHA256 ของ raw body) แล้วส่งเข้า SQS และตอบ 200 ทันที

**อีเมล M365**
- EventBridge ทริกเกอร์ทุกชั่วโมง → Lambda เรียก Graph **delta query** ของ mailbox/โฟลเดอร์ที่กำหนด
- เก็บ `deltaLink` ใน DynamoDB (ตาราง `SyncState`) อัปเดตหลังส่งเข้าคิวสำเร็จ เพื่อไม่ให้ข้อมูลหาย
- ดึงรายละเอียดอีเมลและไฟล์แนบ (ไฟล์ใหญ่ใช้ upload session/ดาวน์โหลดแบบ streaming) แล้วส่งเข้า SQS เป็นข้อความที่อ้างอิง `messageId`
- ต้องจำกัดสิทธิ์ Graph ให้เข้าถึงเฉพาะ mailbox ที่ระบุ (Exchange application access policy หรือ RBAC for Applications ตามที่ tenant รองรับ)

**รูปแบบข้อความมาตรฐานในคิว**
```json
{
  "source": "LINE | EMAIL",
  "sourceMessageId": "string",
  "receivedAt": "ISO-8601",
  "sender": {"id": "string", "displayName": "string"},
  "text": "string",
  "attachments": [{"name": "string", "contentType": "string", "ref": "string"}]
}
```

### 3.2 Processing (FR-04, FR-05)
**Message Processor (SQS trigger, partial batch response)**
1. Idempotency: conditional put ที่ `source#sourceMessageId`
2. ดาวน์โหลดรูปและไฟล์แนบ เก็บ S3 `updates/{yyyy}/{mm}/{dd}/{updateId}/...`
3. จับคู่ project/task (ดูหัวข้อ 4)
4. เขียน `Updates` สถานะ `MAPPED` หรือ `UNMAPPED`

**Project Master Sync (FR-06)**
- Lambda ตามตารางเวลา อ่าน Excel/SharePoint ผ่าน Graph และ upsert ลง `Projects`, `Tasks`, `Milestones`
- ตรวจ schema ของไฟล์ ถ้าผิดรูปให้หยุดและแจ้งเตือน ไม่เขียนทับข้อมูลดี

### 3.3 การจับคู่ Project/Task (FR-04)
ลำดับความเชื่อถือ
1. รหัสโครงการ/task ที่ระบุตรงในข้อความหรือหัวเรื่องอีเมล (regex ตามรูปแบบรหัสที่ลูกค้ากำหนด)
2. ชื่อโครงการ/ไซต์ที่ตรงกับ project master (fuzzy ในเกณฑ์ที่กำหนด)
3. บริบทผู้ส่ง (โครงการที่ผู้ส่งรับผิดชอบ)
4. ไม่มั่นใจ → `UNMAPPED` เข้า Exceptions (ไม่เดา)

เกณฑ์ความมั่นใจและรูปแบบรหัสเป็นค่าที่ต้องยืนยันกับลูกค้า

### 3.4 Daily Batch (FR-07 ถึง FR-14)
```mermaid
sequenceDiagram
  participant S as EventBridge Scheduler
  participant O as Lambda Orchestrator
  participant D as DynamoDB
  participant B as Bedrock Claude
  participant R as Lambda Business Rules
  S->>O: ทริกเกอร์รายวัน (cutoff TBD)
  O->>D: โหลด updates ตั้งแต่ cutoff ก่อนหน้า + master + snapshot เมื่อวาน
  O->>B: ส่งทีละโครงการ (chunk) ขอ JSON
  B-->>O: structured task changes + evidence + uncertainty
  O->>R: ตรวจ ID / stage / milestone
  R->>D: เขียน snapshot วันนี้ + exceptions
```

- งานรายวันควรใช้ **Step Functions (Standard) ที่มี Map state** ต่อโครงการ เพื่อให้ retry รายโครงการ ไม่ต้องรันใหม่ทั้งชุด (ข้อเสนอ แทน Lambda เดียว เพราะ Lambda มีเวลาสูงสุด 15 นาทีและ context โมเดลมีขีดจำกัด) ตัดสินใจขั้นสุดท้ายหลังทราบปริมาณข้อมูล
- ส่ง Bedrock ทีละโครงการ พร้อมข้อมูลหลักของโครงการ (รายการ task/milestone ที่ถูกต้อง) เพื่อให้ผลลัพธ์ผูกกับ ID จริง

**Schema ผลลัพธ์จาก Claude (FR-09)**
```json
{
  "projectId": "string",
  "taskChanges": [{
    "taskId": "string",
    "change": "COMPLETED | IN_PROGRESS | BLOCKED | DELAYED | NEW_ISSUE",
    "milestoneId": "string|null",
    "evidence": [{"updateId": "string", "excerpt": "string"}],
    "uncertain": false
  }],
  "blockers": [{"description": "string", "evidence": ["updateId"]}],
  "risks": [{"description": "string", "severity": "LOW|MEDIUM|HIGH", "evidence": ["updateId"]}],
  "unmappedItems": [{"updateId": "string", "reason": "string"}]
}
```
ห้ามมีฟิลด์เปอร์เซ็นต์ในสคีมา และ Lambda ปฏิเสธผลลัพธ์ที่มีฟิลด์นอก schema

### 3.5 Business Rules และการคำนวณ (FR-10 ถึง FR-12)
- ตรวจ `taskId`, `milestoneId` ว่ามีอยู่จริง ผลลัพธ์ที่อ้าง ID ไม่มีอยู่ → Exceptions
- ถ้าหลักฐานของ milestone เดียวกันขัดแย้ง (เช่นฝ่ายหนึ่งว่าเสร็จ อีกฝ่ายว่ายังค้าง) → Exceptions `CONFLICT`
- การเปลี่ยน stage อิงตามตาราง transition ที่อนุมัติ (ค่าที่ลูกค้ากำหนด)
- **สูตร:** `Progress % = Σ weight ของ milestone ที่สถานะ COMPLETED และ approved`
- ถ้าโครงการไม่มี milestone/weight ที่อนุมัติ ให้ `progress = "Not Quantified"`
- ตรวจว่าผลรวมน้ำหนักของโครงการเท่ากับ 100 (หรือค่าที่ตกลง) ถ้าไม่ตรง ให้ถือว่า `Not Quantified` และแจ้งเตือน
- milestone จะเป็น `COMPLETED` ได้เมื่อมีหลักฐานตามเกณฑ์ (ผู้รับรอง/ไฟล์) ที่ตกลงกัน ไม่ใช่เพียงคำกล่าวของ AI (ระบุเกณฑ์ที่ต้องยืนยัน)

### 3.6 Report (FR-15 ถึง FR-17)
1. ดึง snapshot วันนี้ + เมื่อวาน คำนวณ delta ด้วยโค้ด
2. Bedrock เขียนข้อความบรรยาย (สรุป blocker แนวโน้ม next action) **จากตัวเลขที่ส่งให้ ห้ามคิดตัวเลขเอง**
3. **Report Validation**: เทียบตัวเลขในรายงานกับ snapshot, ตรวจว่าทุกลิงก์หลักฐานมีอยู่จริงใน S3, ตรวจว่ามี section ครบ ถ้าไม่ผ่านให้ regenerate จำกัดจำนวนครั้ง หากยังไม่ผ่านให้ส่งแจ้งผู้ดูแลแทนการส่งรายงานผิด
4. เก็บรายงานและหลักฐานใน S3 แล้วส่งอีเมลผ่าน Graph `sendMail` (ไฟล์ใหญ่ใช้ pre-signed URL ที่มีอายุจำกัด)
5. ส่วน "Exceptions ที่รอตรวจสอบ" แสดงในรายงานเสมอ

## 4. โครงสร้างข้อมูล

**DynamoDB** (On-Demand, KMS, PITR)

| ตาราง | PK | SK | ข้อมูลสำคัญ |
|---|---|---|---|
| `Projects` | `projectId` | - | ชื่อ สถานะ stage ผู้รับผิดชอบ |
| `Tasks` | `projectId` | `taskId` | ชื่อ ผู้รับผิดชอบ สถานะ |
| `Milestones` | `projectId` | `milestoneId` | `weight`, `status`, `approved`, `completedAt` |
| `Updates` | `updateId` (หรือ `source#sourceMessageId`) | - | แหล่งที่มา ข้อความ `s3Refs` `mappingStatus` `projectId` `taskId` `receivedAt` |
| `Snapshots` | `projectId` | `date` | stage, progress (ตัวเลขหรือ `Not Quantified`), tasks สรุป, blockers, risks |
| `Exceptions` | `exceptionId` | - | ประเภท (`UNMAPPED`/`CONFLICT`/`INCOMPLETE`) `updateId` owner สถานะ |
| `SyncState` | `syncName` | - | `deltaLink`, `lastRunAt` |

GSI: `Updates` ตาม `projectId + receivedAt` และ `mappingStatus + receivedAt`

**S3**: `updates/` (ไฟล์ต้นทาง) `reports/{date}/` (รายงานและหลักฐาน) เข้ารหัส SSE-KMS, Block Public Access

## 5. Idempotency และความทนทาน

| จุด | กลไก |
|---|---|
| LINE webhook ซ้ำ | `webhookEventId` conditional put |
| อีเมลซ้ำจาก delta | key `EMAIL#messageId` |
| รันรายวันซ้ำ | key `projectId#date` สำหรับ snapshot (upsert) และตรวจสถานะรายงานก่อนส่ง เพื่อไม่ส่งอีเมลซ้ำ |
| Delta token | อัปเดตหลังเข้าคิวสำเร็จเท่านั้น |
| ล้มเหลวบางโครงการ | Map state แยก retry และรายงานระบุโครงการที่ประมวลผลไม่สำเร็จ |

## 6. ความปลอดภัย

| หัวข้อ | แนวทาง |
|---|---|
| Secrets | LINE secret/token, Graph client secret/certificate ใน Secrets Manager |
| Microsoft Entra ID | App registration แบบ application permissions ขอเท่าที่จำเป็น (Mail.Read, Mail.Send, Sites/Files ที่อ่านได้) และจำกัดขอบเขตด้วย policy |
| IAM | role แยกต่อ Lambda สิทธิ์ขั้นต่ำ |
| KMS | เข้ารหัส S3, DynamoDB, SQS, Logs |
| เครือข่าย | WAF + throttling ที่ API Gateway |
| Prompt injection | อีเมลและข้อความเป็นข้อมูล ไม่ใช่คำสั่ง Bedrock ไม่มี tool, ผลลัพธ์ตรวจด้วย schema |
| ข้อมูลส่วนบุคคล | ตรวจ PDPA และกำหนดระยะเวลาเก็บข้อมูล |

## 7. การเฝ้าระวัง

- Metrics: ความลึกคิว, DLQ, จำนวน update ต่อวัน, อัตรา `UNMAPPED`, จำนวน exceptions, เวลารัน batch, ความสำเร็จของการส่งอีเมล, token ของ Bedrock
- Alarms: DLQ > 0, batch ล้มเหลว, รายงานไม่ถูกส่งภายในเวลาที่กำหนด, Graph auth ล้มเหลว
- Logging: structured JSON พร้อม `updateId`/`projectId`

## 8. ความสอดคล้องกับ Requirement

| Requirement | ส่วนที่รองรับ |
|---|---|
| FR-01 ถึง FR-03 | 3.1 |
| FR-04, FR-05 | 3.2, 3.3 |
| FR-06 | 3.2 |
| FR-07, FR-08 | 3.4 |
| FR-09 | 3.4 (schema) |
| FR-10 ถึง FR-12 | 3.5 |
| FR-13, FR-14 | 3.5, 4 |
| FR-15 ถึง FR-17 | 3.6 |
| NFR-01 | 3.4, 3.5 |
| NFR-02 | 5 |
| NFR-04 | 6 |

## 9. ประเด็นเปิดและความเสี่ยง

| ประเด็น | ผลกระทบ | แนวทาง |
|---|---|---|
| เวลา data cutoff และเวลาส่งรายงาน | กำหนด schedule ไม่ได้ | ตกลงกับลูกค้า |
| น้ำหนัก milestone และนิยาม stage | คำนวณความคืบหน้าไม่ได้ | ได้รับอนุมัติก่อนใช้งาน ไม่งั้นแสดง Not Quantified |
| จำนวนผู้ใช้และปริมาณข้อความ | ประเมินขนาดและต้นทุนไม่ได้ | เก็บข้อมูลจริงใน PoC |
| Exception owner | ไม่มีคนตรวจ | ระบุตัวบุคคลและ SLA |
| รูปแบบ project master | parse ผิด | ตกลง template ของ Excel/SharePoint |
| สิทธิ์ Graph mailbox | อ่าน/ส่งเมลไม่ได้ | ขอ admin consent และ policy จำกัด mailbox |
| อีเมลที่ไม่เกี่ยวข้องกับโครงการ | ข้อมูลรบกวนและความเป็นส่วนตัว | กรองด้วย folder/ผู้ส่ง/หัวเรื่อง |
| ภาษาของข้อความ (ไทย/อังกฤษ/ญี่ปุ่น) | สกัดผิด | ทดสอบ extraction ทุกภาษาที่ใช้จริง |
| ภูมิภาค ap-southeast-7 | บริการอาจไม่พร้อม | ตรวจแล้ว fallback เป็น ap-southeast-1 |
| ต้นทุน | ยังไม่ประเมิน | จัดทำแยกด้วย Pricing Calculator ตามกฎ pricing-rules |
