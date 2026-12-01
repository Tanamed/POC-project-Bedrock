# P2 Cost Estimation: Project Progress Tracking

Status: not done. This file contains no prices. Follow the pricing rules in `../../docs/cost-estimation.md`: use the Pricing Calculator MCP, validate with the AWS Pricing API, compare On-Demand, 1-year and 3-year, include storage, backup, monitoring, networking and data transfer, and produce a shareable Calculator URL.

## Services to price

Bedrock Claude (daily extraction per project, daily report text), Lambda, API Gateway, SQS, Step Functions Standard (Map state per project if adopted), DynamoDB (on-demand, PITR), S3, EventBridge (hourly sync and daily scheduler), Secrets Manager, KMS, CloudWatch. Data transfer for LINE and Graph traffic (email and attachments).

## Inputs needed

| Input | Source |
|---|---|
| Number of users | Customer (currently TBD) |
| Daily LINE messages and photos | Customer |
| Daily emails and average attachment size | Customer |
| Number of active projects and tasks | Customer |
| Updates per project per day (drives Bedrock tokens) | Customer |
| Report size and recipients | Customer |
| Chosen Claude model | Decision |
| Retention periods | Customer |

## Estimate

| Scenario | Monthly USD | Annual USD | Calculator URL |
|---|---|---|---|
| On-Demand | pending | pending | pending |
| 1-year | pending | pending | pending |
| 3-year | pending | pending | pending |

Where a service has no commitment option, say so in the table. No assumptions are recorded yet, because user count and volume are not known.
