# Task Plan: Project 02
## AI-Powered Project Progress Tracking

References: `requirementP2ENG.md`, `designP2.md` | Legend: `[ ]` not started | `[~]` in progress | `[x]` done
The "Ref" column lists the requirement (FR/NFR) and design section that each task supports.

---

## Phase 0: Confirm Requirements and Prepare the Environment

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 0.1 | Agree the daily data cutoff time and report delivery time | FR-07, 9 | Agreed values recorded in config |
| [ ] 0.2 | Obtain a sample project master (Excel/SharePoint) and agree its schema | FR-06, 9 | Sample file and schema document obtained |
| [ ] 0.3 | Agree stage definitions, the stage-transition table, and approved milestone weights | FR-10, FR-11, 3.5 | Customer approval in writing |
| [ ] 0.4 | Define the criteria that make a milestone `COMPLETED` (evidence/approver) | 3.5 | Agreed criteria document |
| [ ] 0.5 | Name the Exception owner and the review SLA | FR-14, 9 | A person or team is named |
| [ ] 0.6 | Agree project/task code formats and the confidence thresholds for mapping | FR-04, 3.3 | Code-format document |
| [ ] 0.7 | Request LINE OA and Graph permissions (read mail, send mail, read SharePoint) scoped to specific mailboxes/sites | 3.1, 6 | Credentials obtained and a test call works |
| [ ] 0.8 | Identify the mailbox/folders and the email filter criteria (sender/subject) | 3.1, 9 | Agreed filter rules list |
| [ ] 0.9 | Estimate user count and daily LINE/email volume (from real data or customer-endorsed assumptions) | 9, 11 | Assumed figures recorded in the documentation |
| [ ] 0.10 | Confirm the report language(s) and message languages to support | 9 | Languages agreed |
| [ ] 0.11 | Check Bedrock Claude availability in ap-southeast-7 (fallback ap-southeast-1) | 9 | Result recorded |
| [ ] 0.12 | Choose IaC (CDK/Terraform), set up repo + CI, create KMS and Secrets Manager | 6, NFR-04 | Pipeline deploys to dev |

## Phase 1: Ingestion

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 1.1 | Create a single SQS + DLQ shared by both channels (KMS encrypted) | FR-03, NFR-02 | Retry and DLQ behavior tested |
| [ ] 1.2 | API Gateway + Receiver Lambda verify `X-Line-Signature` from the raw body, then enqueue | FR-01, 3.1 | Invalid signature is rejected |
| [ ] 1.3 | Define the standard queue message format (`source`, `sourceMessageId`, `attachments`) | 3.1 | Schema passes validation |
| [ ] 1.4 | Lambda syncs email with Graph delta query every hour (EventBridge) | FR-02, 3.1 | Only new/changed mail is retrieved |
| [ ] 1.5 | `SyncState` table stores `deltaLink`, updated only after enqueueing succeeds | NFR-02, 5 | A mid-run failure does not skip any email |
| [ ] 1.6 | Fetch attachments (including large files) and reference them in the queue message | FR-02, FR-05 | Multiple attachment types pass testing |
| [ ] 1.7 | Restrict Graph permissions to the specified mailbox only | 6 | Test confirms other mailboxes are not accessible |
| [ ] 1.8 | Alarms: DLQ > 0, queue depth, Graph/LINE auth failures | NFR-05, 7 | Alarm fires when a failure is simulated |

## Phase 2: Processing and Data Store

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 2.1 | Create the `Projects`, `Tasks`, `Milestones`, `Updates`, `Snapshots`, `Exceptions`, `SyncState` tables + GSIs + PITR | FR-13, 4 | Schema matches the design document |
| [ ] 2.2 | Create S3 buckets (`updates/`, `reports/`) with SSE-KMS, Block Public Access, lifecycle | 4, NFR-04 | Policy checks pass |
| [ ] 2.3 | Build the Message Processor: idempotency (`source#sourceMessageId`), partial batch response | FR-04, 5 | Re-sent messages are processed once |
| [ ] 2.4 | Download photos/attachments to S3 with source references | FR-05, NFR-03 | Every file traces back to its origin |
| [ ] 2.5 | Implement 4-step project/task mapping (code, fuzzy name, sender context, `UNMAPPED`) | FR-04, 3.3 | Real-data test set meets the agreed threshold |
| [ ] 2.6 | Create an `Exceptions` record when `UNMAPPED` and notify the owner | FR-14, 3.3 | Item enters the review queue |
| [ ] 2.7 | Build Project Master Sync: read Excel/SharePoint through Graph, validate schema, upsert | FR-06, 3.2 | A malformed file does not overwrite good data and raises an alert |
| [ ] 2.8 | Check the sum of milestone weights per project and alert when it differs from the agreed value | 3.5 | Projects with wrong weights are marked |

## Phase 3: Daily Batch Analysis (Bedrock)

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 3.1 | Decide the batch pattern: Step Functions Map per project or a single Lambda (based on real volume), and record the reasoning | 3.4 | Decision record |
| [ ] 3.2 | Create the daily EventBridge Scheduler at the cutoff time | FR-07 | Triggers on schedule |
| [ ] 3.3 | The Orchestrator loads updates, master data, and yesterday's snapshot | FR-08 | Complete data available per project |
| [ ] 3.4 | Write the prompt: extract task changes, blockers, and risks as JSON with evidence and uncertainty flags | FR-09, 3.4 | Output matches the schema |
| [ ] 3.5 | Define the JSON schema (no percentage field) and a validator that rejects out-of-schema fields | NFR-01, 3.4 | Output with forbidden fields is rejected |
| [ ] 3.6 | Chunk large per-project data to fit the context window | 3.4 | Projects with many updates do not fail |
| [ ] 3.7 | Test extraction accuracy on real data in every language in use | 9 | Accuracy report against expert-labelled ground truth |
| [ ] 3.8 | Test prompt injection through email/LINE content | 6 | The model ignores embedded instructions |

## Phase 4: Business Rules and Snapshots

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 4.1 | Check that `taskId`/`milestoneId` exist; if not → Exceptions | FR-10, 3.5 | Fake IDs do not pass |
| [ ] 4.2 | Detect conflicting evidence → Exceptions `CONFLICT` | FR-14, 3.5 | Conflict test cases are flagged |
| [ ] 4.3 | Apply the approved stage-transition table | FR-10, 3.5 | Invalid stage changes are rejected |
| [ ] 4.4 | Calculate `Progress % = Σ weight of COMPLETED and approved milestones` | FR-11 | Unit tests match customer-confirmed examples |
| [ ] 4.5 | If there are no approved milestones/weights → `Not Quantified` | FR-12 | No number is ever generated |
| [ ] 4.6 | Write `Snapshots` (upsert per `projectId#date`) | FR-13, 5 | Re-running creates no duplicate data |
| [ ] 4.7 | Calculate the delta vs. the previous day/trend in code | FR-13 | Numbers match the snapshot |

## Phase 5: Report and Distribution

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 5.1 | Design the report structure (status, progress, pending work, blockers, risks, trends, next actions, and an Exceptions section) | FR-15, 3.6 | Customer approves the layout |
| [ ] 5.2 | Bedrock writes text only from the numbers it is given | NFR-01, 3.6 | Numbers in the report match the snapshot |
| [ ] 5.3 | Report Validation: check numbers, that evidence links exist, and that all sections are present | FR-16, 3.6 | An invalid report is not sent |
| [ ] 5.4 | Limit regeneration attempts; if still failing, alert the operator instead of sending a bad report | 3.6 | Failure path tested |
| [ ] 5.5 | Store the report and evidence in S3 | FR-17 | Opens correctly |
| [ ] 5.6 | Send email through Graph `sendMail` (large files use a time-limited pre-signed URL) | FR-17, 3.6 | Test recipient receives the email |
| [ ] 5.7 | Prevent duplicate sends (check report status per day) | NFR-02, 5 | Re-running does not resend |
| [ ] 5.8 | The report lists projects that failed processing | 5 | Partial-project failure tested |

## Phase 6: Security and Operations

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 6.1 | Review per-Lambda IAM for least privilege | NFR-04, 6 | Passes review |
| [ ] 6.2 | Set up Secrets Manager and rotate secrets/certificates per policy | 6 | No secrets in code |
| [ ] 6.3 | WAF + throttling on API Gateway | 6 | Configured |
| [ ] 6.4 | Metrics/alarms: `UNMAPPED` rate, exception count, batch duration, email delivery success, token usage | NFR-05, 7 | Dashboard ready |
| [ ] 6.5 | Structured logging (`updateId`, `projectId`); never log secrets | 7 | Verified |
| [ ] 6.6 | Define data retention and PDPA handling | 6 | Agreed policy is configured |
| [ ] 6.7 | Write runbooks: DLQ, replay, delta-token reset, re-running a report | 5, 7 | Reviewed by the operations team |

## Phase 7: Testing and Handover

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 7.1 | Unit/integration tests for every Lambda and the rules | All | Pass in CI |
| [ ] 7.2 | Test that LINE + email enter the same queue, without duplicates, and trace to source | Acceptance 1 | Pass |
| [ ] 7.3 | Test mapping and exceptions for `UNMAPPED`/`CONFLICT` | Acceptance 2 | Pass |
| [ ] 7.4 | Test progress with approved milestones and the `Not Quantified` case | Acceptance 3 | Numbers match the formula |
| [ ] 7.5 | Test snapshots and comparison with the previous day | Acceptance 4 | Pass |
| [ ] 7.6 | Test that reports pass validation and reach M365 on time | Acceptance 5 | Pass |
| [ ] 7.7 | Test the DLQ and alerting | Acceptance 6 | Pass |
| [ ] 7.8 | Load-test at the expected volume (per 0.9) | NFR-07 | Batch finishes within the agreed time |
| [ ] 7.9 | UAT with real users during a trial period and collect feedback | All | Customer sign-off |
| [ ] 7.10 | Estimate cost with the Pricing Calculator per the pricing-rules | pricing-rules | Shareable URL and assumptions table produced |

## Dependencies

- Tasks 0.2, 0.3, and 0.4 must finish before Phase 4 (without approved weights the system shows Not Quantified).
- Phase 2 waits on Phase 1 (queue and message format).
- Phase 3 waits on 2.1, 2.5, and 2.7.
- Phase 5 waits on Phase 4.
- 7.10 can be done once the assumed figures from 0.9 exist.

## Risks Tracked During Delivery

| Risk | Watch at task |
|---|---|
| No approved weights/stage definitions | 0.3, 4.5 |
| Wrong project/task mapping | 2.5, 2.6, 7.3 |
| Wrong or guessed extraction | 3.5, 3.7 |
| An incorrect report is sent | 5.3, 5.4 |
| Irrelevant email disrupts the system | 0.8 |
| Graph permissions too broad | 1.7, 6.1 |
