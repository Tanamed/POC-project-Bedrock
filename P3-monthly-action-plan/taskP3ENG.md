# Task Plan: Project 03
## AI-Powered Monthly Action Plan Presentation

References: `requirementP3ENG.md`, `designP3.md` | Legend: `[ ]` not started | `[~]` in progress | `[x]` done
The "Ref" column lists the requirement (FR/NFR) and design section that each task supports.

---

## Phase 0: Confirm Requirements and Feasibility (Feasibility Gates)

The tasks in this phase decide whether the architecture is actually feasible in the customer tenant. Do them before development starts.

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 0.1 | Agree the Teams scope: chat or channel, and which chats/channels can be read | 3.1, 8 | Agreed list of IDs |
| [ ] 0.2 | PoC reading Teams messages through Graph in the real tenant (check application/delegated permissions and Microsoft's protected-API requirements) | 3.1 | Test messages retrieved, or a conclusion that the fallback plan is needed |
| [ ] 0.3 | Define a fallback if chats cannot be read (dedicated channel, delegated permission, or engineers upload files) | 8 | Fallback plan endorsed by the customer |
| [ ] 0.4 | Request Entra ID permissions: read SharePoint, send mail, and bot permissions, at minimum scope | 5, 8 | Admin consent completed |
| [ ] 0.5 | Request approval to install the Teams bot in the tenant and test a proactive message to an engineer | 3.4, 8 | An engineer confirms receiving a bot message |
| [ ] 0.6 | Obtain the real PowerPoint template and last month's sample Action Plan | 3.6, NFR-03 | File and layout list obtained |
| [ ] 0.7 | Agree the Excel format (schema) and the SharePoint folder structure / before-after photo naming | 3.1, 3.3 | Schema document |
| [ ] 0.8 | Agree what each engineer must submit each month (per-person requirements) | FR-10, 3.4 | Submission requirements table |
| [ ] 0.9 | Agree the monthly deadline, reminder schedule and frequency, primary/fallback channel, and escalation order | FR-08, FR-11, 3.4 | Agreed values recorded in config |
| [ ] 0.10 | Agree the approval process, the approver, and the number of revision rounds | FR-17, 3.7 | Process document |
| [ ] 0.11 | Confirm slide/reminder language and the fonts in the template | 8 | Language and fonts agreed |
| [ ] 0.12 | Check Bedrock Claude availability in ap-southeast-7 (fallback ap-southeast-1) | 8 | Result recorded |
| [ ] 0.13 | Choose IaC (CDK/Terraform), set up repo + CI, create KMS and Secrets Manager | 5, NFR-04 | Pipeline deploys to dev |

## Phase 1: Ingestion

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 1.1 | Create SQS + DLQ (KMS encrypted) | FR-03, NFR-02 | Retry and DLQ tested |
| [ ] 1.2 | `SyncState` and `Processed` (TTL) tables | 3.1, 4 | Created through IaC |
| [ ] 1.3 | Sync Lambda reads Teams (only designated chats/channels) with a cursor/delta, per the result of 0.2 | FR-01, FR-02, 3.1 | Only new in-scope messages are retrieved |
| [ ] 1.4 | Sync Lambda reads SharePoint with Drive delta and stores `eTag/cTag` | FR-01, 3.1 | Changed files are detected |
| [ ] 1.5 | Hourly EventBridge triggers the Sync Lambda | FR-01 | Runs every hour |
| [ ] 1.6 | Restrict reads to the ID list and the reporting month | FR-02 | Test confirms out-of-scope reads are impossible |
| [ ] 1.7 | Normalize Lambda: dedup (`sourceId + version`) and download files to S3 with a source snapshot | FR-04, 3.1 | Duplicates are processed once |
| [ ] 1.8 | Alarms: DLQ > 0, Graph auth failures | NFR-06, 6 | Alarms fire |

## Phase 2: Data Model and Data Quality Gate

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 2.1 | Create the `Engineers`, `Projects`, `Items`, `SubmissionStatus`, `Reminders`, `Exceptions`, `Reports` tables + PITR | FR-05, 4 | Schema matches the design document |
| [ ] 2.2 | Create S3 buckets (`source/`, `media/`, `templates/`, `output/`) with SSE-KMS, Versioning, Block Public Access | FR-05, 4 | Policy checks pass |
| [ ] 2.3 | Map owner/project/action (sender, tag/file name/sheet, Excel rows) | FR-04, 3.2 | Real-data test set |
| [ ] 2.4 | Excel parser per the agreed schema, with format validation | FR-04, 3.3 | Malformed files are flagged |
| [ ] 2.5 | Data Quality Gate: unmapped tasks, missing evidence, malformed Excel, conflicting data → exception | FR-06, 3.3 | Every test case creates an exception |
| [ ] 2.6 | Build the Monthly Dataset from data that passes, with source references | FR-07, 3.3 | Every item traces to its source |
| [ ] 2.7 | Track `SubmissionStatus` per engineer/requirement | FR-10, 3.4 | Status matches real data |

## Phase 3: Monthly Workflow and Follow-up (Agentic Follow-up)

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 3.1 | Monthly EventBridge Scheduler: cycle start, reminder points, and deadline | FR-08, 3.4 | A schedule is created per reporting cycle |
| [ ] 3.2 | Step Functions Standard per `reportMonth` (idempotency key) through states `COLLECTING` → `MANAGER_REVIEW` | FR-09, 5 | Execution passes through every state |
| [ ] 3.3 | Check submission status and identify who has not submitted, with owner and deadline | FR-10, 3.4 | Correct in the test set |
| [ ] 3.4 | Register the Teams bot (Entra app), expose an endpoint via API Gateway + Lambda, and verify the Bot Framework JWT on every request | FR-11, 5 | Requests with a bad token are rejected |
| [ ] 3.5 | Send reminders through the Teams bot (proactive message) and record them in `Reminders` | FR-11, 3.4 | Engineers receive messages and are not reminded more often than allowed |
| [ ] 3.6 | Fallback channel by email through Graph `sendMail` | FR-11, 3.4 | Used when the bot cannot deliver |
| [ ] 3.7 | `waitForTaskToken` stores the token in DynamoDB, receives the bot reply, and resumes the same cycle | FR-11, 3.4 | A reply makes the workflow continue |
| [ ] 3.8 | Handle duplicate replies, replies after timeout, and expired tokens | NFR-02 | No double resume or error |
| [ ] 3.9 | At the deadline: stop waiting, flag outstanding items, and pass on to Manager Review | FR-12, 3.4 | Outstanding items appear in the slides |
| [ ] 3.10 | Retry/Catch/timeout/escalation in Step Functions | NFR-02 | Simulated failure raises an alert |

## Phase 4: AI Analysis and Structured Slide Data

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 4.1 | Enable Claude in Bedrock and define IAM | FR-13 | Model invocation succeeds |
| [ ] 4.2 | Prompt: summarize updates, analyze outstanding work, risks, and next actions from the Monthly Dataset, project by project | FR-13, 3.4 | Output matches the schema |
| [ ] 4.3 | Define the structured slide data JSON schema (`layout`, `bullets`, `table`, `chart`, `images`, `sources`, `flags`) | FR-14, FR-18, 3.5 | Schema agreed with the generator |
| [ ] 4.4 | Validator: schema, `layout` exists in the template, every slide has `sources`, text length limits, BEFORE/AFTER photos come in pairs | FR-14, 3.5 | Invalid samples are rejected |
| [ ] 4.5 | Numbers/tables from Excel are extracted by code (the model never types numbers) and checked against the source | NFR-01, 3.5 | Numbers match Excel 100% in the test set |
| [ ] 4.6 | Show incomplete/unverified items (`MISSING_UPDATE`, `UNVERIFIED`) in slides | 3.3, 3.5 | Nothing is hidden |
| [ ] 4.7 | Test prompt injection through chat/file content | 5 | The model ignores embedded instructions |
| [ ] 4.8 | Test summary and next-action quality on real monthly data, reviewed by experts | 8 | Meets the agreed threshold |

## Phase 5: PPTX Generator

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 5.1 | Analyze the template: slide layouts, placeholders, fonts, and constraints | 3.6, NFR-03 | Layout summary table produced |
| [ ] 5.2 | Build the mapping between schema `layout` values and the template's layouts/placeholders | 3.6 | Every layout in use is covered |
| [ ] 5.3 | Build the Generator (python-pptx; container image or layer), load the template from S3, and populate it | FR-15, 3.6 | Produces a file that opens in PowerPoint |
| [ ] 5.4 | Native charts that remain editable in PowerPoint | FR-15, 3.6 | Charts match the data |
| [ ] 5.5 | Handle photos: resize, keep aspect ratio, place in placeholders, before/after pairs | FR-15, 3.6 | Photos are not distorted |
| [ ] 5.6 | Test ~50 slides with photos: time, memory, file size | 3.6, 8 | Within Lambda limits, or a documented decision to move to ECS Fargate |
| [ ] 5.7 | (If needed) Build an ECS Fargate task for rendering | 3.6 | Works in place of Lambda |
| [ ] 5.8 | Automated layout check (render to images to detect overflow) and test against the customer's real template | NFR-03, 3.6 | Check report meets the agreed threshold |
| [ ] 5.9 | Test language/fonts as agreed in 0.11 | 8 | Text does not break badly and no fonts are missing |

## Phase 6: SharePoint Publishing and Manager Review

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 6.1 | Upload files to the `Drafts` folder through Graph (upload session for large files), named `ActionPlan_{reportMonth}_v{n}.pptx` | FR-16, 3.7 | Versions are created in SharePoint |
| [ ] 6.2 | Block direct writes to the executive folder (restrict permissions) | NFR-07, 5 | Test confirms writing is impossible |
| [ ] 6.3 | Notify the manager (Teams/Adaptive Card or email) with Approve / Request changes links | FR-17, 3.7 | Manager receives the notification |
| [ ] 6.4 | Approve: mark the final file per the process; the system never publishes by itself | FR-17, 3.7 | `APPROVED` is recorded in `Reports` |
| [ ] 6.5 | Request changes: capture comments, create the next version, and return to `PPTX_DRAFT` within the agreed number of rounds | FR-17, 3.7 | The revision loop works |
| [ ] 6.6 | Record source-to-slide traceability (slide → data source) for audit | FR-18 | Can show which source each slide came from |

## Phase 7: Security and Operations

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 7.1 | Review Entra permissions and IAM for least privilege (use certificates instead of secrets where possible) | NFR-04, 5 | Passes review |
| [ ] 7.2 | Secrets Manager and rotation | 5 | No secrets in code |
| [ ] 7.3 | Metrics/alarms: DLQ, failed executions, auth failures, PPTX generation failures, near-deadline with data still missing | NFR-06, 6 | Dashboard and alarms ready |
| [ ] 7.4 | Structured logging (`reportMonth`, `correlationId`) | 6 | Verified |
| [ ] 7.5 | Data retention policy and user notification per policy/PDPA | 5 | Configured and documented |
| [ ] 7.6 | Write runbooks: DLQ, re-running a monthly cycle, bot outage, regenerating a file | 6 | Reviewed by the operations team |

## Phase 8: Testing and Handover

| # | Task | Ref | Done when |
|---|---|---|---|
| [ ] 8.1 | Unit/integration tests for every Lambda | All | Pass in CI |
| [ ] 8.2 | Test hourly sync restricted to the defined scope and without duplicates | Acceptance 1 | Pass |
| [ ] 8.3 | Test identification of non-submitters and reminders until complete or deadline | Acceptance 2 | Pass |
| [ ] 8.4 | Test that an engineer's reply continues the same cycle and unanswered items are flagged | Acceptance 3 | Pass |
| [ ] 8.5 | Test a ~50-slide PPTX with real monthly data against the existing template | Acceptance 4 | Photos, charts, and Excel data are correct |
| [ ] 8.6 | Check traceability on every slide | Acceptance 5 | Every slide that needs one cites its source |
| [ ] 8.7 | Test that output stays a draft until the manager approves | Acceptance 6 | Pass |
| [ ] 8.8 | Test abnormal cases: engineer does not reply, Excel malformed, bot cannot deliver, Graph outage | 3.3, 3.4 | The system degrades gracefully and alerts |
| [ ] 8.9 | Full-month UAT (or a simulated past month) with engineers and the manager | All | Customer sign-off |
| [ ] 8.10 | Estimate cost with the Pricing Calculator per the pricing-rules (On-Demand, 1-year, 3-year, storage, backup, monitoring, data transfer; include Fargate if used) | pricing-rules | Shareable URL and assumptions table produced |

## Dependencies

- In Phase 0, tasks 0.2 and 0.5 decide feasibility and must finish before investing in Phases 1 and 3.
- Task 0.6 (template) must finish before Phase 5.
- Phase 2 waits on Phase 1; Phase 4 waits on the Monthly Dataset from Phase 2.
- Phase 5 waits on the schema from 4.3.
- Phase 6 waits on Phase 5.
- Phases 3 and 4 can run in parallel once the Monthly Dataset exists.

## Risks Tracked During Delivery

| Risk | Watch at task |
|---|---|
| Teams chat cannot be read under permissions/policy | 0.2, 0.3 |
| Teams bot cannot be installed | 0.5, 3.6 |
| Template mismatch or distorted slides | 0.6, 5.2, 5.8 |
| ~50-slide file exceeds Lambda limits | 5.6, 5.7 |
| Wrong numbers in slides | 4.5, 8.5 |
| Engineers do not reply | 3.9, 8.8 |
| Malformed Excel | 2.4, 2.5 |
