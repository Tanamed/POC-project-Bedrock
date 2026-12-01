# Requirements: Project 01
## AI-Powered Machine Breakdown Investigation

> Status: Draft for technical discussion (Proposed Design). Not yet validated against customer tenant policies.

---

## 1. Overview and Business Objective

Collect machine breakdown reports from approximately 20 technicians via LINE (text, photos, error codes) and email. Use machine manuals and maintenance history to speed up root-cause investigation, and generate routine reports automatically. The goal is near-real-time troubleshooting.

## 2. Scope

### In scope
- Receive machine breakdown information from the technicians' LINE group.
- Analyze reports with AI, comparing them against manuals, technical documentation, and maintenance history.
- Detect missing information and ask the technician via LINE, continuing in the same case.
- Recommend potential root causes and corrective actions with supporting evidence.
- Generate daily/weekly reports and deliver them by Microsoft 365 email.

### Out of scope
- Autonomous control of machinery (the system must never command equipment).
- Final root-cause conclusions without human confirmation.

## 3. Stakeholders

| Role | Responsibility |
|---|---|
| Technicians (~20) | Report issues via LINE and answer follow-up questions |
| Head Technical / Manager | Review and approve reports and cases |
| Customer IT team | Grant LINE OA, Microsoft Graph, and SharePoint permissions |

## 4. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The system shall receive text, photos, and error codes from the LINE group of approximately 20 technicians. |
| FR-02 | The system shall support email as a supplementary intake channel. |
| FR-03 | The system shall verify the webhook signature against the raw body before processing, and acknowledge quickly (HTTP 200). |
| FR-04 | The system shall deduplicate messages and correlate each message to the correct case. |
| FR-05 | The system shall download and store photos as case evidence. |
| FR-06 | The system shall analyze text and photos with multimodal AI. |
| FR-07 | The system shall search and compare against machine manuals, SOPs, error codes, and maintenance history (RAG). |
| FR-08 | The system shall assess whether the available information is sufficient. |
| FR-09 | If information is insufficient, the system shall message the responsible technician via LINE, including the Case ID. |
| FR-10 | The system shall wait for the reply without holding compute resources, and continue the investigation in the same case when the technician responds. |
| FR-11 | The system shall define a timeout and escalation for when a technician does not respond in time. |
| FR-12 | The system shall recommend potential root causes and corrective actions with supporting evidence (manuals, history, photos). |
| FR-13 | The system shall store provisional findings together with an approval status. |
| FR-14 | The system shall generate daily and weekly maintenance reports on a schedule, including photos and findings. |
| FR-15 | The system shall deliver reports by Microsoft 365 email (Microsoft Graph API) to technical management. |
| FR-16 | The system shall include a review/approval step by the Head Technical or a Manager. |
| FR-17 | The system shall sync manual documents from SharePoint to S3 and index them for the Knowledge Base. |

## 5. Incident State Machine

`NEW` → `ANALYZING` → `WAITING_FOR_TECHNICIAN` (returns to `ANALYZING` on a new LINE reply) → `FINDINGS_READY` → `MANAGER_REVIEW`

| State | Meaning |
|---|---|
| NEW | A message has been correlated to a case |
| ANALYZING | AgentCore + Claude + RAG are analyzing |
| WAITING_FOR_TECHNICIAN | LINE Push sent; waiting for the callback token |
| FINDINGS_READY | Evidence and proposed root cause are available |
| MANAGER_REVIEW | Waiting for the manager to approve the report/case |

## 6. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Safety | All root causes are "provisional" until a technician or manager validates them, and the system must not control equipment autonomously. |
| NFR-02 | Reliability | Use SQS + DLQ for at-least-once delivery, retry, and recovery of failed events. |
| NFR-03 | Performance | A response-latency target must exist (the value must be agreed with the customer). |
| NFR-04 | Data security | Encrypt data in S3/DynamoDB, apply least privilege, and keep secrets in Secrets Manager. |
| NFR-05 | Auditability | Keep case history, photos, and evidence references for audit. |
| NFR-06 | Scalability | Use an event-driven, serverless design that can absorb growing volume. |
| NFR-07 | Monitoring | Provide logging, metrics, alarms, and an alert when messages accumulate in the DLQ. |
| NFR-08 | AI accuracy | Answers must cite sources, limit guessing (hallucination), and state a confidence level. |

## 7. Proposed Architecture (AWS Architecture V3)

| Layer | AWS service / integration | Responsibility |
|---|---|---|
| 01 Intake | LINE · API Gateway · Lambda | Verify signature, enqueue fast, acknowledge webhook |
| 02 Reliability | SQS + DLQ · Lambda | At-least-once delivery, dedup, retry, recovery |
| 03 Case Store | DynamoDB · Amazon S3 | Incident ID, history, photos, documents, state |
| 04 Orchestration | Step Functions Standard | Branch, wait, callback, timeout, escalation, finalization |
| 05 Agent / Model | Bedrock AgentCore · Claude on Bedrock | Controlled tool use, image/text reasoning, structured output |
| 06 Knowledge | Bedrock Knowledge Bases · S3 | Search manuals, SOPs, error codes, historical references |
| 07 Reporting | EventBridge Scheduler · Graph API | Generate scheduled reports and deliver through O365 |

**Main flow**
1. A technician sends a message/photo in LINE → API Gateway + Lambda verify the signature → SQS.
2. The Message Processor deduplicates, downloads photos, and correlates the case → starts or resumes Step Functions.
3. AgentCore + Claude + Knowledge Base analyze → decide whether the information is sufficient.
4. Insufficient: send LINE Push to the technician → wait for callback → technician replies → continue.
5. Sufficient: save provisional findings (DynamoDB + S3) → await review.
6. EventBridge Scheduler triggers the Report Workflow (Step Functions + Lambda + Bedrock) → store in S3 → send email via Graph → Manager approves.

## 8. Deliverables

- Maintenance Investigation Reports
- Potential Root Causes
- Recommended Actions
- Supporting Evidence

## 9. Dependencies and Risks (Integration Gates)

| Item | Detail |
|---|---|
| LINE OA | Access to the LINE group and use of the Messaging API |
| Microsoft Graph | Permission to send email from the customer tenant |
| SharePoint | Syncing manual documents to S3 |
| Manual quality | Manuals must be of sufficient quality (scan/OCR/language) for RAG |
| Latency | A response-time target must be agreed |
| Tenant policy | Must be validated against customer tenant policies and security requirements |
| Bedrock | Verify availability of Claude, AgentCore, and Knowledge Bases in the chosen region (default ap-southeast-7, fallback ap-southeast-1) |

## 10. Acceptance Criteria

1. LINE messages from technicians are received and correlated to a case, with no duplicates even if the webhook is redelivered.
2. When information is insufficient, the system sends a follow-up question with the Case ID and continues the same case after the technician replies.
3. Every analysis result cites evidence (manual/history/photo) and is marked "provisional".
4. Daily/weekly reports are generated on schedule, include photos and findings, and are delivered to Microsoft 365 email successfully.
5. Messages that fail processing land in the DLQ and trigger an alert.
6. The system has no function that can command or control machinery.

## 11. Assumptions and Items to Confirm

- About 20 users; daily message/photo volume is not specified (must be confirmed to estimate cost).
- The email channel (FR-02) appears in the business objective but not in the architecture diagram; confirm whether it is required.
- Report frequency and recipients (daily/weekly) must be confirmed.
- Report and conversation language (Thai/English/Japanese) is not specified.
- Format and location of maintenance history must be identified (data source).
- Data retention period and PDPA requirements.
- Latency target and SLA.
- The AWS cost estimate will be prepared separately under the pricing-rules (not assessed in this document).
