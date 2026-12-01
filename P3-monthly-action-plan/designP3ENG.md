# Design Document: Project 03
## AI-Powered Monthly Action Plan Presentation

References: `requirementP3ENG.md` | Status: Draft for technical discussion (pending validation of the customer M365 tenant, data, and template)

---

## 1. Design Goals

| Principle | Approach |
|---|---|
| Reduce monthly collection effort | Sync Teams/SharePoint every hour, then generate a draft PPTX |
| Proactive follow-up | Step Functions loops on status and sends reminders via the Teams bot/email until complete or the deadline |
| AI never touches the PPTX directly | Bedrock outputs validated structured slide data; code (python-pptx) fills the template |
| Human review before release | The file stays a draft in SharePoint until the manager approves |
| Trace slides back to sources | Every slide stores source references |

## 2. Architecture Overview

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
    DQ -->|pass| DS[Monthly Dataset]
    DQ -->|fail| EXC[(Exception records)]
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

## 3. Component Details

### 3.1 Ingestion (FR-01 to FR-04)
- **EventBridge (hourly)** calls the Sync Lambda.
- **Teams**: read messages through Graph only from the designated chats/channels (the ID list is set in config). Use delta or `lastModifiedDateTime` to fetch only new items, and store the cursor in `SyncState`.
- **SharePoint**: use Graph Drive delta for the designated folders (Excel, before/after photos, template) and store `eTag/cTag` to detect changed files.
- Send discovered events to SQS + DLQ → **Normalize Lambda**
  - dedup by `sourceId + version`
  - map owner/project/action (section 3.2)
  - download files to S3 and keep a source snapshot
- Restrict the data scope with the designated list and the reporting month (FR-02).

> **Caution:** Reading Teams messages through Graph requires high-privilege access (for example application-level `Chat.Read.All`/`ChatMessage.Read.All`), and some APIs carry Microsoft's protected-data access requirements. Feasibility in the customer tenant must be confirmed before development starts. Alternatives are to have engineers post in a dedicated channel, or to use delegated permissions where policy allows.

### 3.2 Owner / Project / Action Mapping (FR-04)
1. Message sender (Entra user id) → owner
2. Project tag/code in the message or file/sheet name → project
3. Heading or action item in the Excel file → action
4. Not sure → the Data Quality Gate creates an exception (never guess)

### 3.3 Data Quality Gate (FR-06, FR-07)
Check and create an exception record when:
- A task cannot be mapped to an owner/project
- Evidence (before/after photo or Excel data) is missing for an item that requires it
- Excel is malformed (does not match the agreed schema)
- Data conflicts between chat and Excel

The Monthly Dataset contains only data that passes, with source references. Unresolved exceptions appear in the slides as "incomplete data" and are never hidden.

### 3.4 Monthly Workflow (FR-08 to FR-13)
```mermaid
stateDiagram-v2
  [*] --> COLLECTING
  COLLECTING --> FOLLOW_UP_PENDING: check point reached and someone has not submitted
  COLLECTING --> CONTENT_READY: data complete
  FOLLOW_UP_PENDING --> WAITING_FOR_REPLY: reminder sent
  WAITING_FOR_REPLY --> COLLECTING: reply received (resume)
  WAITING_FOR_REPLY --> FOLLOW_UP_PENDING: next reminder interval reached
  WAITING_FOR_REPLY --> CONTENT_READY: deadline reached (outstanding items flagged)
  CONTENT_READY --> PPTX_DRAFT
  PPTX_DRAFT --> MANAGER_REVIEW
  MANAGER_REVIEW --> PPTX_DRAFT: changes requested
  MANAGER_REVIEW --> [*]: approved
```

Details:
1. **EventBridge Scheduler (monthly)** creates a set of schedules per reporting cycle: cycle start, reminder points, and deadline.
2. **Step Functions Standard**, one execution per reporting month, keeps `reportMonth` as the idempotency key.
3. **Check submission status**: compare the required items per engineer against the data in `SubmissionStatus`.
4. **Send reminders**: use the Teams bot (proactive message) as the primary channel and email (Graph `sendMail`) as the fallback, as the customer confirms.
   - Record reminders in `Reminders` (sequence, channel, time) so reminders are not sent too often.
   - Use `waitForTaskToken` while awaiting a reply, storing the token in DynamoDB.
5. **Reply resumes the same cycle**: the bot webhook (a Bot Framework endpoint behind API Gateway + Lambda) validates the Bot Framework token and matches the reply to the reminder → `SendTaskSuccess`, or the next sync collects the new data.
6. **Deadline**: when the deadline arrives, stop waiting. Items still incomplete are flagged in the slides and in the manager review.
7. **Bedrock Claude**: summarize updates and analyze outstanding work, risks, and next actions from the Monthly Dataset one project at a time (avoiding an oversized context), then emit structured slide data.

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
Validator (Validator Lambda):
- Check against the schema and that the `layout` exists in the template.
- Numbers and tables sourced from Excel must match the source data (extracted from Excel by code; the model never types numbers).
- Every slide must have at least 1 entry in `sources`, except purely structural slides.
- Limit the text length per placeholder to prevent overflow.
- `BEFORE/AFTER` images must come in pairs, otherwise flag.

### 3.6 PPTX Generator (FR-15)
- **python-pptx** in Lambda (container image or layer) loads the template from S3 and fills in the data.
- Build a mapping between the `layout` in the schema and the template's slide layout/placeholders (configured once the real template is available).
- Charts: use python-pptx native charts so users can keep editing in PowerPoint.
- Images: resize while keeping the aspect ratio and place them in the designated placeholders.
- **Lambda limitations:** A file of ~50 slides with photos may be large and slow to process; memory and ephemeral storage must be sized accordingly. If the limits are exceeded, or if visual rendering checks are needed (for example converting to PDF/images with LibreOffice), move to an **ECS Fargate task**, as proposed in the option.
- **Layout check:** render samples to images to check for overflow during the PoC and test against the customer's real template (NFR-03).

### 3.7 SharePoint Publishing and Manager Review (FR-16, FR-17)
- Upload to the `Drafts` library/folder through Graph (large files use an upload session), named `ActionPlan_{reportMonth}_v{n}.pptx` so SharePoint versioning works.
- Notify the manager (Teams/Adaptive Card or email) with links and Approve / Request changes buttons.
- **Approve**: move or mark the file as final according to the agreed process (the system never publishes on its own).
- **Request changes**: the manager provides comments → the workflow creates the next version (back to `PPTX_DRAFT`) within the agreed number of rounds.
- The approval result is recorded in `Reports`.

## 4. Data Structures

**DynamoDB** (On-Demand, KMS, PITR)

| Table | PK | SK | Key attributes |
|---|---|---|---|
| `Engineers` | `engineerId` (Entra user id) | - | Name, Teams user/chat id, email |
| `Projects` | `projectId` | - | Name, owner |
| `Items` (action/task) | `reportMonth#projectId` | `itemId` | Name, owner, status, source data |
| `SubmissionStatus` | `reportMonth` | `engineerId#requirement` | `received`, `receivedAt`, `sourceRef` |
| `Reminders` | `reportMonth` | `engineerId#seq` | Channel, send time, `taskToken`, status |
| `Exceptions` | `reportMonth` | `exceptionId` | Type, detail, status |
| `Reports` | `reportMonth` | `version` | `s3Key`, `sharePointUrl`, status (`DRAFT`/`APPROVED`/`REVISION_REQUESTED`), approver |
| `SyncState` | `syncName` | - | delta/cursor |
| `Processed` | `sourceId#version` | - | `ttl` |

**S3** (SSE-KMS, Versioning, Block Public Access)

| Prefix | Content |
|---|---|
| `source/{reportMonth}/` | Excel snapshots and fetched messages |
| `media/{reportMonth}/` | Photos |
| `templates/` | PPTX template and layout mapping |
| `output/{reportMonth}/` | Generated PPTX files |

## 5. Security

| Topic | Approach |
|---|---|
| Entra ID | App registration requesting only what is needed, with Teams read, SharePoint, and mail sending separated; use a certificate instead of a secret where possible |
| Teams Bot | Register the bot (Azure Bot / Entra app) and validate the Bot Framework JWT on every request |
| Secrets | Secrets Manager, rotated per policy |
| IAM | Separate role per Lambda with least privilege |
| KMS | Encrypt S3, DynamoDB, SQS, and Logs |
| Prompt injection | Chat and file content are data, not instructions; Bedrock has no tools; output is validated with the schema |
| Release control | The system uploads only to Drafts and must never write directly to the executive folder |
| Personal data | Define the scope of chats read, the retention period, and notify users per policy/PDPA |

## 6. Monitoring

- Metrics: queue depth, DLQ, number of exceptions, reminder response rate, time to complete data, PPTX generation time, file size, Bedrock token usage
- Alarms: DLQ > 0, failed executions, Graph/Bot auth failures, PPTX generation failure, near the deadline with data still missing (notify the manager)
- Logging: structured JSON with `reportMonth` and `correlationId`

## 7. Requirement Coverage

| Requirement | Covered by |
|---|---|
| FR-01 to FR-04 | 3.1, 3.2 |
| FR-05 | 4 |
| FR-06, FR-07 | 3.3 |
| FR-08 to FR-12 | 3.4 |
| FR-13, FR-14 | 3.4, 3.5 |
| FR-15 | 3.6 |
| FR-16, FR-17 | 3.7 |
| FR-18 | 3.5 (`sources`) |
| NFR-01 | 3.5 |
| NFR-02 | 3.1, 3.4 |
| NFR-03 | 3.6 |
| NFR-04 | 5 |
| NFR-07 | 3.7 |

## 8. Open Issues and Risks

| Issue | Impact | Approach |
|---|---|---|
| Teams scope (chat vs channel) | Cannot determine permissions or the read method | Agree first and run a PoC for reading messages |
| Teams/protected API read permission | May not be approved | Confirm with the IT team; fallback is a dedicated channel or engineers uploading files |
| Installing the Teams bot in the tenant | Cannot send proactive messages | Request installation approval and set email as the fallback |
| Real template and layout mapping | Distorted slides | Get the template early and test with real samples |
| Excel format | Parsing errors | Define the schema and validate up front |
| ~50-slide PPTX size | Lambda timeout/memory | Test, tune, or use Fargate |
| Slide language (Thai/English/Japanese) | Fonts/line breaking | Confirm the language and the fonts in the template |
| Reminder frequency, deadline, escalation | Unknown | Agree with the customer |
| Engineers do not reply | Incomplete data | Flag in the slides and notify the manager at the deadline |
| Region ap-southeast-7 | Services may be unavailable | Verify, and fall back to ap-southeast-1 |
| Cost | Not yet estimated | Prepare separately with the Pricing Calculator per the pricing-rules |
