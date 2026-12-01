# Deployment

Status: planning only. No infrastructure or application code exists yet, so nothing has been deployed. This document records the intended approach and the gates to clear first. Update it when the IaC tool is chosen and code exists.

## Environments

| Environment | Purpose |
|---|---|
| dev | Build and test with synthetic data and test LINE group / test Teams chat |
| prod | Customer use, only after UAT sign-off and approval |

Do not deploy outside dev without explicit approval.

## Region

Default `ap-southeast-7`. Verify that Bedrock (Claude), AgentCore, Knowledge Bases, Step Functions, and the other services are available there. Fall back to `ap-southeast-1` and record the reason.

## Prerequisites (gates)

| # | Prerequisite | Needed by |
|---|---|---|
| 1 | LINE Official Account with Messaging API, webhook enabled, bot allowed in group chats, bot invited to the group | P1, P2 |
| 2 | Microsoft Entra ID app registration with admin consent, scoped to named mailboxes and SharePoint sites | P1, P2, P3 |
| 3 | Proof that Teams messages can be read through Graph in the customer tenant, or an agreed fallback | P3 |
| 4 | Teams bot installation approved and a proactive message tested | P3 |
| 5 | Sample manuals, SOPs, maintenance history | P1 |
| 6 | Project master, stage definitions, approved milestone weights | P2 |
| 7 | Real PowerPoint template | P3 |
| 8 | Bedrock model access enabled in the chosen region | All |
| 9 | IaC tool chosen (CDK or Terraform) | All |

## Planned order

1. Foundation: KMS key, Secrets Manager entries, SQS + DLQ, DynamoDB tables, S3 buckets, IAM roles, CloudWatch alarms.
2. Ingestion: API Gateway + signature-verifying Lambda, Graph sync Lambdas, Message Processor.
3. Per project, in this order of risk: P3 feasibility checks first (they can block the design), then P1, then P2.
4. Reporting and delivery: EventBridge schedules, report workflows, Graph `sendMail`, SharePoint upload.
5. Hardening: IAM review, secret rotation, WAF, load test, runbooks.

## Secrets

Store in Secrets Manager: LINE channel secret and access token, Graph client secret or certificate, Bot Framework credentials. Never place them in the repository, environment files that are committed, or logs.

## Configuration to agree before go-live

Daily cutoff and report times (P2), weekly report day (P1), reminder schedule and monthly deadline (P3), follow-up round limit and technician-wait timeout (P1), data retention periods, report language.

## Rollback

Not yet defined. Define it with the IaC tool, including how to disable the LINE webhook and EventBridge schedules quickly.

## Runbooks to write

DLQ inspection and replay, delta token reset, re-running a daily report or monthly cycle, secret rotation, bot outage.
