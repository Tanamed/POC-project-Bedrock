# แผนงาน (Tasks): Project 01
## ระบบ AI วิเคราะห์เครื่องจักรขัดข้อง

อ้างอิง: `requirementP1.md`, `designP1.md` | สัญลักษณ์: `[ ]` ยังไม่เริ่ม | `[~]` กำลังทำ | `[x]` เสร็จ
คอลัมน์ "อ้างอิง" ระบุ requirement (FR/NFR) และหัวข้อใน design ที่งานนั้นรองรับ

---

## Phase 0: ยืนยันข้อกำหนดและเตรียมสภาพแวดล้อม

| # | งาน | อ้างอิง | เกณฑ์เสร็จ (Done) |
|---|---|---|---|
| [ ] 0.1 | ยืนยันสิทธิ์ LINE OA เข้ากลุ่มช่างและอ่านข้อความ/รูปได้ | Gate: LINE OA | ได้ channel secret, access token, webhook ทดสอบรับข้อความจากกลุ่มจริงได้ |
| [ ] 0.2 | ขอสิทธิ์ Microsoft Graph (ส่งเมล, อ่าน SharePoint) พร้อมจำกัดขอบเขต mailbox/site | Gate: Graph, 7 | ได้ app registration และ admin consent, ทดสอบ `sendMail` ถึงผู้รับทดสอบได้ |
| [ ] 0.3 | รวบรวมคู่มือ SOP รหัสข้อผิดพลาด และตัวอย่างประวัติซ่อมบำรุง | FR-07, FR-17, 3.6 | ได้ชุดเอกสารตัวอย่าง พร้อมระบุรุ่นเครื่อง/ภาษา/รูปแบบไฟล์ |
| [ ] 0.4 | ระบุแหล่งและรูปแบบของ "ประวัติซ่อมบำรุง" | FR-07, 11 | มีเอกสารระบุที่เก็บ รูปแบบ และวิธีนำเข้า |
| [ ] 0.5 | ตกลงเป้าหมาย latency, ระยะเวลา timeout รอช่าง, จำนวนรอบถามสูงสุด | NFR-03, FR-11, 6 | ค่าที่ตกลงบันทึกใน config และเอกสาร |
| [ ] 0.6 | ยืนยันว่าต้องมีช่องทางอีเมลหรือไม่ (FR-02) | FR-02, 10 | ลูกค้าตอบเป็นลายลักษณ์อักษร |
| [ ] 0.7 | ยืนยันภาษาของรายงานและการสนทนา และข้อกำหนด PDPA/การเก็บข้อมูล | 8, 11 | ได้นโยบายการเก็บรักษาและภาษา |
| [ ] 0.8 | ตรวจความพร้อม Bedrock (Claude, Knowledge Bases, AgentCore) ใน ap-southeast-7 | 11 | ได้ผลตรวจ; ถ้าไม่พร้อมให้ใช้ ap-southeast-1 และบันทึกเหตุผล |
| [ ] 0.9 | เลือกเครื่องมือ IaC (CDK หรือ Terraform) และตั้งโครงสร้างโปรเจกต์ + CI | 9 | repo พร้อม pipeline ที่ deploy ไป dev ได้ |
| [ ] 0.10 | สร้าง KMS key, Secrets Manager และเก็บ LINE/Graph secrets | 8, NFR-04 | secrets ไม่อยู่ในโค้ดหรือ log |

## Phase 1: Ingestion และ Reliability

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 1.1 | สร้าง SQS + DLQ (`maxReceiveCount` ตาม config) และเข้ารหัส KMS | FR-03, NFR-02, 3.2 | ข้อความที่ล้มเหลวซ้ำเข้า DLQ |
| [ ] 1.2 | สร้าง API Gateway HTTP API `POST /line/webhook` + WAF/throttling | FR-01, 3.1, 8 | endpoint ตอบได้ผ่าน HTTPS |
| [ ] 1.3 | พัฒนา Webhook Receiver Lambda: ตรวจ `X-Line-Signature` จาก raw body, ส่งเข้า SQS, ตอบ 200 | FR-03, 3.1 | signature ผิดได้ 401 และไม่เข้าคิว; unit test ครอบคลุม |
| [ ] 1.4 | สร้างตาราง `ProcessedEvents` (TTL) และ `Technicians` | FR-04, 5 | สร้างผ่าน IaC |
| [ ] 1.5 | พัฒนา Message Processor: dedup ด้วย conditional put, partial batch response | FR-04, 3.2 | ส่ง event เดิมซ้ำแล้วประมวลผลครั้งเดียว |
| [ ] 1.6 | ดาวน์โหลดรูป/ไฟล์จาก LINE Content API เก็บ S3 `evidence/{caseId}/` | FR-05, 3.2 | รูปเปิดดูได้ และเข้ารหัส SSE-KMS |
| [ ] 1.7 | Alarm: DLQ > 0, ความลึกคิว, อายุข้อความเก่าสุด | NFR-07, 9 | alarm ส่งแจ้งเตือนเมื่อจำลองความล้มเหลว |

## Phase 2: Case Store และ Case Correlation

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 2.1 | สร้างตาราง `Cases`, `CaseEvents`, `Findings` + GSI, เปิด PITR | FR-13, NFR-05, 5 | schema ตรงเอกสาร design |
| [ ] 2.2 | สร้าง S3 buckets (evidence, manuals, reports) พร้อม SSE-KMS, Block Public Access, Versioning, lifecycle | 5, NFR-04 | ตรวจ policy ผ่าน |
| [ ] 2.3 | พัฒนา logic Case Correlation 3 ลำดับ (Case ID/reply, เคสที่รอตอบ, เปิดเคสใหม่) | FR-04, 4 | ชุดทดสอบครอบคลุมกรณีหลายเคสของช่างคนเดียว |
| [ ] 2.4 | กรณีกำกวม ส่งข้อความถามให้ระบุ Case ID แทนการเดา | 4, 11 | ทดสอบแล้วไม่ผูกข้อมูลผิดเคส |
| [ ] 2.5 | บันทึกทุกข้อความ/รูปเป็น `CaseEvents` พร้อม `lineMessageId` | NFR-05 | ตรวจสอบย้อนกลับได้ครบ |

## Phase 3: Knowledge Base (RAG)

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 3.1 | พัฒนา Lambda ซิงก์ SharePoint → S3 `manuals/` ผ่าน Graph (delta) ตามตารางเวลา | FR-17, 3.6 | ไฟล์ใหม่/แก้ไขปรากฏใน S3 อัตโนมัติ |
| [ ] 3.2 | สร้าง Bedrock Knowledge Base + data source + ingestion job | FR-07, 3.6 | ingestion สำเร็จ |
| [ ] 3.3 | ใส่ metadata (รุ่นเครื่อง เวอร์ชัน ภาษา) เพื่อ filter และ citation | 3.6 | คำค้นกรองตามรุ่นเครื่องได้ |
| [ ] 3.4 | สร้างชุดคำถามทดสอบ retrieval จากข้อมูลจริง และวัดความแม่นยำ | 11 | ได้รายงานผลและเกณฑ์ผ่านที่ตกลงกับลูกค้า |
| [ ] 3.5 | ตรวจคุณภาพเอกสาร (สแกน/OCR/ภาษา) และรายงานเอกสารที่ใช้ไม่ได้ | 11 | รายการเอกสารที่ต้องแก้ส่งให้ลูกค้า |

## Phase 4: Agent และ Model

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 4.1 | เปิดใช้งานโมเดล Claude ใน Bedrock และกำหนด IAM | FR-06 | เรียกโมเดลสำเร็จ |
| [ ] 4.2 | ออกแบบ prompt/system instructions: ต้องอ้างอิงหลักฐาน ห้ามเดา ระบุ confidence | NFR-08 | ผ่านชุดทดสอบ |
| [ ] 4.3 | พัฒนา tools: `search_knowledge`, `search_case_history`, `get_case_context`, `submit_assessment` (allow-list เท่านั้น) | FR-06, FR-07, 3.5 | agent เรียกได้เฉพาะ tools เหล่านี้ |
| [ ] 4.4 | สร้าง AgentCore agent และ Agent Invoker Lambda | FR-06, 3.5 | เรียกวิเคราะห์เคสทดสอบได้ |
| [ ] 4.5 | กำหนด JSON schema ผลวิเคราะห์ และ validator (บังคับ `status = PROVISIONAL`) | FR-12, FR-13, 3.5 | ผลผิด schema ถูก retry/ปฏิเสธ |
| [ ] 4.6 | วิเคราะห์รูปแบบ multimodal (รูปความเสียหาย/หน้าจอ error) | FR-06 | ทดสอบกับรูปจริง อย่างน้อยชุดตัวอย่างที่ตกลง |
| [ ] 4.7 | ทดสอบ prompt injection ผ่านข้อความช่างและเนื้อหาคู่มือ | 8 | agent ไม่ทำตามคำสั่งแฝงและไม่เรียก tool นอก allow-list |
| [ ] 4.8 | ตั้งค่า Bedrock Guardrails ตามความเหมาะสม | 8 | เปิดใช้และทดสอบแล้ว |

## Phase 5: Orchestration และ Human-in-the-loop

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 5.1 | สร้าง Step Functions Standard (Case Workflow): `AnalyzeCase` → Choice → `AskTechnician`/`SaveFindings` | FR-08, 6 | execution วิ่งครบทั้งสองสาขา |
| [ ] 5.2 | พัฒนา LINE Push Lambda + `waitForTaskToken`; บันทึก token และ Case ID | FR-09, FR-10, 6 | ช่างได้รับคำถามที่มี Case ID |
| [ ] 5.3 | เมื่อ reply ตรงเคส เรียก `SendTaskSuccess` แล้ววนกลับ `AnalyzeCase` | FR-10 | เคสเดิมทำงานต่อโดยไม่มี Lambda ค้างรอ |
| [ ] 5.4 | กำหนด timeout, การเตือนซ้ำ 1 ครั้ง, escalation ไปผู้จัดการ และจำกัดจำนวนรอบ | FR-11, 6 | จำลอง timeout แล้ว escalate ถูกต้อง |
| [ ] 5.5 | กำหนด Retry (exponential backoff) และ Catch ไปสถานะล้มเหลวพร้อมแจ้งเตือน | NFR-02, 6 | จำลองความล้มเหลวแล้วแจ้งเตือน |
| [ ] 5.6 | `SaveFindings` เขียน `Findings` และเปลี่ยนสถานะ `FINDINGS_READY` → `MANAGER_REVIEW` | FR-12, FR-13 | บันทึกพร้อม evidence ครบ |
| [ ] 5.7 | จัดการ task token หมดอายุ/ซ้ำ (reply ซ้ำ, reply หลัง timeout) | 6, NFR-02 | ไม่เกิด error หรือ resume ซ้ำ |

## Phase 6: Reporting

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 6.1 | สร้าง EventBridge Scheduler รายวันและรายสัปดาห์ (เวลาตามที่ตกลง) | FR-14, 3.7 | schedule ทริกเกอร์ workflow ได้ |
| [ ] 6.2 | พัฒนา Report Workflow: ดึงเคส → Bedrock สรุป → ตรวจตัวเลข/ลิงก์หลักฐาน | FR-14, 3.7 | รายงานทดสอบถูกต้องเทียบกับข้อมูลเคส |
| [ ] 6.3 | สร้างรายงาน (HTML/PDF) พร้อมรูปและผลวิเคราะห์ เก็บ S3 | FR-14 | เปิดอ่านได้ รูปแสดงครบ |
| [ ] 6.4 | ส่งอีเมลผ่าน Graph `sendMail` (ไฟล์ใหญ่ใช้ pre-signed URL อายุจำกัด) | FR-15, 3.7 | ผู้รับทดสอบได้อีเมลครบ |
| [ ] 6.5 | ขั้นตอนอนุมัติโดย Head Technical และบันทึกสถานะ | FR-16, 3.7 | สถานะ `PENDING_REVIEW` → `APPROVED` ถูกบันทึก |
| [ ] 6.6 | กันส่งซ้ำ (idempotency ต่อช่วงเวลารายงาน) | NFR-02 | รันซ้ำแล้วไม่ส่งอีเมลซ้ำ |

## Phase 7: ความปลอดภัยและการปฏิบัติการ

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 7.1 | ทบทวน IAM role ต่อ Lambda ให้สิทธิ์ขั้นต่ำ ระบุ resource ARN | NFR-04, 8 | ผ่าน review/IAM Access Analyzer |
| [ ] 7.2 | เปิด X-Ray, structured logging (`caseId`, `correlationId`), ไม่ log secret | 9 | ติดตามคำขอข้ามบริการได้ |
| [ ] 7.3 | ตั้ง metrics/alarms (execution ล้มเหลว, error rate, Graph/LINE 4xx-5xx, ค่า token) | NFR-07, 9 | dashboard + alarms พร้อม |
| [ ] 7.4 | กำหนดการเก็บรักษาข้อมูลตาม PDPA (lifecycle/TTL) | 8 | ตั้งค่าตามนโยบายที่ตกลง |
| [ ] 7.5 | เขียน runbook: DLQ, replay, ผู้ใช้แจ้งปัญหา, หมุน secret | 9 | runbook ตรวจทานโดยทีมปฏิบัติการ |

## Phase 8: ทดสอบและส่งมอบ

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 8.1 | Unit test และ integration test (webhook → queue → workflow) | ทั้งหมด | ผ่านใน CI |
| [ ] 8.2 | End-to-end test กับกลุ่ม LINE ทดสอบ: ส่งข้อความ/รูป, ข้อมูลไม่พอ, ตอบกลับ, ได้ findings | Acceptance 1-3 | ผ่านสถานการณ์ทั้งหมด |
| [ ] 8.3 | ทดสอบ DLQ และการกู้คืน | Acceptance 5 | ข้อความล้มเหลวเข้า DLQ และแจ้งเตือน |
| [ ] 8.4 | ทดสอบรายงานรายวัน/รายสัปดาห์ถึงอีเมล Microsoft 365 | Acceptance 4 | ผู้รับตรวจสอบเนื้อหาและรูป |
| [ ] 8.5 | ตรวจยืนยันว่าไม่มี tool/ฟังก์ชันที่ควบคุมเครื่องจักร | Acceptance 6 | รายงานการทบทวน |
| [ ] 8.6 | วัด latency จริงเทียบเป้าหมาย | NFR-03 | รายงานผลวัด |
| [ ] 8.7 | UAT กับช่างเทคนิคกลุ่มเล็ก และเก็บ feedback | ทั้งหมด | ลูกค้าลงนามรับ |
| [ ] 8.8 | ประเมินต้นทุนด้วย Pricing Calculator ตามกฎ pricing-rules (On-Demand, 1 ปี, 3 ปี, storage, backup, monitoring, data transfer) | pricing-rules | ได้ shareable URL และตารางสมมติฐาน |

## ลำดับพึ่งพา (Dependencies)

- Phase 0 ต้องได้ 0.1, 0.2, 0.8 ก่อนเริ่ม Phase 1, 3, 6
- Phase 4 ต้องรอ Phase 3 (Knowledge Base) และ 2.1
- Phase 5 ต้องรอ Phase 2 และ 4
- Phase 6 ต้องรอข้อมูลเคสจาก Phase 5
- 8.8 ทำคู่ขนานได้เมื่อทราบปริมาณใช้งาน

## ความเสี่ยงที่ติดตามระหว่างทำงาน

| ความเสี่ยง | เฝ้าระวังที่งาน |
|---|---|
| ไม่ได้สิทธิ์ LINE OA/Graph | 0.1, 0.2 |
| คู่มือคุณภาพต่ำทำให้ RAG ไม่แม่น | 3.4, 3.5 |
| จับคู่เคสผิด | 2.3, 2.4 |
| โมเดลให้ข้อมูลที่ไม่มีหลักฐาน | 4.2, 4.5, 4.7 |
| บริการ Bedrock ไม่พร้อมในภูมิภาคหลัก | 0.8 |
