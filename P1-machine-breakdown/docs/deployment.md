# P1 Deployment: Machine Breakdown Investigation

Status: planning only. No code or infrastructure exists. Shared rules are in `../../docs/deployment.md`.

## Prerequisites (gates)

| # | Prerequisite | Task ref |
|---|---|---|
| 1 | LINE OA with Messaging API, webhook enabled, "allow bot in group chats" on, bot invited to the technician group | 0.1 |
| 2 | Graph app registration with admin consent: `sendMail` from one named mailbox, read-only SharePoint site for manuals | 0.2 |
| 3 | Sample manuals, SOPs, error codes, maintenance history, with machine model and language noted | 0.3, 0.4 |
| 4 | Agreed latency target, technician-wait timeout, max follow-up rounds | 0.5 |
| 5 | Decision on the optional email channel (FR-02) | 0.6 |
| 6 | Bedrock access: Claude, AgentCore, Knowledge Bases in `ap-southeast-7` (else `ap-southeast-1`) | 0.8 |
| 7 | IaC tool chosen, KMS key and Secrets Manager entries created | 0.9, 0.10 |

## Components to deploy

SQS + DLQ, API Gateway `POST /line/webhook`, Webhook Receiver Lambda, Message Processor Lambda, DynamoDB (`Cases`, `CaseEvents`, `Findings`, `ProcessedEvents`, `Technicians`), S3 (`evidence/`, `manuals/`, `reports/`), SharePoint-to-S3 manual sync Lambda, Bedrock Knowledge Base, AgentCore agent and Agent Invoker Lambda, Step Functions case workflow, LINE Push Lambda, EventBridge Scheduler (daily and weekly), report workflow, Graph `sendMail` Lambda, CloudWatch alarms.

## Order

1. Foundation: KMS, Secrets Manager, SQS + DLQ, DynamoDB, S3, IAM, alarms.
2. Intake: webhook and signature check, Message Processor, case correlation.
3. Knowledge Base: manual sync, ingestion, retrieval test.
4. Agent and workflow: tools, schema validator, follow-up loop with `waitForTaskToken`.
5. Reporting: schedules, report workflow, email, approval.
6. Hardening and UAT.

## Configuration to set

`maxReceiveCount` (default proposal 5), follow-up round limit (proposal 3), technician-wait timeout, daily and weekly report times and recipients, retention periods.

## Secrets

LINE channel secret and access token, Graph client secret or certificate. Secrets Manager only.

## Rollback

Not yet defined. Include how to disable the LINE webhook and the report schedules quickly.
