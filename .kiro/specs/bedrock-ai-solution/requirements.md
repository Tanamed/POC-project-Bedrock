# Requirements: Bedrock AI Solution

Consolidated spec for three AI use cases built on Amazon Bedrock. Full per-project detail lives in `P1-machine-breakdown/requirementP1ENG.md`, `P2-progress-tracking/requirementP2ENG.md`, and `P3-monthly-action-plan/requirementP3ENG.md` (Thai originals: `requirementPn.md` in the same folders). Requirement IDs below are prefixed with the project (P1-FR-01 = FR-01 in project 1).

Status: draft for technical discussion. Not yet validated against customer tenant policies.

## Projects

| ID | Name | Trigger | Output |
|---|---|---|---|
| P1 | AI-Powered Machine Breakdown Investigation | LINE messages (event-driven) | Provisional root causes, recommended actions, daily/weekly reports |
| P2 | AI-Powered Project Progress Tracking | LINE events + hourly email sync, daily batch | Daily project progress report |
| P3 | AI-Powered Monthly Action Plan Presentation | Hourly Teams/SharePoint sync, monthly cycle | Draft PPTX (~50 slides) for manager approval |

## Shared requirements

1. Ingest from LINE, Microsoft 365 email, Teams, and SharePoint, then deduplicate and map each item to the right case, project, or owner.
2. Every channel passes through SQS with a DLQ. No message is lost, and none is processed twice.
3. AI output must cite evidence and never invent numbers.
4. A human reviews before anything is treated as final or released.
5. Reports and drafts are delivered through Microsoft Graph (email) or SharePoint.
6. Secrets in Secrets Manager, data encrypted with KMS, least-privilege IAM.

## P1: Machine breakdown investigation

User story: As a technician, I report a breakdown in LINE and the system analyzes it against manuals and history, asks me for missing details, and returns provisional causes with evidence.

Acceptance criteria:
1. LINE messages are received, correlated to a case, and not duplicated when the webhook is redelivered.
2. If information is insufficient, the system sends a follow-up question containing the Case ID and continues the same case after the reply.
3. Every result cites evidence (manual, history, photo) and is marked provisional.
4. Daily and weekly reports are generated on schedule with photos and findings, and reach Microsoft 365 email.
5. Messages that fail processing land in the DLQ and raise an alert.
6. No function can command or control machinery.

Key requirements: P1-FR-01 to FR-17, P1-NFR-01 to NFR-08.

## P2: Project progress tracking

User story: As a manager, I receive a daily report that consolidates LINE and email updates into project status, blockers, and risks.

Acceptance criteria:
1. LINE and email updates enter the same queue, without duplicates, and trace back to their source.
2. Each update maps to a project/task or is flagged as an exception.
3. Progress equals the sum of approved completed milestone weights. With no approved rules, the report shows "Not Quantified".
4. A daily snapshot is stored and compared with the previous day.
5. Reports pass number and link validation before sending and reach Microsoft 365 email on time.
6. Failed messages land in the DLQ and raise an alert.

Key requirements: P2-FR-01 to FR-17, P2-NFR-01 to NFR-07.

## P3: Monthly Action Plan presentation

User story: As a manager, I receive a draft Action Plan deck built from the engineers' monthly updates, with missing updates chased automatically.

Acceptance criteria:
1. Teams and SharePoint data sync hourly, only within the defined scope, without duplicates.
2. The system identifies engineers who have not submitted and sends reminders until the data is complete or the deadline passes.
3. A reply resumes the same cycle, and unanswered items are flagged.
4. A PPTX of about 50 slides uses the existing template and shows photos, charts, and Excel data correctly.
5. Every slide cites its data sources.
6. The draft is uploaded as a version in SharePoint and is not released until a manager approves.

Key requirements: P3-FR-01 to FR-18, P3-NFR-01 to NFR-07.

## Open items (must be confirmed with the customer)

- P1: email channel required or not; latency target; format and location of maintenance history; manual quality.
- P2: daily cutoff time; stage definitions and milestone weights; exception owner; user count and volume.
- P3: Teams chat vs channel; permission to read Teams messages; Teams bot installation; real PPT template; reminder schedule and deadline.
- All: report and message language (Thai/English/Japanese), data retention and PDPA, AWS region availability (ap-southeast-7 default, ap-southeast-1 fallback).
