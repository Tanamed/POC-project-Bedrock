# P1 Cost Estimation: Machine Breakdown Investigation

Status: not done. This file contains no prices. Follow the pricing rules in `../../docs/cost-estimation.md`: use the Pricing Calculator MCP, validate with the AWS Pricing API, compare On-Demand, 1-year and 3-year, include storage, backup, monitoring, networking and data transfer, and produce a shareable Calculator URL.

## Services to price

Bedrock Claude (text and image input, structured output), Bedrock AgentCore, Bedrock Knowledge Bases (storage, ingestion, retrieval, vector store), Lambda, API Gateway, SQS, Step Functions Standard, DynamoDB (on-demand, PITR), S3, EventBridge Scheduler, Secrets Manager, KMS, CloudWatch and X-Ray. Data transfer for LINE and Graph traffic.

## Inputs needed

| Input | Source |
|---|---|
| Messages and photos per day, average photo size | Customer |
| Cases per month, average follow-up rounds per case | Customer |
| Manual corpus size and update frequency | Customer |
| Daily and weekly report count, report size with photos | Customer |
| Chosen Claude model | Decision |
| Retention periods | Customer |
| Whether the email channel is built | Customer |

## Estimate

| Scenario | Monthly USD | Annual USD | Calculator URL |
|---|---|---|---|
| On-Demand | pending | pending | pending |
| 1-year | pending | pending | pending |
| 3-year | pending | pending | pending |

Where a service has no commitment option, say so in the table. No assumptions are recorded yet.
