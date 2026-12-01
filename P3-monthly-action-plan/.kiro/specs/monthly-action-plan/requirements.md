# Requirements: Project 03
## AI-Powered Monthly Action Plan Presentation

> Status: Draft for technical discussion (Proposed Design). Pending validation of the customer M365 tenant, data, and template.

---

## 1. Overview and Business Objective

Reduce manual effort in monthly executive reporting by consolidating updates from 3 engineers via Microsoft Teams chat, together with Excel data and before/after photos from SharePoint, and generating a PowerPoint presentation (approximately 50 slides) using the corporate template.

## 2. Scope

### In scope
- Collect updates from Teams chat (approximately 3 engineers), Excel files, and before/after photos from SharePoint.
- Monitor submission status and identify team members who have not provided required updates.
- Send reminders and follow-ups through Teams or email until the required information is collected or the reporting deadline is reached.
- Use AI to consolidate updates, analyze outstanding activities, identify risks, and recommend next actions.
- Generate the monthly Action Plan PowerPoint (~50 slides) from the existing corporate template, including photos, charts, and Excel data.
- Store the file in SharePoint and submit it for management review.

### Out of scope
- Publishing a presentation without manager approval.
- Reading chats or files outside the selected scope (selected chats, files, and reporting month).

## 3. Stakeholders

| Role | Responsibility |
|---|---|
| Engineers (~3) | Send updates via Teams, Excel files, and photos; respond when followed up |
| Manager | Review, approve, or request changes to the presentation |
| Customer IT team | Entra ID permissions, Graph API, Teams bot installation, SharePoint |

## 4. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The system shall sync selected Teams messages and SharePoint files (Excel, photos) every hour through the Microsoft Graph API. |
| FR-02 | The system shall restrict reading to the designated chats, files, and reporting month. |
| FR-03 | Ingested data shall pass through an SQS + DLQ queue for retry and failure recovery. |
| FR-04 | The system shall normalize data by deduplicating and mapping owner, project, and action items. |
| FR-05 | The system shall store task state, owners, pending replies, and reminder state in DynamoDB, and Excel files, photos, snapshots, and PPTX assets in S3. |
| FR-06 | The Data Quality Gate shall detect unmapped tasks, missing evidence, or missing ownership, and create an exception record. |
| FR-07 | The system shall build a validated Monthly Dataset with evidence. |
| FR-08 | EventBridge shall define the monthly deadline and reminder schedule. |
| FR-09 | Step Functions Standard shall control the monthly cycle, including retry, waiting for people, timeout, and escalation. |
| FR-10 | The system shall identify who has not submitted data, with the owner and deadline. |
| FR-11 | The system shall send reminders through a Teams bot or email, wait for a reply, and resume the same cycle when a reply arrives. |
| FR-12 | Items that remain unanswered shall be flagged until the reporting deadline. |
| FR-13 | Bedrock Claude shall consolidate updates, analyze outstanding activities, identify risks, and recommend next actions as structured slide data. |
| FR-14 | The system shall validate the structured slide data from Bedrock before generating the file. |
| FR-15 | The PPTX Generator shall create the presentation (~50 slides) from the existing template, including photos, charts, and Excel data. |
| FR-16 | The system shall upload a versioned draft to SharePoint through the Graph API. |
| FR-17 | A manager shall be able to approve or request changes, and review is required before every release. |
| FR-18 | Slide content shall be traceable to its source data (source-to-slide traceability). |

## 5. Monthly State Machine

`COLLECTING` → `FOLLOW_UP_PENDING` → `WAITING_FOR_REPLY` → `CONTENT_READY` → `PPTX_DRAFT` → `MANAGER_REVIEW`

| State | Meaning |
|---|---|
| COLLECTING | Hourly Teams + SharePoint ingestion |
| FOLLOW_UP_PENDING | One or more engineers have not submitted updates |
| WAITING_FOR_REPLY | Bot reminder sent; waiting for a reply or timeout |
| CONTENT_READY | Validated summary and actions are ready |
| PPTX_DRAFT | The existing template has been populated |
| MANAGER_REVIEW | Awaiting approval or a change request |

## 6. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Accuracy | Every number and statement in a slide must come from source data. No fabricated data. |
| NFR-02 | Reliability | SQS + DLQ, retry, idempotency, and timeout/escalation in Step Functions. |
| NFR-03 | Template quality | The output layout must be tested against the customer's actual template. |
| NFR-04 | Security | Least privilege for Entra ID/Graph, secrets in Secrets Manager, data encrypted with KMS. |
| NFR-05 | Traceability | Keep PPTX versions and source data snapshots. |
| NFR-06 | Monitoring | CloudWatch logs/alarms, with alerts when the DLQ receives messages or file generation fails. |
| NFR-07 | Human oversight | A manager must review before release. |

## 7. Proposed Architecture

| Layer | AWS service / integration | Responsibility |
|---|---|---|
| 01 Intake | Graph API · Lambda · EventBridge | Hourly sync of Teams chat and SharePoint files |
| 02 Reliability | SQS + DLQ | Dedup, retry, dead-letter recovery |
| 03 State / Files | DynamoDB · S3 | Project owners, replies, Excel, photos, template |
| 04 Orchestration | Step Functions Standard | Monthly cycle: wait, retry, timeout, escalation |
| 05 Reasoning | Bedrock Claude | Summaries, proposed actions, structured output |
| 06 Communication | Teams Bot · Graph API | Send reminders via bot and read updates via Graph |
| 07 PPTX / Delivery | Lambda (python-pptx) · Graph · Fargate (optional) | Render PPTX, validate, and upload to SharePoint |

**Note:** Fargate/ECS is optional for complex rendering, and the final slides must be validated against the customer's existing template.

## 8. Deliverables

- Monthly Action Plan PowerPoint
- Consolidated Project Updates
- Recommended Next Actions
- Supporting Evidence

## 9. Dependencies and Risks (Implementation Gates)

| Item | Detail |
|---|---|
| Teams scope | Must agree whether to use chat or channel |
| Entra ID permissions | Permissions to read Teams messages and to send messages through the bot must be requested and configured separately |
| Teams bot installation | The bot must be installed in the customer tenant |
| PPT template | The actual template is required and its layout must be tested |
| Excel / photos | The data format and SharePoint location must be defined |
| Traceability | Slide content must be linked to source data |
| Manager approval | The approver and the change-request process must be defined |
| Bedrock | Verify Claude availability in the chosen region (default ap-southeast-7, fallback ap-southeast-1) |

## 10. Acceptance Criteria

1. Teams and SharePoint data are synced hourly, only within the defined scope, without duplicates.
2. The system correctly identifies engineers who have not submitted data and sends reminders until complete or the deadline.
3. An engineer's reply resumes the same cycle, and unanswered items are flagged.
4. A PPTX of about 50 slides uses the existing template and shows photos, charts, and Excel data correctly.
5. Every slide can cite its data sources.
6. The draft file is uploaded as a version in SharePoint and is not released until a manager approves.

## 11. Assumptions

- About 3 engineers; monthly data volume is small.
- Slide and reminder language (Thai/English/Japanese) is not specified.
- The monthly deadline date, reminder frequency, and timeout are not specified.
- The primary reminder channel (Teams bot or email) and the escalation order still need confirmation.
- The AWS cost estimate will be prepared separately under the pricing-rules (not assessed in this document).
