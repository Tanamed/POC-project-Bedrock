# Design Document: Project 01
## AI-Powered Machine Breakdown Investigation

References: `requirementP1ENG.md` | Status: Draft for technical discussion (not yet validated against customer tenant policies)

---

## 1. Design Goals

| Principle | Approach |
|---|---|
| Fast webhook response | API Gateway + Lambda verify the signature and enqueue to SQS immediately; no analysis inside the request |
| No loss, no duplicates | SQS + DLQ (at-least-once) combined with idempotency via DynamoDB conditional writes |
| Wait for people without wasting resources | Step Functions Standard + `waitForTaskToken` |
| AI must have evidence | RAG from Bedrock Knowledge Bases; output is structured JSON with citations |
| Operational safety | Root causes are "provisional" until a person confirms; no tool can command machinery |
| Traceability | Store every message, photo, and finding, linked to the Case ID |

## 2. Architecture Overview

```mermaid
flowchart LR
  T[Technicians ~20<br/>LINE group] --> L[LINE Platform]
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
  SFN -->|insufficient info| PUSH[Lambda: LINE Push<br/>+ task token]
  PUSH --> L
  SFN -->|sufficient| FIND[Save findings]
  FIND --> DDB
  EB[EventBridge Scheduler<br/>daily / weekly] --> RPT[Step Functions: Report Workflow]
  RPT --> BR[Bedrock: generate report]
  RPT --> S3R[(S3 reports)]
  RPT --> GR[Lambda: Graph sendMail]
  GR --> MGR[Head Technical / Manager<br/>Microsoft 365]
```

There are two separate main paths:
1. **Case flow**: event-driven from LINE.
2. **Report flow**: schedule-driven (EventBridge Scheduler).

## 3. Component Details

### 3.1 Intake (FR-01, FR-03)
- **API Gateway (HTTP API)** exposes `POST /line/webhook`.
- **Webhook Receiver Lambda**
  - Verify the `X-Line-Signature` header using HMAC-SHA256 of the raw body with the channel secret (fetched from Secrets Manager and cached in the execution environment).
  - If the signature is invalid, return 401 and do not enqueue.
  - Send each event to SQS and return 200 immediately.
- The raw body must be used for signature verification before parsing the JSON.

### 3.2 Reliability (FR-04, NFR-02)
- **SQS Standard** + **DLQ** (`maxReceiveCount` defaults to 5, adjustable).
- **Message Processor Lambda** (SQS trigger, partial batch response)
  1. Dedup: `PutItem` into the `ProcessedEvents` table with `attribute_not_exists`, using `webhookEventId` as the key (TTL as configured).
  2. Download the photo from the LINE Content API (using the message id) and store it in S3.
  3. Case correlation (see section 4).
  4. Start or signal Step Functions.
- CloudWatch Alarm when the DLQ has messages (NFR-07).

### 3.3 Case Store (FR-05, NFR-05)
See the data structures in section 5.

### 3.4 Orchestration (FR-08 to FR-11)
**Step Functions Standard**, one execution per case (see section 6), is responsible for branching, waiting, timeout, escalation, and finalization.

### 3.5 Agent / Model (FR-06, FR-07, FR-12)
- **Agent Invoker Lambda** calls the Bedrock AgentCore agent with the case context (messages, photos from S3, history).
- **Tools the agent is allowed to call (allow-list)**

  | Tool | Purpose |
  |---|---|
  | `search_knowledge` | Search manuals/SOPs/error codes in the Knowledge Base |
  | `search_case_history` | Search related maintenance history |
  | `get_case_context` | Read the case's messages and photos |
  | `submit_assessment` | Submit the result as structured JSON (does not write data directly) |
- **No tool can command equipment** (NFR-01).
- **Claude (multimodal)** analyzes photos and text; output must match the schema below.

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

A Lambda validates the schema and enforces `status = PROVISIONAL` before saving. If the JSON is malformed, retry a limited number of times, then escalate.

### 3.6 Knowledge (FR-17)
- Sync documents from SharePoint to S3 with a Lambda + Graph API (on a schedule), then trigger Knowledge Base ingestion.
- Store per-document metadata: machine model, version, language, and source, for filtering and citations.
- Manual quality (scan/OCR) is the main determinant of accuracy and must be tested with real samples.

### 3.7 Reporting (FR-14 to FR-16)
- **EventBridge Scheduler** triggers daily and weekly runs.
- **Report Workflow (Step Functions)**: fetch cases in the period → Bedrock summary → verify numbers and evidence links → generate HTML/PDF with photos → store in S3 → send email through Graph `sendMail` (or attach a pre-signed link if the file is large).
- Reports keep the status `PENDING_REVIEW` until the Head Technical approves.

## 4. Case Correlation

| Order | Condition | Result |
|---|---|---|
| 1 | The message cites a Case ID (for example a reply to the system's push message), or is a reply/quote of a system message | Attach to that case |
| 2 | The same technician has a case in `WAITING_FOR_TECHNICIAN` | Attach to that case |
| 3 | No condition matches | Open a new case (`NEW`) |

When ambiguous (for example the technician has several cases awaiting a reply), the system asks the technician to specify the Case ID instead of guessing.

## 5. Data Structures

**DynamoDB** (On-Demand, KMS encryption, PITR enabled)

| Table | Partition key | Sort key | Key attributes |
|---|---|---|---|
| `Cases` | `caseId` | - | `status`, `technicianId`, `machineId`, `createdAt`, `taskToken`, `waitDeadline`, `executionArn` |
| `CaseEvents` | `caseId` | `ts#eventId` | Type (message/photo/system), text, `s3Key`, `lineMessageId` |
| `Findings` | `caseId` | `version` | Analysis JSON, `status`, `approvedBy`, `approvedAt` |
| `ProcessedEvents` | `webhookEventId` | - | `ttl` |
| `Technicians` | `lineUserId` | - | Name, team, active status |

GSIs on `Cases`: by `technicianId + status` (find awaiting cases) and by `status + createdAt` (reports).

**S3** (SSE-KMS, Block Public Access, Versioning)

| Prefix | Content |
|---|---|
| `evidence/{caseId}/` | Photos and files from technicians |
| `manuals/` | Manuals and SOPs for the Knowledge Base |
| `reports/{yyyy}/{mm}/` | Generated reports |

Set lifecycle rules according to the data retention policy specified by the customer.

## 6. Case Workflow (Step Functions Standard)

```mermaid
stateDiagram-v2
  [*] --> NEW
  NEW --> ANALYZING: start execution
  ANALYZING --> WAITING_FOR_TECHNICIAN: insufficient info
  WAITING_FOR_TECHNICIAN --> ANALYZING: LINE reply (SendTaskSuccess)
  WAITING_FOR_TECHNICIAN --> ESCALATED: timeout
  ANALYZING --> FINDINGS_READY: sufficient info
  FINDINGS_READY --> MANAGER_REVIEW
  MANAGER_REVIEW --> [*]
  ESCALATED --> MANAGER_REVIEW
```

Steps in an execution:
1. `AnalyzeCase` calls the Agent Invoker.
2. `Choice`: if `sufficient == true` go to `SaveFindings`, otherwise go to `AskTechnician`.
3. `AskTechnician` uses `lambda:invoke.waitForTaskToken` to send a LINE Push (including the Case ID in the message) and stores the task token in `Cases`.
4. When the Message Processor finds a reply that matches the case, it calls `SendTaskSuccess` with the message and loops back to `AnalyzeCase`.
5. `HeartbeatSeconds`/`TimeoutSeconds` define the wait time. On timeout, send one reminder, then escalate to the manager.
6. Limit the maximum number of follow-up rounds (3 suggested by default) to prevent endless loops.
7. `SaveFindings` writes `Findings` and sets the status to `FINDINGS_READY`.

Retry/Catch: every task has exponential-backoff retry and a Catch to a failure state that alerts the operators.

## 7. Integration

| System | Connection method | Notes |
|---|---|---|
| LINE Messaging API | Webhook to receive, Push API to send, Content API to fetch photos | Needs a LINE OA that can join the group; check rate limits |
| Microsoft Graph | App-only (client credentials) `sendMail` | Needs admin consent; restrict permissions to the sending mailbox by policy |
| SharePoint | Graph Drive API | Read-only, using delta query |
| Bedrock | Claude, Knowledge Bases, AgentCore | Check availability in the region first |

## 8. Security

| Topic | Approach |
|---|---|
| Secrets | LINE channel secret/token and Graph client secret in Secrets Manager |
| IAM | Separate role per Lambda with least privilege and explicit resource ARNs |
| Encryption | KMS (customer managed key) for S3, DynamoDB, SQS, and CloudWatch Logs |
| Network | API Gateway is public only for the webhook; use WAF and throttling |
| Personal data | Photos and messages may contain personal data; define retention and rights per PDPA |
| Prompt injection | Technician messages and document content are data, not instructions; restrict tools with an allow-list; validate output with the schema |
| Guardrails | Use Bedrock Guardrails where appropriate and enforce `PROVISIONAL` |

## 9. Monitoring and Operations

- **Metrics**: queue depth, age of oldest message, number of DLQ messages, time from receiving a message to the first reply, number of failed executions, Bedrock token usage
- **Alarms**: DLQ > 0, execution failed, Lambda error rate, Graph/LINE 4xx-5xx
- **Logging**: structured JSON containing `caseId` and `correlationId`; never log secrets
- **X-Ray/Tracing** enabled on Lambda and Step Functions
- **IaC**: AWS CDK or Terraform proposed (to confirm with the team), with separate dev/prod environments

## 10. Requirement Coverage

| Requirement | Covered by |
|---|---|
| FR-01, FR-03 | 3.1 |
| FR-02 (supplementary email channel) | **Not in the architecture diagram.** Proposal: add Graph mail delta sync, the same as Project 2, if the customer confirms |
| FR-04, FR-05 | 3.2, 4, 5 |
| FR-06 to FR-13 | 3.5, 6 |
| FR-14 to FR-16 | 3.7 |
| FR-17 | 3.6 |
| NFR-01 | 3.5, 8 |
| NFR-02 | 3.2 |
| NFR-04 | 8 |
| NFR-07 | 9 |

## 11. Open Issues and Risks

| Risk / issue | Impact | Approach |
|---|---|---|
| A LINE OA that can read group messages is required | The system cannot receive data | Confirm permissions at the start |
| Manual quality (OCR/language) | RAG answers are inaccurate | Test retrieval with a real question set |
| Latency target not yet defined | Cannot choose model/size | Agree an SLA, then measure with a PoC |
| Wrong case correlation | Data from different cases mixes | Ask for Case ID confirmation when ambiguous |
| Hallucination | Wrong advice | Enforce citations, `PROVISIONAL`, and human confirmation |
| Source of maintenance history | Format/location unknown | Identify the data source and import method |
| Customer tenant policy | May block Graph/SharePoint | Check with the IT team |
| Region ap-southeast-7 | Bedrock/AgentCore services may be unavailable | Verify, and fall back to ap-southeast-1 |
| Cost | Not yet estimated | Prepare separately with the Pricing Calculator per the pricing-rules |
