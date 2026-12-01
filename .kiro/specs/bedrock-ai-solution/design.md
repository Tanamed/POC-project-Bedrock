# Design: Bedrock AI Solution

Consolidated design. Per-project detail: `designP1ENG.md`, `designP2ENG.md`, `designP3ENG.md` inside each project folder (Thai originals: `designPn.md`). Diagrams: `docs/architecture.png` (overview) and `<project folder>/diagrams/designPn.png` (per project).

## Shared architecture

All three projects reuse one pattern: event or schedule in, queue, normalize, store, AI step, human review, deliver.

| Layer | Services | Responsibility |
|---|---|---|
| Intake | API Gateway, Lambda, EventBridge, Microsoft Graph | Verify LINE signature and enqueue fast; hourly delta sync for email, Teams, SharePoint |
| Reliability | SQS + DLQ | At-least-once delivery, retry, dead-letter recovery |
| Normalize | Lambda | Dedup (conditional writes), download media, map to case/project/owner |
| State | DynamoDB (on-demand, PITR), S3 (SSE-KMS, versioning) | Case/project state, evidence, reports |
| Orchestration | Step Functions Standard | Branching, `waitForTaskToken`, timeout, escalation |
| AI | Bedrock (Claude, AgentCore for P1, Knowledge Bases for P1) | Analysis and structured output only |
| Delivery | Graph `sendMail`, SharePoint upload, LINE Push, Teams bot | Reports, drafts, follow-ups |

## Design principles

1. AI extracts and summarizes. Deterministic code calculates numbers, validates IDs, and builds files.
2. Every AI output follows a JSON schema and is validated before use. Output with unexpected fields is rejected.
3. Content from users and documents is data, not instructions. Agents get an allow-list of tools and none can control equipment or publish.
4. When mapping is uncertain the system records an exception instead of guessing.
5. Waiting for a person uses a Step Functions task token. No Lambda stays running.

## P1 design summary

- Flow: LINE webhook, SQS, Message Processor, Step Functions case workflow, AgentCore agent (Claude + Knowledge Base), then either a LINE Push question or saved provisional findings.
- States: `NEW`, `ANALYZING`, `WAITING_FOR_TECHNICIAN`, `FINDINGS_READY`, `MANAGER_REVIEW`.
- Case correlation order: explicit Case ID or reply, then the technician's case awaiting a reply, then a new case. Ambiguity triggers a question to the technician.
- Agent tools (allow-list): `search_knowledge`, `search_case_history`, `get_case_context`, `submit_assessment`.
- Results are forced to `status = PROVISIONAL`.
- Reporting: EventBridge Scheduler, report workflow, S3, Graph `sendMail`, Head Technical approval.

## P2 design summary

- Flow: LINE webhook and hourly Graph delta email sync into one queue, Message Processor, daily batch, business rules, snapshot, report, email.
- Bedrock returns task changes, blockers, and risks as JSON with no percentage field.
- Progress % = sum of weights of completed and approved milestones. Otherwise `Not Quantified`.
- The daily batch is proposed as a Step Functions Map state per project (final choice depends on data volume).
- Report validation compares numbers with the snapshot and checks evidence links before sending. After a limited number of regenerations it alerts an operator instead of sending.

## P3 design summary

- Flow: hourly Graph sync of Teams and SharePoint, Data Quality Gate, monthly Step Functions cycle with Teams bot or email reminders, Bedrock structured slide data, python-pptx generator, versioned draft in SharePoint, manager review.
- States: `COLLECTING`, `FOLLOW_UP_PENDING`, `WAITING_FOR_REPLY`, `CONTENT_READY`, `PPTX_DRAFT`, `MANAGER_REVIEW`.
- Numbers and tables come from Excel through code. The model never types them.
- Fargate is the fallback if Lambda limits are exceeded for a ~50 slide deck.
- Feasibility gates: reading Teams messages through Graph and installing the Teams bot must be confirmed in the customer tenant.

## Security

| Topic | Approach |
|---|---|
| Secrets | Secrets Manager, rotated per policy |
| Identity | Microsoft Entra ID app registrations with minimum permissions, scoped to named mailboxes/sites |
| Encryption | KMS customer managed key for S3, DynamoDB, SQS, CloudWatch Logs |
| IAM | One role per Lambda, explicit resource ARNs |
| Network | WAF and throttling on API Gateway |
| Prompt injection | Allow-listed tools, schema validation, no autonomous actions |

## Monitoring

Metrics: queue depth, DLQ count, exception count, execution failures, report duration, Bedrock token usage. Alarms: DLQ > 0, failed executions, Graph or LINE auth failures, report not delivered. Logs: structured JSON with a correlation ID.

## Open design decisions

See `docs/limitations.md` in each project folder. IaC tool (CDK or Terraform) is not yet chosen.
