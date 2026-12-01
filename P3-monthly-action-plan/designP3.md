# เอกสารการออกแบบ (Design): Project 03
## ระบบ AI สร้างงานนำเสนอ Monthly Action Plan (AI-Powered Monthly Action Plan Presentation)

อ้างอิง: `requirementP3.md` | สถานะ: ร่างสำหรับหารือทางเทคนิค (รอตรวจสอบ M365 tenant ข้อมูล และ template ของลูกค้า)

---

## 1. เป้าหมายการออกแบบ

| หลักการ | แนวทาง |
|---|---|
| ลดงานรวบรวมรายเดือน | ซิงก์ Teams/SharePoint ทุกชั่วโมง แล้วสร้างฉบับร่าง PPTX ให้ |
| ติดตามเชิงรุก | Step Functions วนตรวจสถานะ ส่งเตือนผ่าน Teams bot/อีเมล จนครบหรือถึง deadline |
| AI ไม่แตะไฟล์ PPTX ตรง | Bedrock ออก structured slide data ตรวจสอบแล้ว โค้ด (python-pptx) เติมลง template |
| มนุษย์ตรวจก่อนเผยแพร่ | ไฟล์เป็นฉบับร่างใน SharePoint จนกว่าผู้จัดการอนุมัติ |
| สืบย้อนจากสไลด์ถึงต้นทาง | ทุกสไลด์เก็บ source reference |

## 2. สถาปัตยกรรมภาพรวม

```mermaid
flowchart TB
  subgraph SRC[Sources]
    TM[Teams chat<br/>~3 engineers]
    SPL[SharePoint library<br/>Excel / photos / PPT template]
  end
  subgraph ING[1 Ingestion]
    EBH[EventBridge hourly] --> SYNC[Lambda + Graph API]
    TM --> SYNC
    SPL --> SYNC
    SYNC --> Q[(SQS + DLQ)] --> NORM[Lambda Normalize<br/>dedup / map owner-project-action]
  end
  subgraph DATA[2 Data]
    NORM --> DDB[(DynamoDB)]
    NORM --> S3[(S3)]
    NORM --> DQ{Data Quality Gate}
    DQ -->|ผ่าน| DS[Monthly Dataset]
    DQ -->|ไม่ผ่าน| EXC[(Exception records)]
  end
  subgraph WF[3 Monthly workflow]
    EBM[EventBridge monthly<br/>deadline + reminder schedule] --> SFN[Step Functions Standard]
    SFN --> BR[Bedrock Claude]
    SFN --> BOT[Teams Bot / Email reminder]
    BOT -->|reply| SFN
  end
  subgraph PPT[4 Presentation]
    BR --> SD[Structured Slide Data + validation]
    SD --> GEN[PPTX Generator<br/>Lambda python-pptx / ECS optional]
    GEN --> UP[SharePoint upload via Graph<br/>versioned draft]
    UP --> MR[Manager Review]
  end
  DS --> SFN
```

## 3. รายละเอียดส่วนประกอบ

### 3.1 Ingestion (FR-01 ถึง FR-04)
- **EventBridge (hourly)** เรียก Sync Lambda
- **Teams**: อ่านข้อความผ่าน Graph จาก chat/channel ที่กำหนดเท่านั้น (รายการ ID ตั้งใน config) ใช้ delta หรือ `lastModifiedDateTime` เพื่อดึงเฉพาะส่วนใหม่ เก็บ cursor ใน `SyncState`
- **SharePoint**: ใช้ Graph Drive delta สำหรับโฟลเดอร์ที่กำหนด (Excel, รูป before/after, template) เก็บ `eTag/cTag` เพื่อตรวจว่าไฟล์เปลี่ยน
- ส่งเหตุการณ์ที่พบเข้า SQS + DLQ → **Normalize Lambda**
  - dedup ด้วย `sourceId + version`
  - จับคู่ owner/project/action (หัวข้อ 4)
  - ดาวน์โหลดไฟล์ไป S3 และเก็บ snapshot ต้นทาง
- จำกัดขอบเขตข้อมูลด้วยรายการที่กำหนดและเดือนรายงาน (FR-02)

> **ข้อควรระวัง:** การอ่านข้อความ Teams ผ่าน Graph ใช้สิทธิ์ระดับสูง (เช่น `Chat.Read.All`/`ChatMessage.Read.All` แบบ application) และ API บางส่วนมีข้อกำหนดการเข้าถึงข้อมูลที่ได้รับการปกป้องของ Microsoft ต้องยืนยันความเป็นไปได้ใน tenant ของลูกค้า ก่อนเริ่มพัฒนา ทางเลือกคือให้วิศวกรโพสต์ใน channel เฉพาะ หรือใช้ delegated permission ตามที่นโยบายอนุญาต

### 3.2 การจับคู่ Owner / Project / Action (FR-04)
1. ผู้ส่งข้อความ (Entra user id) → เจ้าของ
2. แท็ก/รหัสโครงการในข้อความหรือชื่อไฟล์/ชีต → โครงการ
3. หัวข้อหรือรายการ action ในไฟล์ Excel → action
4. ไม่แน่ใจ → Data Quality Gate สร้าง exception (ไม่เดา)

### 3.3 Data Quality Gate (FR-06, FR-07)
ตรวจและสร้าง exception record เมื่อ
- งานจับคู่เจ้าของ/โครงการไม่ได้
- ไม่มีหลักฐาน (รูป before/after หรือข้อมูล Excel) สำหรับรายการที่ต้องมี
- Excel ผิดรูป (ไม่ตรง schema ที่ตกลง)
- ข้อมูลขัดแย้งระหว่างแชทกับ Excel

Monthly Dataset ประกอบด้วยเฉพาะข้อมูลที่ผ่านเกณฑ์ พร้อม reference ต้นทาง รายการ exception ที่ยังไม่แก้จะแสดงเป็น "ข้อมูลยังไม่ครบ" ในสไลด์ ไม่ถูกซ่อน

### 3.4 Monthly Workflow (FR-08 ถึง FR-13)
```mermaid
stateDiagram-v2
  [*] --> COLLECTING
  COLLECTING --> FOLLOW_UP_PENDING: ถึงรอบตรวจ และมีผู้ไม่ส่งข้อมูล
  COLLECTING --> CONTENT_READY: ข้อมูลครบ
  FOLLOW_UP_PENDING --> WAITING_FOR_REPLY: ส่งเตือน
  WAITING_FOR_REPLY --> COLLECTING: ได้คำตอบ (resume)
  WAITING_FOR_REPLY --> FOLLOW_UP_PENDING: ครบรอบเตือนถัดไป
  WAITING_FOR_REPLY --> CONTENT_READY: ถึง deadline (รายการค้าง flag ไว้)
  CONTENT_READY --> PPTX_DRAFT
  PPTX_DRAFT --> MANAGER_REVIEW
  MANAGER_REVIEW --> PPTX_DRAFT: ขอแก้ไข
  MANAGER_REVIEW --> [*]: อนุมัติ
```

รายละเอียด
1. **EventBridge Scheduler (monthly)** สร้าง schedule ชุดหนึ่งต่อรอบรายงาน: เริ่มรอบ, จุดเตือน, deadline
2. **Step Functions Standard** หนึ่ง execution ต่อ (เดือนรายงาน) เก็บ `reportMonth` เป็น idempotency key
3. **ตรวจสถานะการส่ง**: เทียบรายการที่ต้องมีต่อวิศวกรกับข้อมูลใน `SubmissionStatus`
4. **ส่งเตือน**: ใช้ Teams bot (proactive message) เป็นหลัก และอีเมล (Graph `sendMail`) เป็นทางสำรอง ตามที่ลูกค้ายืนยัน
   - บันทึกการเตือนใน `Reminders` (ครั้งที่ ช่องทาง เวลา) เพื่อไม่เตือนถี่เกินไป
   - ใช้ `waitForTaskToken` เมื่อรอคำตอบ โดยเก็บ token ใน DynamoDB
5. **Reply resumes the same cycle**: Bot webhook (Bot Framework endpoint ผ่าน API Gateway + Lambda) ตรวจ token ของ Bot Framework แล้วจับคู่คำตอบกับ reminder → `SendTaskSuccess` หรือ ซิงก์รอบถัดไปเก็บข้อมูลใหม่
6. **Deadline**: เมื่อถึงกำหนด ให้ปิดการรอ รายการที่ยังไม่ครบถูก flag ในสไลด์และใน manager review
7. **Bedrock Claude**: สรุปอัปเดต วิเคราะห์งานค้าง ความเสี่ยง และ next action จาก Monthly Dataset ทีละโครงการ (หลีกเลี่ยง context ใหญ่เกินไป) แล้วออกเป็น structured slide data

### 3.5 Structured Slide Data (FR-13, FR-14, FR-18)
```json
{
  "reportMonth": "2025-01",
  "slides": [{
    "slideId": "string",
    "layout": "TITLE | SUMMARY | PROJECT_STATUS | CHART | PHOTO_COMPARE | ACTION_TABLE | RISK",
    "title": "string",
    "bullets": ["string"],
    "table": {"columns": ["string"], "rows": [["string"]]},
    "chart": {"type": "bar|line|pie", "series": [{"name": "string", "values": [0]}], "categories": ["string"]},
    "images": [{"s3Key": "string", "caption": "string", "role": "BEFORE|AFTER"}],
    "sources": [{"type": "TEAMS|EXCEL|PHOTO", "ref": "string"}],
    "flags": ["MISSING_UPDATE|UNVERIFIED"]
  }]
}
```
ตัวตรวจสอบ (Validator Lambda)
- ตรวจตาม schema และว่า `layout` มีใน template
- ตัวเลขและตารางที่มาจาก Excel ต้องตรงกับข้อมูลต้นทาง (ดึงจาก Excel ด้วยโค้ด ไม่ให้โมเดลพิมพ์ตัวเลขเอง)
- ทุกสไลด์ต้องมี `sources` อย่างน้อย 1 รายการ ยกเว้นสไลด์โครงสร้างล้วน
- จำกัดความยาวข้อความต่อ placeholder เพื่อกัน overflow
- รูป `BEFORE/AFTER` ต้องมีครบคู่ ไม่งั้น flag

### 3.6 PPTX Generator (FR-15)
- **python-pptx** ใน Lambda (container image หรือ layer) โหลด template จาก S3 และเติมข้อมูล
- สร้าง mapping ระหว่าง `layout` ในสคีมากับ slide layout/placeholder ของ template (ตั้งค่าครั้งเดียวหลังได้ template จริง)
- กราฟ: ใช้ native chart ของ python-pptx เพื่อให้ผู้ใช้แก้ไขต่อใน PowerPoint ได้
- รูป: ปรับขนาดและคงสัดส่วน ใส่ใน placeholder ที่กำหนด
- **ข้อจำกัดของ Lambda:** ไฟล์ ~50 สไลด์พร้อมรูปอาจมีขนาดและเวลาประมวลผลสูง ต้องกำหนดหน่วยความจำและ ephemeral storage ให้พอ หากเกินขีดจำกัดหรือต้องการ render ตรวจภาพ (เช่นแปลงเป็น PDF/ภาพด้วย LibreOffice) ให้ย้ายไป **ECS Fargate task** ตามที่เสนอเป็นทางเลือก
- **ตรวจ layout:** เรนเดอร์ตัวอย่างเป็นภาพเพื่อตรวจ overflow ใน PoC และทดสอบกับ template จริงของลูกค้า (NFR-03)

### 3.7 SharePoint Publish และ Manager Review (FR-16, FR-17)
- อัปโหลดไป library/โฟลเดอร์ `Drafts` ผ่าน Graph (ไฟล์ใหญ่ใช้ upload session) ตั้งชื่อ `ActionPlan_{reportMonth}_v{n}.pptx` ให้ SharePoint versioning ทำงาน
- ส่งแจ้งผู้จัดการ (Teams/Adaptive Card หรืออีเมล) พร้อมลิงก์ ปุ่ม Approve / Request changes
- **Approve**: ย้ายหรือทำเครื่องหมายเป็นไฟล์สุดท้ายตามกระบวนการที่ตกลง (ระบบไม่เผยแพร่เอง)
- **Request changes**: ผู้จัดการระบุความเห็น → workflow สร้างเวอร์ชันถัดไป (กลับ `PPTX_DRAFT`) ตามจำนวนรอบที่ตกลง
- ผลการอนุมัติบันทึกใน `Reports`

## 4. โครงสร้างข้อมูล

**DynamoDB** (On-Demand, KMS, PITR)

| ตาราง | PK | SK | ข้อมูลสำคัญ |
|---|---|---|---|
| `Engineers` | `engineerId` (Entra user id) | - | ชื่อ Teams user/chat id อีเมล |
| `Projects` | `projectId` | - | ชื่อ เจ้าของ |
| `Items` (action/task) | `reportMonth#projectId` | `itemId` | ชื่อ เจ้าของ สถานะ ข้อมูลต้นทาง |
| `SubmissionStatus` | `reportMonth` | `engineerId#requirement` | `received`, `receivedAt`, `sourceRef` |
| `Reminders` | `reportMonth` | `engineerId#seq` | ช่องทาง เวลาส่ง `taskToken` สถานะ |
| `Exceptions` | `reportMonth` | `exceptionId` | ประเภท รายละเอียด สถานะ |
| `Reports` | `reportMonth` | `version` | `s3Key`, `sharePointUrl`, สถานะ (`DRAFT`/`APPROVED`/`REVISION_REQUESTED`), ผู้อนุมัติ |
| `SyncState` | `syncName` | - | delta/cursor |
| `Processed` | `sourceId#version` | - | `ttl` |

**S3** (SSE-KMS, Versioning, Block Public Access)

| Prefix | เนื้อหา |
|---|---|
| `source/{reportMonth}/` | snapshot Excel และข้อความที่ดึงมา |
| `media/{reportMonth}/` | รูปภาพ |
| `templates/` | template PPTX และ layout mapping |
| `output/{reportMonth}/` | ไฟล์ PPTX ที่สร้าง |

## 5. ความปลอดภัย

| หัวข้อ | แนวทาง |
|---|---|
| Entra ID | App registration ขอสิทธิ์เท่าที่จำเป็นและแยกการอ่าน Teams, SharePoint, ส่งเมล; ใช้ certificate แทน secret หากทำได้ |
| Teams Bot | ลงทะเบียน bot (Azure Bot / Entra app) ตรวจ JWT ของ Bot Framework ทุก request |
| Secrets | Secrets Manager, หมุนเวียนตามนโยบาย |
| IAM | role แยกต่อ Lambda สิทธิ์ขั้นต่ำ |
| KMS | เข้ารหัส S3, DynamoDB, SQS, Logs |
| Prompt injection | เนื้อหาแชทและไฟล์เป็นข้อมูล ไม่ใช่คำสั่ง Bedrock ไม่มี tool, ผลลัพธ์ตรวจด้วย schema |
| การควบคุมการเผยแพร่ | ระบบอัปโหลดเฉพาะ Drafts ห้ามเขียนไปโฟลเดอร์สำหรับผู้บริหารโดยตรง |
| ข้อมูลส่วนบุคคล | กำหนดขอบเขตแชทที่อ่าน ระยะเวลาเก็บ และแจ้งผู้ใช้ตามนโยบาย/PDPA |

## 6. การเฝ้าระวัง

- Metrics: ความลึกคิว, DLQ, จำนวน exception, อัตราการตอบเตือน, เวลาถึงข้อมูลครบ, เวลาสร้าง PPTX, ขนาดไฟล์, ค่า token ของ Bedrock
- Alarms: DLQ > 0, execution ล้มเหลว, Graph/Bot auth ล้มเหลว, สร้าง PPTX ไม่สำเร็จ, ใกล้ deadline แต่ข้อมูลยังขาด (แจ้งผู้จัดการ)
- Logging: structured JSON พร้อม `reportMonth` และ `correlationId`

## 7. ความสอดคล้องกับ Requirement

| Requirement | ส่วนที่รองรับ |
|---|---|
| FR-01 ถึง FR-04 | 3.1, 3.2 |
| FR-05 | 4 |
| FR-06, FR-07 | 3.3 |
| FR-08 ถึง FR-12 | 3.4 |
| FR-13, FR-14 | 3.4, 3.5 |
| FR-15 | 3.6 |
| FR-16, FR-17 | 3.7 |
| FR-18 | 3.5 (`sources`) |
| NFR-01 | 3.5 |
| NFR-02 | 3.1, 3.4 |
| NFR-03 | 3.6 |
| NFR-04 | 5 |
| NFR-07 | 3.7 |

## 8. ประเด็นเปิดและความเสี่ยง

| ประเด็น | ผลกระทบ | แนวทาง |
|---|---|---|
| ขอบเขต Teams (chat vs channel) | กำหนดสิทธิ์และวิธีอ่านไม่ได้ | ตกลงก่อน ทำ PoC การอ่านข้อความ |
| สิทธิ์อ่าน Teams/Protected API | อาจไม่ได้รับอนุมัติ | ยืนยันกับทีมไอที; แผนสำรองคือ channel เฉพาะหรือให้วิศวกรอัปโหลดไฟล์ |
| ติดตั้ง Teams bot ใน tenant | ส่ง proactive message ไม่ได้ | ขออนุมัติการติดตั้งและตั้ง fallback เป็นอีเมล |
| Template จริงและ layout mapping | สไลด์เพี้ยน | ขอ template เร็ว ทดสอบกับตัวอย่างจริง |
| รูปแบบ Excel | parse ผิด | กำหนด schema และตรวจในขั้นต้น |
| ขนาด PPTX ~50 สไลด์ | Lambda timeout/memory | ทดสอบ ปรับหรือใช้ Fargate |
| ภาษาในสไลด์ (ไทย/อังกฤษ/ญี่ปุ่น) | ฟอนต์/การตัดคำ | ยืนยันภาษาและฟอนต์ใน template |
| ความถี่เตือน, deadline, escalation | ไม่ทราบ | ตกลงกับลูกค้า |
| วิศวกรไม่ตอบ | ข้อมูลไม่ครบ | flag ในสไลด์ แจ้งผู้จัดการตาม deadline |
| ภูมิภาค ap-southeast-7 | บริการอาจไม่พร้อม | ตรวจแล้ว fallback เป็น ap-southeast-1 |
| ต้นทุน | ยังไม่ประเมิน | จัดทำแยกด้วย Pricing Calculator ตามกฎ pricing-rules |
