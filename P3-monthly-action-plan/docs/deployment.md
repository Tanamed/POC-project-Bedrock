# P3 Deployment: Monthly Action Plan Presentation

Status: planning only. No code or infrastructure exists. Shared rules are in `../../docs/deployment.md`.

## Feasibility gates (must clear before building)

| # | Gate | Task ref |
|---|---|---|
| 1 | Teams scope agreed: chat or channel, and the list of IDs | 0.1 |
| 2 | Proof that Teams messages can be read through Graph in the customer tenant (application or delegated, and Microsoft protected-API requirements), or an agreed fallback | 0.2, 0.3 |
| 3 | Entra ID admin consent at minimum scope (SharePoint read, mail send, bot) | 0.4 |
| 4 | Teams bot installation approved, and a proactive message received by an engineer | 0.5 |
| 5 | Real PowerPoint template and a sample deck | 0.6 |

## Other prerequisites

Excel schema and SharePoint folder layout (0.7), per-engineer submission requirements (0.8), deadline and reminder schedule with channel and escalation order (0.9), approval process (0.10), slide language and fonts (0.11), Bedrock Claude in `ap-southeast-7` or `ap-southeast-1` (0.12), IaC tool and KMS/Secrets Manager (0.13).

## Components to deploy

EventBridge hourly sync and monthly scheduler, Graph sync Lambda, SQS + DLQ, Normalize Lambda, Data Quality Gate, DynamoDB (`Engineers`, `Projects`, `Items`, `SubmissionStatus`, `Reminders`, `Exceptions`, `Reports`, `SyncState`, `Processed`), S3 (`source/`, `media/`, `templates/`, `output/`), Step Functions monthly workflow, Teams bot endpoint (API Gateway + Lambda with Bot Framework JWT validation), email fallback, Bedrock slide-data step and validator, PPTX generator (Lambda, Fargate only if limits are exceeded), SharePoint upload Lambda, manager notification, CloudWatch alarms.

## Order

1. Run feasibility gates 1 to 5. Stop and reassess if gate 2 or 4 fails.
2. Foundation: KMS, Secrets Manager, SQS + DLQ, DynamoDB, S3, IAM, alarms.
3. Ingestion and Data Quality Gate.
4. Monthly workflow and reminders.
5. Slide data, validator, PPTX generator, layout checks against the real template.
6. Publish drafts and manager review.
7. Hardening and a full-month UAT (or simulated past month).

## Publishing safety

The system uploads only to the `Drafts` folder as `ActionPlan_{reportMonth}_v{n}.pptx`. Deny writes to the executive folder. A manager approves before release.

## Secrets

Entra app credential (certificate preferred), Bot Framework credentials. Secrets Manager only.

## Rollback

Not yet defined. Include how to stop the monthly schedule and reminders, and how to withdraw a draft.
