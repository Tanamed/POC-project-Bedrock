# Tech

## Platform

- Cloud: AWS. Default region `ap-southeast-7`; fallback `ap-southeast-1` if a needed service is unavailable. Verify service availability before choosing.
- Currency USD, 730 hours per month, per the workspace pricing rules.
- Serverless and event-driven.

## Services

| Concern | Service |
|---|---|
| Ingress | API Gateway (HTTP API), Lambda |
| Queueing | SQS + DLQ |
| Orchestration | Step Functions Standard (`waitForTaskToken` for human waits) |
| AI | Amazon Bedrock: Claude (multimodal), AgentCore (P1), Knowledge Bases (P1) |
| State | DynamoDB (on-demand, PITR), S3 (SSE-KMS, versioning) |
| Scheduling | EventBridge Scheduler |
| Microsoft integration | Microsoft Graph (mail, SharePoint, Teams), Entra ID, Teams bot (P3) |
| LINE integration | Messaging API: webhook, Push API, Content API |
| PPTX (P3) | python-pptx in Lambda; ECS Fargate if limits are exceeded |
| Secrets and keys | Secrets Manager, KMS |
| Observability | CloudWatch, X-Ray |

## Conventions

- IaC tool is not decided (CDK or Terraform). Do not add one without confirming.
- Idempotency: DynamoDB conditional writes keyed on the source message id.
- AI output: JSON schema validated in code. Reject unexpected fields. Do not let the model produce numbers that code can compute.
- Logging: structured JSON with a correlation id (`caseId`, `projectId`, or `reportMonth`). Never log secrets or full message bodies unless required.
- Verify LINE signatures against the raw body before parsing JSON.
- Advance delta tokens only after items are safely enqueued.

## Pricing

Never invent AWS prices. Use the Pricing Calculator MCP and validate against the AWS Pricing API. Compare On-Demand, 1-year, and 3-year. Include storage, backup, monitoring, networking, and data transfer. State all assumptions.
