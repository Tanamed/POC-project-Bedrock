# P2 Deployment: Project Progress Tracking

Status: planning only. No code or infrastructure exists. Shared rules are in `../../docs/deployment.md`.

## Prerequisites (gates)

| # | Prerequisite | Task ref |
|---|---|---|
| 1 | Daily data cutoff and report delivery time | 0.1 |
| 2 | Sample project master (Excel/SharePoint) and agreed schema | 0.2 |
| 3 | Approved stage definitions, transition table, and milestone weights | 0.3 |
| 4 | Criteria that make a milestone `COMPLETED` | 0.4 |
| 5 | Named exception owner and review SLA | 0.5 |
| 6 | Project and task code formats and mapping confidence thresholds | 0.6 |
| 7 | LINE OA access and Graph permissions scoped to named mailbox(es) and site | 0.7, 0.8 |
| 8 | User count and daily volume (assumptions endorsed by the customer) | 0.9 |
| 9 | Bedrock Claude in `ap-southeast-7` (else `ap-southeast-1`) | 0.11 |
| 10 | IaC tool chosen, KMS and Secrets Manager created | 0.12 |

## Components to deploy

Shared SQS + DLQ, API Gateway and LINE Receiver Lambda, hourly email delta-sync Lambda (EventBridge), Message Processor Lambda, Project Master Sync Lambda, DynamoDB (`Projects`, `Tasks`, `Milestones`, `Updates`, `Snapshots`, `Exceptions`, `SyncState`), S3 (`updates/`, `reports/`), daily EventBridge Scheduler, orchestrator (Step Functions Map per project proposed), Bedrock extraction step, business rules Lambda, report generation and validation, Graph `sendMail` Lambda, CloudWatch alarms.

## Order

1. Foundation: KMS, Secrets Manager, SQS + DLQ, DynamoDB, S3, IAM, alarms.
2. Ingestion: LINE receiver, email delta sync, Message Processor, mapping.
3. Project Master Sync and exception handling.
4. Daily batch: extraction, schema validation, business rules, snapshots.
5. Report: generation, validation, email.
6. Hardening and UAT.

## Configuration to set

Cutoff and report times, mapping thresholds, expected weight total per project, regeneration attempt limit, email filter rules, retention periods.

## Secrets

LINE channel secret and token, Graph client secret or certificate. Secrets Manager only. Scope Graph access to the named mailbox(es).

## Rollback

Not yet defined. Include how to pause the hourly sync and the daily schedule, and how to reset a delta token safely.
