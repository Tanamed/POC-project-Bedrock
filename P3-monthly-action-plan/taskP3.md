# แผนงาน (Tasks): Project 03
## ระบบ AI สร้างงานนำเสนอ Monthly Action Plan

อ้างอิง: `requirementP3.md`, `designP3.md` | สัญลักษณ์: `[ ]` ยังไม่เริ่ม | `[~]` กำลังทำ | `[x]` เสร็จ
คอลัมน์ "อ้างอิง" ระบุ requirement (FR/NFR) และหัวข้อใน design ที่งานนั้นรองรับ

---

## Phase 0: ยืนยันข้อกำหนดและความเป็นไปได้ (Feasibility Gates)

งานในเฟสนี้ตัดสินว่าสถาปัตยกรรมทำได้จริงใน tenant ของลูกค้า หรือไม่ ควรทำก่อนเริ่มพัฒนา

| # | งาน | อ้างอิง | เกณฑ์เสร็จ (Done) |
|---|---|---|---|
| [ ] 0.1 | ตกลงขอบเขต Teams: chat หรือ channel และรายการ chat/channel ที่อ่านได้ | 3.1, 8 | รายการ ID ที่ตกลง |
| [ ] 0.2 | PoC อ่านข้อความ Teams ผ่าน Graph ใน tenant จริง (ตรวจสิทธิ์ application/delegated และข้อกำหนด protected API ของ Microsoft) | 3.1 | ได้ข้อความทดสอบ หรือได้ข้อสรุปว่าต้องใช้แผนสำรอง |
| [ ] 0.3 | กำหนดแผนสำรองถ้าอ่าน chat ไม่ได้ (channel เฉพาะ, delegated permission, หรือให้วิศวกรอัปโหลดไฟล์) | 8 | แผนสำรองที่ลูกค้าเห็นชอบ |
| [ ] 0.4 | ขอสิทธิ์ Entra ID: อ่าน SharePoint, ส่งเมล, สิทธิ์ที่ bot ต้องใช้ ตามขอบเขตขั้นต่ำ | 5, 8 | admin consent เสร็จ |
| [ ] 0.5 | ขออนุมัติติดตั้ง Teams bot ใน tenant และทดสอบ proactive message ถึงวิศวกร | 3.4, 8 | วิศวกรทดสอบได้รับข้อความจาก bot |
| [ ] 0.6 | ขอ PowerPoint template จริงและตัวอย่าง Action Plan เดือนก่อน | 3.6, NFR-03 | ได้ไฟล์และรายการ layout |
| [ ] 0.7 | ตกลงรูปแบบ Excel (schema), โครงสร้างโฟลเดอร์/ชื่อไฟล์รูป before/after ใน SharePoint | 3.1, 3.3 | เอกสาร schema |
| [ ] 0.8 | ตกลงรายการข้อมูลที่วิศวกรแต่ละคนต้องส่งต่อเดือน (requirement ต่อคน) | FR-10, 3.4 | ตารางข้อกำหนดการส่ง |
| [ ] 0.9 | ตกลง deadline รายเดือน ตารางเตือน ความถี่ ช่องทางหลัก/สำรอง และลำดับ escalation | FR-08, FR-11, 3.4 | ค่าที่ตกลงบันทึกใน config |
| [ ] 0.10 | ตกลงขั้นตอนอนุมัติ ผู้อนุมัติ และจำนวนรอบแก้ไข | FR-17, 3.7 | เอกสารกระบวนการ |
| [ ] 0.11 | ยืนยันภาษาของสไลด์/ข้อความเตือน และฟอนต์ใน template | 8 | ภาษาและฟอนต์ที่ตกลง |
| [ ] 0.12 | ตรวจความพร้อม Bedrock Claude ใน ap-southeast-7 (สำรอง ap-southeast-1) | 8 | ผลตรวจที่บันทึกแล้ว |
| [ ] 0.13 | เลือก IaC (CDK/Terraform), ตั้ง repo + CI, สร้าง KMS และ Secrets Manager | 5, NFR-04 | pipeline deploy ไป dev ได้ |

## Phase 1: Ingestion

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 1.1 | สร้าง SQS + DLQ (เข้ารหัส KMS) | FR-03, NFR-02 | ทดสอบ retry และ DLQ |
| [ ] 1.2 | ตาราง `SyncState` และ `Processed` (TTL) | 3.1, 4 | สร้างผ่าน IaC |
| [ ] 1.3 | Sync Lambda อ่าน Teams (เฉพาะ chat/channel ที่กำหนด) ด้วย cursor/delta ตามผลของ 0.2 | FR-01, FR-02, 3.1 | ได้เฉพาะข้อความใหม่ในขอบเขต |
| [ ] 1.4 | Sync Lambda อ่าน SharePoint ด้วย Drive delta และเก็บ `eTag/cTag` | FR-01, 3.1 | ตรวจไฟล์ที่เปลี่ยนได้ |
| [ ] 1.5 | EventBridge hourly เรียก Sync Lambda | FR-01 | ทำงานทุกชั่วโมง |
| [ ] 1.6 | จำกัดการอ่านตามรายการ ID และเดือนรายงาน | FR-02 | ทดสอบว่าอ่านนอกขอบเขตไม่ได้ |
| [ ] 1.7 | Normalize Lambda: dedup (`sourceId + version`) และดาวน์โหลดไฟล์ไป S3 พร้อม snapshot ต้นทาง | FR-04, 3.1 | ซ้ำแล้วประมวลผลครั้งเดียว |
| [ ] 1.8 | Alarm: DLQ > 0, Graph auth ล้มเหลว | NFR-06, 6 | alarm ทำงาน |

## Phase 2: Data Model และ Data Quality Gate

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 2.1 | สร้างตาราง `Engineers`, `Projects`, `Items`, `SubmissionStatus`, `Reminders`, `Exceptions`, `Reports` + PITR | FR-05, 4 | schema ตรงเอกสาร design |
| [ ] 2.2 | สร้าง S3 buckets (`source/`, `media/`, `templates/`, `output/`) SSE-KMS, Versioning, Block Public Access | FR-05, 4 | ผ่านการตรวจ policy |
| [ ] 2.3 | จับคู่ owner/project/action (ผู้ส่ง, แท็ก/ชื่อไฟล์/ชีต, รายการใน Excel) | FR-04, 3.2 | ชุดทดสอบจากข้อมูลจริง |
| [ ] 2.4 | Parser Excel ตาม schema ที่ตกลง และตรวจรูปแบบ | FR-04, 3.3 | ไฟล์ผิดรูปถูก flag |
| [ ] 2.5 | Data Quality Gate: งานจับคู่ไม่ได้, ไม่มีหลักฐาน, Excel ผิดรูป, ข้อมูลขัดแย้ง → exception | FR-06, 3.3 | ทุกกรณีทดสอบสร้าง exception |
| [ ] 2.6 | สร้าง Monthly Dataset จากข้อมูลที่ผ่านเกณฑ์พร้อม reference ต้นทาง | FR-07, 3.3 | ทุกรายการสืบย้อนต้นทางได้ |
| [ ] 2.7 | ติดตาม `SubmissionStatus` ต่อวิศวกร/ข้อกำหนด | FR-10, 3.4 | สถานะตรงกับข้อมูลจริง |

## Phase 3: Monthly Workflow และการติดตาม (Agentic Follow-up)

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 3.1 | EventBridge Scheduler รายเดือน: เริ่มรอบ จุดเตือน และ deadline | FR-08, 3.4 | schedule สร้างต่อรอบรายงาน |
| [ ] 3.2 | Step Functions Standard ต่อ `reportMonth` (idempotency key) ตามสถานะ `COLLECTING` → `MANAGER_REVIEW` | FR-09, 5 | execution วิ่งครบทุกสถานะ |
| [ ] 3.3 | ตรวจสถานะการส่งและระบุผู้ที่ยังไม่ส่ง พร้อมเจ้าของและกำหนดเวลา | FR-10, 3.4 | ระบุถูกต้องในชุดทดสอบ |
| [ ] 3.4 | ลงทะเบียน Teams bot (Entra app), endpoint ผ่าน API Gateway + Lambda และตรวจ JWT ของ Bot Framework ทุก request | FR-11, 5 | request ที่ token ผิดถูกปฏิเสธ |
| [ ] 3.5 | ส่งเตือนผ่าน Teams bot (proactive message) และบันทึกใน `Reminders` | FR-11, 3.4 | วิศวกรได้ข้อความและไม่ถูกเตือนถี่เกินกำหนด |
| [ ] 3.6 | ช่องทางสำรองด้วยอีเมล Graph `sendMail` | FR-11, 3.4 | ใช้งานเมื่อ bot ส่งไม่ได้ |
| [ ] 3.7 | `waitForTaskToken` เก็บ token ใน DynamoDB, รับคำตอบจาก bot แล้ว resume ในรอบเดิม | FR-11, 3.4 | คำตอบทำให้ workflow ทำงานต่อ |
| [ ] 3.8 | จัดการคำตอบซ้ำ/หลัง timeout/token หมดอายุ | NFR-02 | ไม่เกิด resume ซ้ำหรือ error |
| [ ] 3.9 | ถึง deadline: ปิดการรอ, flag รายการค้างและส่งต่อสู่ Manager Review | FR-12, 3.4 | รายการค้างแสดงในสไลด์ |
| [ ] 3.10 | Retry/Catch/timeout/escalation ใน Step Functions | NFR-02 | จำลองความล้มเหลวแล้วแจ้งเตือน |

## Phase 4: AI วิเคราะห์ และ Structured Slide Data

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 4.1 | เปิดใช้ Claude ใน Bedrock และกำหนด IAM | FR-13 | เรียกโมเดลสำเร็จ |
| [ ] 4.2 | prompt: สรุปอัปเดต วิเคราะห์งานค้าง ความเสี่ยง และ next action จาก Monthly Dataset ทีละโครงการ | FR-13, 3.4 | ผลตรง schema |
| [ ] 4.3 | กำหนด JSON schema ของ structured slide data (`layout`, `bullets`, `table`, `chart`, `images`, `sources`, `flags`) | FR-14, FR-18, 3.5 | schema ที่ตกลงกับ generator |
| [ ] 4.4 | Validator: schema, `layout` มีใน template, ทุกสไลด์มี `sources`, จำกัดความยาวข้อความ, รูป BEFORE/AFTER ครบคู่ | FR-14, 3.5 | ตัวอย่างผิดถูกปฏิเสธ |
| [ ] 4.5 | ตัวเลข/ตารางจาก Excel ดึงด้วยโค้ด ไม่ให้โมเดลพิมพ์ตัวเลขเอง และตรวจเทียบต้นทาง | NFR-01, 3.5 | ตัวเลขตรงกับ Excel 100% ในชุดทดสอบ |
| [ ] 4.6 | แสดงรายการข้อมูลไม่ครบ/ไม่ยืนยัน (`MISSING_UPDATE`, `UNVERIFIED`) ในสไลด์ | 3.3, 3.5 | ไม่มีรายการที่ถูกซ่อน |
| [ ] 4.7 | ทดสอบ prompt injection ผ่านเนื้อหาแชท/ไฟล์ | 5 | โมเดลไม่ทำตามคำสั่งแฝง |
| [ ] 4.8 | ทดสอบคุณภาพการสรุปและ next action กับข้อมูลเดือนจริง ให้ผู้เชี่ยวชาญตรวจ | 8 | ผ่านเกณฑ์ที่ตกลง |

## Phase 5: PPTX Generator

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 5.1 | วิเคราะห์ template: slide layouts, placeholders, ฟอนต์ และข้อจำกัด | 3.6, NFR-03 | ได้ตารางสรุป layout |
| [ ] 5.2 | สร้าง mapping ระหว่าง `layout` ในสคีมากับ layout/placeholder ของ template | 3.6 | ครบทุก layout ที่ใช้ |
| [ ] 5.3 | พัฒนา Generator (python-pptx; container image หรือ layer) โหลด template จาก S3 และเติมข้อมูล | FR-15, 3.6 | สร้างไฟล์ที่เปิดใน PowerPoint ได้ |
| [ ] 5.4 | กราฟแบบ native ที่แก้ไขต่อใน PowerPoint ได้ | FR-15, 3.6 | กราฟแสดงตรงกับข้อมูล |
| [ ] 5.5 | จัดการรูป: ปรับขนาด คงสัดส่วน ใส่ placeholder, คู่ before/after | FR-15, 3.6 | รูปไม่บิดเบี้ยว |
| [ ] 5.6 | ทดสอบ ~50 สไลด์พร้อมรูป: เวลา หน่วยความจำ ขนาดไฟล์ | 3.6, 8 | ผ่านขีดจำกัด Lambda หรือตัดสินใจย้ายไป ECS Fargate พร้อมเหตุผล |
| [ ] 5.7 | (ถ้าจำเป็น) สร้าง ECS Fargate task สำหรับ rendering | 3.6 | ทำงานแทน Lambda ได้ |
| [ ] 5.8 | ตรวจ layout อัตโนมัติ (เรนเดอร์เป็นภาพเพื่อหา overflow) และทดสอบกับ template จริงของลูกค้า | NFR-03, 3.6 | รายงานการตรวจผ่านเกณฑ์ที่ตกลง |
| [ ] 5.9 | ทดสอบภาษา/ฟอนต์ตามที่ตกลงใน 0.11 | 8 | ข้อความไม่ตัดผิดหรือฟอนต์ขาด |

## Phase 6: SharePoint Publish และ Manager Review

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 6.1 | อัปโหลดไฟล์ไปโฟลเดอร์ `Drafts` ผ่าน Graph (upload session สำหรับไฟล์ใหญ่), ตั้งชื่อ `ActionPlan_{reportMonth}_v{n}.pptx` | FR-16, 3.7 | เวอร์ชันถูกสร้างใน SharePoint |
| [ ] 6.2 | ห้ามเขียนไปโฟลเดอร์สำหรับผู้บริหารโดยตรง (จำกัดสิทธิ์) | NFR-07, 5 | ทดสอบว่าเขียนไม่ได้ |
| [ ] 6.3 | แจ้งผู้จัดการ (Teams/Adaptive Card หรืออีเมล) พร้อมลิงก์ Approve / Request changes | FR-17, 3.7 | ผู้จัดการได้แจ้งเตือน |
| [ ] 6.4 | Approve: ทำเครื่องหมายไฟล์สุดท้ายตามกระบวนการ; ระบบไม่เผยแพร่เอง | FR-17, 3.7 | สถานะ `APPROVED` บันทึกใน `Reports` |
| [ ] 6.5 | Request changes: รับความเห็น สร้างเวอร์ชันถัดไปและกลับ `PPTX_DRAFT` ตามจำนวนรอบที่ตกลง | FR-17, 3.7 | วนแก้ไขได้ |
| [ ] 6.6 | บันทึก source-to-slide traceability (สไลด์ → แหล่งข้อมูล) เพื่อตรวจสอบ | FR-18 | เปิดดูได้ว่าสไลด์ใดมาจากแหล่งใด |

## Phase 7: ความปลอดภัยและการปฏิบัติการ

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 7.1 | ทบทวน Entra permissions และ IAM ให้สิทธิ์ขั้นต่ำ (ใช้ certificate แทน secret หากทำได้) | NFR-04, 5 | ผ่าน review |
| [ ] 7.2 | Secrets Manager และการหมุนเวียน | 5 | ไม่มี secret ในโค้ด |
| [ ] 7.3 | Metrics/Alarms: DLQ, execution ล้มเหลว, auth ล้มเหลว, สร้าง PPTX ไม่สำเร็จ, ใกล้ deadline แต่ข้อมูลยังขาด | NFR-06, 6 | dashboard + alarms พร้อม |
| [ ] 7.4 | structured logging (`reportMonth`, `correlationId`) | 6 | ตรวจแล้ว |
| [ ] 7.5 | นโยบายเก็บรักษาข้อมูลและแจ้งผู้ใช้ตามนโยบาย/PDPA | 5 | ตั้งค่าและเอกสารพร้อม |
| [ ] 7.6 | เขียน runbook: DLQ, ทำรอบเดือนซ้ำ, bot ล้ม, สร้างไฟล์ใหม่ | 6 | ทีมปฏิบัติการตรวจทาน |

## Phase 8: ทดสอบและส่งมอบ

| # | งาน | อ้างอิง | เกณฑ์เสร็จ |
|---|---|---|---|
| [ ] 8.1 | Unit/integration test ทุก Lambda | ทั้งหมด | ผ่านใน CI |
| [ ] 8.2 | ทดสอบซิงก์รายชั่วโมงเฉพาะขอบเขตที่กำหนดและไม่ซ้ำ | Acceptance 1 | ผ่าน |
| [ ] 8.3 | ทดสอบระบุผู้ไม่ส่งข้อมูล ส่งเตือนจนครบหรือถึง deadline | Acceptance 2 | ผ่าน |
| [ ] 8.4 | ทดสอบคำตอบวิศวกรทำให้รอบเดิมต่อ และรายการไม่ตอบถูก flag | Acceptance 3 | ผ่าน |
| [ ] 8.5 | ทดสอบ PPTX ~50 สไลด์ด้วยข้อมูลเดือนจริงกับ template เดิม | Acceptance 4 | รูป กราฟ Excel ถูกต้อง |
| [ ] 8.6 | ตรวจ traceability ทุกสไลด์ | Acceptance 5 | ทุกสไลด์ (ที่ต้องมี) อ้างอิงแหล่งได้ |
| [ ] 8.7 | ทดสอบเผยแพร่เป็นฉบับร่างเท่านั้น จนกว่าผู้จัดการอนุมัติ | Acceptance 6 | ผ่าน |
| [ ] 8.8 | ทดสอบกรณีผิดปกติ: วิศวกรไม่ตอบ, Excel ผิดรูป, bot ส่งไม่ได้, Graph ล่ม | 3.3, 3.4 | ระบบลดระดับอย่างเหมาะสมและแจ้งเตือน |
| [ ] 8.9 | UAT รอบเต็มหนึ่งเดือน (หรือจำลองเดือนย้อนหลัง) กับวิศวกรและผู้จัดการ | ทั้งหมด | ลูกค้าลงนามรับ |
| [ ] 8.10 | ประเมินต้นทุนด้วย Pricing Calculator ตามกฎ pricing-rules (On-Demand, 1 ปี, 3 ปี, storage, backup, monitoring, data transfer; รวม Fargate ถ้าใช้) | pricing-rules | ได้ shareable URL และตารางสมมติฐาน |

## ลำดับพึ่งพา (Dependencies)

- Phase 0 งาน 0.2 และ 0.5 เป็นเงื่อนไขชี้ขาดความเป็นไปได้ ต้องเสร็จก่อนลงทุนพัฒนา Phase 1 และ 3
- งาน 0.6 (template) ต้องเสร็จก่อน Phase 5
- Phase 2 ต้องรอ Phase 1; Phase 4 ต้องรอ Monthly Dataset จาก Phase 2
- Phase 5 ต้องรอ schema จาก 4.3
- Phase 6 ต้องรอ Phase 5
- Phase 3 และ Phase 4 ทำขนานกันได้หลังมี Monthly Dataset

## ความเสี่ยงที่ติดตามระหว่างทำงาน

| ความเสี่ยง | เฝ้าระวังที่งาน |
|---|---|
| อ่าน Teams chat ไม่ได้ตามสิทธิ์/นโยบาย | 0.2, 0.3 |
| ติดตั้ง Teams bot ไม่ได้ | 0.5, 3.6 |
| Template ไม่ตรงหรือสไลด์เพี้ยน | 0.6, 5.2, 5.8 |
| ไฟล์ ~50 สไลด์เกินขีดจำกัด Lambda | 5.6, 5.7 |
| ตัวเลขในสไลด์ผิด | 4.5, 8.5 |
| วิศวกรไม่ตอบ | 3.9, 8.8 |
| Excel ผิดรูป | 2.4, 2.5 |
