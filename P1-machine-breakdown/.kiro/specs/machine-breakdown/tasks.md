# Task Plan: Project 01
## AI-Powered Machine Breakdown Investigation

References: `requirementP1ENG.md`, `designP1.md` | Legend: `[ ]` not started | `[~]` in progress | `[x]` done
The "Ref" column lists the requirement (FR/NFR) and design section that each task supports.

---

## Phase 0: Confirm Requirements and Prepare the Environment

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 0.1 | Confirm LINE OA permissions to join the technicians' group and read messages/photos | Gate: LINE OA | Channel secret and access token obtained; a test webhook receives messages from the real group |
| [ ] 0.2 | Request Microsoft Graph permissions (send mail, read SharePoint) with mailbox/site scope restrictions | Gate: Graph, 7 | App registration and admin consent obtained; `sendMail` to a test recipient works |
| [ ] 0.3 | Collect manuals, SOPs, error codes, and sample maintenance history | FR-07, FR-17, 3.6 | Sample document set obtained, with machine model/language/file format identified |
| [ ] 0.4 | Identify the source and format of the "maintenance history" | FR-07, 11 | Document describing location, format, and import method |
| [ ] 0.5 | Agree the latency target, technician-wait timeout, and maximum number of follow-up rounds | NFR-03, FR-11, 6 | Agreed values recorded in config and documentation |
| [ ] 0.6 | Confirm whether the email channel is required (FR-02) | FR-02, 10 | Customer replies in writing |
| [ ] 0.7 | Confirm report and conversation language, and PDPA/data-retention requirements | 8, 11 | Retention policy and language agreed |
| [ ] 0.8 | Check Bedrock availability (Claude, Knowledge Bases, AgentCore) in ap-southeast-7 | 11 | Result recorded; if unavailable use ap-southeast-1 and record the reason |
| [ ] 0.9 | Choose the IaC tool (CDK or Terraform) and set up the project structure + CI | 9 | Repo ready with a pipeline that deploys to dev |
| [ ] 0.10 | Create the KMS key and Secrets Manager entries, and store the LINE/Graph secrets | 8, NFR-04 | No secrets in code or logs |

## Phase 1: Ingestion and Reliability

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 1.1 | Create SQS + DLQ (`maxReceiveCount` from config) with KMS encryption | FR-03, NFR-02, 3.2 | Repeatedly failing messages land in the DLQ |
| [ ] 1.2 | Create API Gateway HTTP API `POST /line/webhook` + WAF/throttling | FR-01, 3.1, 8 | Endpoint responds over HTTPS |
| [ ] 1.3 | Build the Webhook Receiver Lambda: verify `X-Line-Signature` from the raw body, enqueue to SQS, return 200 | FR-03, 3.1 | Invalid signature gets 401 and is not enqueued; unit tests cover it |
| [ ] 1.4 | Create the `ProcessedEvents` (TTL) and `Technicians` tables | FR-04, 5 | Created through IaC |
| [ ] 1.5 | Build the Message Processor: dedup with conditional put, partial batch response | FR-04, 3.2 | Replaying the same event is processed once |
| [ ] 1.6 | Download photos/files from the LINE Content API into S3 `evidence/{caseId}/` | FR-05, 3.2 | Photos open correctly and are SSE-KMS encrypted |
| [ ] 1.7 | Alarms: DLQ > 0, queue depth, age of oldest message | NFR-07, 9 | Alarm notifies when a failure is simulated |

## Phase 2: Case Store and Case Correlation

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 2.1 | Create the `Cases`, `CaseEvents`, and `Findings` tables + GSIs, with PITR enabled | FR-13, NFR-05, 5 | Schema matches the design document |
| [ ] 2.2 | Create S3 buckets (evidence, manuals, reports) with SSE-KMS, Block Public Access, Versioning, and lifecycle | 5, NFR-04 | Policy checks pass |
| [ ] 2.3 | Implement 3-step Case Correlation (Case ID/reply, case awaiting reply, open new case) | FR-04, 4 | Test suite covers a technician with multiple cases |
| [ ] 2.4 | For ambiguous messages, ask the technician for the Case ID instead of guessing | 4, 11 | Tests show data is never attached to the wrong case |
| [ ] 2.5 | Record every message/photo as `CaseEvents` with `lineMessageId` | NFR-05 | Full traceability verified |

## Phase 3: Knowledge Base (RAG)

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 3.1 | Build a Lambda that syncs SharePoint → S3 `manuals/` through Graph (delta) on a schedule | FR-17, 3.6 | New/changed files appear in S3 automatically |
| [ ] 3.2 | Create the Bedrock Knowledge Base + data source + ingestion job | FR-07, 3.6 | Ingestion succeeds |
| [ ] 3.3 | Add metadata (machine model, version, language) for filtering and citations | 3.6 | Queries can be filtered by machine model |
| [ ] 3.4 | Build a retrieval test question set from real data and measure accuracy | 11 | Results report and pass threshold agreed with the customer |
| [ ] 3.5 | Check document quality (scan/OCR/language) and report unusable documents | 11 | List of documents needing fixes sent to the customer |

## Phase 4: Agent and Model

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 4.1 | Enable the Claude model in Bedrock and define IAM | FR-06 | Model invocation succeeds |
| [ ] 4.2 | Design prompts/system instructions: cite evidence, do not guess, state confidence | NFR-08 | Passes the test suite |
| [ ] 4.3 | Build tools: `search_knowledge`, `search_case_history`, `get_case_context`, `submit_assessment` (allow-list only) | FR-06, FR-07, 3.5 | The agent can call only these tools |
| [ ] 4.4 | Create the AgentCore agent and the Agent Invoker Lambda | FR-06, 3.5 | A test case can be analyzed |
| [ ] 4.5 | Define the analysis JSON schema and a validator (enforce `status = PROVISIONAL`) | FR-12, FR-13, 3.5 | Output that violates the schema is retried/rejected |
| [ ] 4.6 | Multimodal analysis (damage photos / error screens) | FR-06 | Tested with real photos, at least the agreed sample set |
| [ ] 4.7 | Test prompt injection through technician messages and manual content | 8 | The agent ignores embedded instructions and calls no tool outside the allow-list |
| [ ] 4.8 | Configure Bedrock Guardrails as appropriate | 8 | Enabled and tested |

## Phase 5: Orchestration and Human-in-the-Loop

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 5.1 | Create Step Functions Standard (Case Workflow): `AnalyzeCase` → Choice → `AskTechnician`/`SaveFindings` | FR-08, 6 | Executions run through both branches |
| [ ] 5.2 | Build the LINE Push Lambda + `waitForTaskToken`; store the token and Case ID | FR-09, FR-10, 6 | The technician receives a question containing the Case ID |
| [ ] 5.3 | When a reply matches the case, call `SendTaskSuccess` and loop back to `AnalyzeCase` | FR-10 | The same case continues with no Lambda left waiting |
| [ ] 5.4 | Define timeout, one repeat reminder, escalation to the manager, and a round limit | FR-11, 6 | Simulated timeout escalates correctly |
| [ ] 5.5 | Define Retry (exponential backoff) and Catch into a failure state with alerting | NFR-02, 6 | Simulated failure raises an alert |
| [ ] 5.6 | `SaveFindings` writes `Findings` and moves state `FINDINGS_READY` → `MANAGER_REVIEW` | FR-12, FR-13 | Saved with complete evidence |
| [ ] 5.7 | Handle expired/duplicate task tokens (duplicate reply, reply after timeout) | 6, NFR-02 | No error and no double resume |

## Phase 6: Reporting

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 6.1 | Create daily and weekly EventBridge Schedulers (times as agreed) | FR-14, 3.7 | The schedule triggers the workflow |
| [ ] 6.2 | Build the Report Workflow: fetch cases → Bedrock summary → verify numbers/evidence links | FR-14, 3.7 | Test report matches the case data |
| [ ] 6.3 | Generate the report (HTML/PDF) with photos and findings and store it in S3 | FR-14 | Report opens and photos all display |
| [ ] 6.4 | Send email through Graph `sendMail` (large files use a time-limited pre-signed URL) | FR-15, 3.7 | Test recipient receives the full email |
| [ ] 6.5 | Approval step by the Head Technical, with status recorded | FR-16, 3.7 | `PENDING_REVIEW` → `APPROVED` is recorded |
| [ ] 6.6 | Prevent duplicate sends (idempotency per report period) | NFR-02 | Re-running does not resend the email |

## Phase 7: Security and Operations

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 7.1 | Review per-Lambda IAM roles for least privilege with explicit resource ARNs | NFR-04, 8 | Passes review/IAM Access Analyzer |
| [ ] 7.2 | Enable X-Ray and structured logging (`caseId`, `correlationId`); never log secrets | 9 | Requests can be traced across services |
| [ ] 7.3 | Set metrics/alarms (failed executions, error rate, Graph/LINE 4xx-5xx, token usage) | NFR-07, 9 | Dashboard and alarms ready |
| [ ] 7.4 | Define data retention per PDPA (lifecycle/TTL) | 8 | Configured per the agreed policy |
| [ ] 7.5 | Write runbooks: DLQ, replay, user-reported issues, secret rotation | 9 | Runbook reviewed by the operations team |

## Phase 8: Testing and Handover

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 8.1 | Unit and integration tests (webhook → queue → workflow) | All | Pass in CI |
| [ ] 8.2 | End-to-end test with a test LINE group: send message/photo, insufficient info, reply, receive findings | Acceptance 1-3 | All scenarios pass |
| [ ] 8.3 | Test the DLQ and recovery | Acceptance 5 | Failed messages land in the DLQ and trigger an alert |
| [ ] 8.4 | Test daily/weekly reports delivered to Microsoft 365 email | Acceptance 4 | Recipient verifies content and photos |
| [ ] 8.5 | Verify there is no tool/function that controls machinery | Acceptance 6 | Review report |
| [ ] 8.6 | Measure actual latency against the target | NFR-03 | Measurement report |
| [ ] 8.7 | UAT with a small group of technicians and collect feedback | All | Customer sign-off |
| [ ] 8.8 | Estimate cost with the Pricing Calculator per the pricing-rules (On-Demand, 1-year, 3-year, storage, backup, monitoring, data transfer) | pricing-rules | Shareable URL and assumptions table produced |

## Dependencies

- Phase 0 must deliver 0.1, 0.2, and 0.8 before Phases 1, 3, and 6 start.
- Phase 4 waits on Phase 3 (Knowledge Base) and 2.1.
- Phase 5 waits on Phases 2 and 4.
- Phase 6 waits on case data from Phase 5.
- 8.8 can run in parallel once usage volume is known.

## Risks Tracked During Delivery

| Risk | Watch at task |
|---|---|
| LINE OA/Graph permissions not granted | 0.1, 0.2 |
| Low-quality manuals make RAG inaccurate | 3.4, 3.5 |
| Wrong case correlation | 2.3, 2.4 |
| Model gives unsupported information | 4.2, 4.5, 4.7 |
| Bedrock services unavailable in the primary region | 0.8 |
