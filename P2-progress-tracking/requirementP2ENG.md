# Requirements: Project 02
## AI-Powered Project Progress Tracking

> Status: Draft for technical discussion (Proposed Design). Data access permissions and stage rules still need to be confirmed.

---

## 1. Overview and Business Objective

Consolidate technicians' updates from LINE (text/photos) and Microsoft 365 email (text/attachments) into reliable daily project progress reports.

- LINE: event-driven webhook
- Email: hourly sync
- AI analysis: one daily batch

## 2. Scope

### In scope
- Collect updates from LINE chat and Microsoft 365 email (text, photos, attachments).
- Associate updates with the relevant projects, tasks, and responsible personnel.
- Use AI to analyze activities and identify completed tasks, pending work, and outstanding items.
- Determine the current stage, track progress, and highlight blockers, delays, and risks.
- Generate a daily report with status changes and recommended next actions, delivered by Microsoft 365 email.

### Out of scope
- Letting AI estimate progress percentages (they must be calculated only by approved rules).
- Automatically modifying the project master data.

## 3. Stakeholders

| Role | Responsibility |
|---|---|
| Technicians | Send updates via LINE and email (user count not yet specified, TBD) |
| Manager / Stakeholders | Receive and review daily reports |
| Exception owner | Review updates that cannot be mapped or that conflict (a named person is required) |
| Customer IT team | Graph mailbox, SharePoint, and Entra ID permissions |

## 4. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The system shall receive text and photos from the LINE group through a webhook, verifying the signature before enqueueing. |
| FR-02 | The system shall sync Microsoft 365 email and attachments every hour using Graph delta query and store the delta token. |
| FR-03 | Both channels shall feed the same SQS queue, with a DLQ for failed events. |
| FR-04 | The system shall deduplicate and map updates to the correct project/task. |
| FR-05 | The system shall download and store photos and attachments in S3 while preserving source traceability. |
| FR-06 | The system shall sync the Project Master from Excel/SharePoint through Graph into DynamoDB. |
| FR-07 | The system shall trigger the daily analysis at the agreed cutoff time (not yet defined). |
| FR-08 | The Daily Orchestrator shall load updates, master data, and the previous day's snapshot. |
| FR-09 | Bedrock (Claude) shall extract task changes, completed/pending work, risks, and blockers as structured JSON, with evidence and uncertainty flags. |
| FR-10 | The Lambda (Business Rules) shall validate IDs and apply approved stage/milestone definitions. |
| FR-11 | The system shall calculate progress deterministically using the formula: Progress % = sum of the weights of completed and approved milestones. |
| FR-12 | If no rules/weights are defined, the system shall report "Not Quantified" and shall not generate a number. |
| FR-13 | The system shall store a Daily Snapshot in DynamoDB for trend comparison with the previous day and for audit. |
| FR-14 | The system shall flag unmapped, conflicting, or incomplete updates into Exceptions for human review. |
| FR-15 | The system shall generate the daily report (Lambda + Bedrock) covering progress, pending work, blockers, trends, status changes, and recommended next actions. |
| FR-16 | The system shall validate the report (metrics and source links) before sending. |
| FR-17 | The system shall archive the report and evidence in S3 and email it to Managers/Stakeholders through the Microsoft Graph API. |

## 5. Daily Batch Logic

1. Read project records and updates.
2. Claude extracts structured task changes.
3. Validate IDs, stages, and milestone weights.
4. Write the snapshot and flag unmapped/conflicting items.
5. Generate, validate, and email the report.

**Design principle:** Bedrock extracts project facts; Lambda applies the approved progress rules. Missing or ambiguous updates must be sent for review.

## 6. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Accuracy | AI must not estimate or invent percentages. Progress comes from rules only. |
| NFR-02 | Reliability | SQS + DLQ, retry, and idempotency to prevent duplicate or lost processing. |
| NFR-03 | Traceability | Every fact in a report must trace to its source (LINE/email/file). |
| NFR-04 | Security | Least-privilege IAM, Secrets Manager for secrets, KMS for encryption, Microsoft Entra ID for Graph permissions. |
| NFR-05 | Monitoring | CloudWatch logs/metrics/alarms, with alerts when messages reach the DLQ or a report fails. |
| NFR-06 | Data retention | Keep historical snapshots for audit and trend analysis. |
| NFR-07 | Scalability | A serverless architecture that accommodates an uncertain user count. |

## 7. Proposed Architecture

| Layer | Service / integration | Responsibility |
|---|---|---|
| 01 Ingestion | API Gateway · Lambda · Graph · EventBridge | LINE webhook and hourly delta email sync |
| 02 Delivery | SQS + DLQ · Lambda | Retry, dedup, source traceability |
| 03 Data Store | DynamoDB · S3 | Project master, task updates, evidence, reports |
| 04 AI Extraction | Bedrock Claude | Structure updates, identify blockers, no invented percentages |
| 05 Rules | Lambda (deterministic) | Stage transitions and milestone-weighted progress |
| 06 History | DynamoDB snapshots | Keep prior state for trends and audit |
| 07 Exceptions | DynamoDB + manual review | Flag unmapped, conflicting, or incomplete updates |
| 08 Distribution | Lambda · S3 · Graph | Validate, archive, and send the daily report |

**Cross-cutting controls:** IAM · Secrets Manager · KMS · CloudWatch · SQS DLQ · Idempotency · Microsoft Entra ID

## 8. Deliverables

- Daily Project Progress Reports
- Project Status Overview
- Progress Tracking
- Pending Activities
- Risk Highlights

## 9. Dependencies and Items to Confirm

| Item | Detail |
|---|---|
| Project master | Confirm the master data source (Excel/SharePoint) and its structure |
| Milestone weights / stage definitions | Must be approved by the customer before progress is calculated |
| Graph mailbox | Mailbox access for reading and sending email |
| Data cutoff | Daily data cutoff and report delivery time (TBD) |
| Exception owner | Person responsible for reviewing exceptions |
| User count | Not specified (TBD) |
| LINE | LINE OA permissions and access to the group chat |
| Bedrock | Verify Claude availability in the chosen region (default ap-southeast-7, fallback ap-southeast-1) |

## 10. Acceptance Criteria

1. Updates from LINE and email enter the same queue, without duplicates, and can be traced back to their source.
2. Each update is mapped to a project/task or flagged as an exception.
3. Progress is calculated only from approved milestone weights, and shows "Not Quantified" when no rules exist.
4. A daily snapshot exists and can be compared with the previous day.
5. Reports pass metric and link validation before sending, and reach Microsoft 365 email on time.
6. Messages that fail processing land in the DLQ and trigger an alert.

## 11. Assumptions

- Region ap-southeast-7 is the default per the pricing-rules; service availability must be verified.
- Report language (Thai/English/Japanese) is not specified.
- Daily message/email volume is not specified, so cost cannot yet be estimated.
- The AWS cost estimate will be prepared separately under the pricing-rules (not assessed in this document).
