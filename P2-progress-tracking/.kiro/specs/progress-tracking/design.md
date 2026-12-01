# Design Document: Project 02
## AI-Powered Project Progress Tracking

References: `requirementP2ENG.md` | Status: Draft for technical discussion (data permissions and stage rules to be confirmed)

---

## 1. Design Goals

| Principle | Approach |
|---|---|
| AI extracts facts; rules calculate numbers | Bedrock outputs structured JSON; a deterministic Lambda calculates the progress % |
| No invented numbers | With no rules/weights, report "Not Quantified" |
| Two channels, one queue | LINE (event) and email (hourly delta) feed the same SQS queue |
| Traceability | Every update stores a source reference and uses an idempotency key |
| Ambiguous data reaches a person | Exceptions go to manual review |

## 2. Architecture Overview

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

## 3. Component Details

### 3.1 Ingestion (FR-01, FR-02, FR-03)
**LINE**
- API Gateway HTTP API + Receiver Lambda verify `X-Line-Signature` (HMAC-SHA256 of the raw body), then send the event to SQS and return 200 immediately.

**M365 email**
- EventBridge triggers every hour → a Lambda calls Graph **delta query** for the designated mailbox/folder.
- Store the `deltaLink` in DynamoDB (`SyncState` table), updated only after enqueueing succeeds, so no data is lost.
- Fetch email details and attachments (large files use an upload session/streaming download) and send them to SQS as messages that reference the `messageId`.
- Restrict Graph permissions to the specified mailbox only (Exchange application access policy or RBAC for Applications, as supported by the tenant).

**Standard queue message format**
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
1. Idempotency: conditional put on `source#sourceMessageId`.
2. Download photos and attachments and store them in S3 at `updates/{yyyy}/{mm}/{dd}/{updateId}/...`.
3. Map project/task (see section 3.3).
4. Write `Updates` with status `MAPPED` or `UNMAPPED`.

**Project Master Sync (FR-06)**
- A scheduled Lambda reads Excel/SharePoint through Graph and upserts into `Projects`, `Tasks`, and `Milestones`.
- Validate the file schema; if malformed, stop and alert, and never overwrite good data.

### 3.3 Project/Task Mapping (FR-04)
Order of confidence:
1. A project/task code stated directly in the message or the email subject (regex per the code format the customer defines).
2. A project/site name that matches the project master (fuzzy, within a defined threshold).
3. Sender context (projects the sender is responsible for).
4. Not confident → `UNMAPPED` into Exceptions (never guess).

The confidence thresholds and code formats are values that must be confirmed with the customer.

### 3.4 Daily Batch (FR-07 to FR-14)
```mermaid
sequenceDiagram
  participant S as EventBridge Scheduler
  participant O as Lambda Orchestrator
  participant D as DynamoDB
  participant B as Bedrock Claude
  participant R as Lambda Business Rules
  S->>O: daily trigger (cutoff TBD)
  O->>D: load updates since previous cutoff + master + yesterday's snapshot
  O->>B: send one project at a time (chunked), request JSON
  B-->>O: structured task changes + evidence + uncertainty
  O->>R: validate ID / stage / milestone
  R->>D: write today's snapshot + exceptions
```

- The daily job should use **Step Functions (Standard) with a Map state** per project, so retries are per project and the whole batch need not re-run. This is a proposal in place of a single Lambda, because Lambda has a 15-minute maximum and the model context is limited. The final decision comes after the data volume is known.
- Send Bedrock one project at a time, together with the project's master data (the valid task/milestone list), so that results bind to real IDs.

**Claude output schema (FR-09)**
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
The schema must have no percentage field, and the Lambda rejects output containing fields outside the schema.

### 3.5 Business Rules and Calculation (FR-10 to FR-12)
- Verify that `taskId` and `milestoneId` exist. Output that references a non-existent ID → Exceptions.
- If evidence for the same milestone conflicts (for example one source says done and another says still pending) → Exceptions `CONFLICT`.
- Stage changes follow the approved transition table (values defined by the customer).
- **Formula:** `Progress % = Σ weight of milestones with status COMPLETED and approved`
- If a project has no approved milestones/weights, set `progress = "Not Quantified"`.
- Check that the project's weights sum to 100 (or the agreed value). If not, treat it as `Not Quantified` and alert.
- A milestone can be `COMPLETED` only when there is evidence meeting the agreed criteria (approver/file), not merely the AI's statement (the criteria must be confirmed).

### 3.6 Report (FR-15 to FR-17)
1. Fetch today's and yesterday's snapshots and calculate the delta in code.
2. Bedrock writes the descriptive text (blocker summary, trends, next actions) **from the numbers it is given and must never compute numbers itself**.
3. **Report Validation**: compare the numbers in the report with the snapshot, check that every evidence link exists in S3, and check that all sections are present. If validation fails, regenerate a limited number of times. If it still fails, alert the operator instead of sending a wrong report.
4. Store the report and evidence in S3, then send the email through Graph `sendMail` (large files use a time-limited pre-signed URL).
5. The "Exceptions awaiting review" section is always shown in the report.

## 4. Data Structures

**DynamoDB** (On-Demand, KMS, PITR)

| Table | PK | SK | Key attributes |
|---|---|---|---|
| `Projects` | `projectId` | - | Name, stage, owner |
| `Tasks` | `projectId` | `taskId` | Name, owner, status |
| `Milestones` | `projectId` | `milestoneId` | `weight`, `status`, `approved`, `completedAt` |
| `Updates` | `updateId` (or `source#sourceMessageId`) | - | Source, text, `s3Refs`, `mappingStatus`, `projectId`, `taskId`, `receivedAt` |
| `Snapshots` | `projectId` | `date` | Stage, progress (a number or `Not Quantified`), task summary, blockers, risks |
| `Exceptions` | `exceptionId` | - | Type (`UNMAPPED`/`CONFLICT`/`INCOMPLETE`), `updateId`, owner, status |
| `SyncState` | `syncName` | - | `deltaLink`, `lastRunAt` |

GSIs on `Updates`: by `projectId + receivedAt` and by `mappingStatus + receivedAt`.

**S3**: `updates/` (source files), `reports/{date}/` (reports and evidence); SSE-KMS encryption, Block Public Access.

## 5. Idempotency and Resilience

| Point | Mechanism |
|---|---|
| Duplicate LINE webhook | `webhookEventId` conditional put |
| Duplicate email from delta | Key `EMAIL#messageId` |
| Duplicate daily run | Key `projectId#date` for the snapshot (upsert), and check report status before sending so the email is not resent |
| Delta token | Updated only after enqueueing succeeds |
| Partial project failure | Map state retries separately, and the report lists projects that failed processing |

## 6. Security

| Topic | Approach |
|---|---|
| Secrets | LINE secret/token and Graph client secret/certificate in Secrets Manager |
| Microsoft Entra ID | App registration with application permissions, requesting only what is needed (Mail.Read, Mail.Send, readable Sites/Files) and scope-restricted by policy |
| IAM | Separate role per Lambda with least privilege |
| KMS | Encrypt S3, DynamoDB, SQS, and Logs |
| Network | WAF + throttling on API Gateway |
| Prompt injection | Email and messages are data, not instructions; Bedrock has no tools; output is validated with the schema |
| Personal data | Check PDPA and define the data retention period |

## 7. Monitoring

- Metrics: queue depth, DLQ, number of updates per day, `UNMAPPED` rate, number of exceptions, batch duration, email delivery success, Bedrock tokens
- Alarms: DLQ > 0, batch failure, report not sent within the defined time, Graph auth failure
- Logging: structured JSON with `updateId`/`projectId`

## 8. Requirement Coverage

| Requirement | Covered by |
|---|---|
| FR-01 to FR-03 | 3.1 |
| FR-04, FR-05 | 3.2, 3.3 |
| FR-06 | 3.2 |
| FR-07, FR-08 | 3.4 |
| FR-09 | 3.4 (schema) |
| FR-10 to FR-12 | 3.5 |
| FR-13, FR-14 | 3.5, 4 |
| FR-15 to FR-17 | 3.6 |
| NFR-01 | 3.4, 3.5 |
| NFR-02 | 5 |
| NFR-04 | 6 |

## 9. Open Issues and Risks

| Issue | Impact | Approach |
|---|---|---|
| Data cutoff and report delivery time | Cannot set the schedule | Agree with the customer |
| Milestone weights and stage definitions | Cannot calculate progress | Obtain approval before use; otherwise show Not Quantified |
| User count and message volume | Cannot estimate size and cost | Collect real data in the PoC |
| Exception owner | No one reviews | Name the person and an SLA |
| Project master format | Parsing errors | Agree the Excel/SharePoint template |
| Graph mailbox permissions | Cannot read/send mail | Request admin consent and a mailbox-scoping policy |
| Email unrelated to projects | Noise and privacy concerns | Filter by folder/sender/subject |
| Message language (Thai/English/Japanese) | Wrong extraction | Test extraction in every language actually used |
| Region ap-southeast-7 | Services may be unavailable | Verify, and fall back to ap-southeast-1 |
| Cost | Not yet estimated | Prepare separately with the Pricing Calculator per the pricing-rules |
