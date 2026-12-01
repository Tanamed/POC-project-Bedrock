# P3 Cost Estimation: Monthly Action Plan Presentation

Status: not done. This file contains no prices. Follow the pricing rules in `../../docs/cost-estimation.md`: use the Pricing Calculator MCP, validate with the AWS Pricing API, compare On-Demand, 1-year and 3-year, include storage, backup, monitoring, networking and data transfer, and produce a shareable Calculator URL.

## Services to price

Bedrock Claude (monthly consolidation per project, slide data), Lambda (the PPTX generator needs the most memory and time), ECS Fargate (only if Lambda limits are exceeded), API Gateway (bot endpoint), SQS, Step Functions Standard, DynamoDB (on-demand, PITR), S3 (versioned PPTX, photos, Excel), EventBridge (hourly sync, monthly schedules), Secrets Manager, KMS, CloudWatch. Data transfer for Graph traffic (Teams, SharePoint) and file uploads.

## Inputs needed

| Input | Source |
|---|---|
| Teams messages per month for about 3 engineers | Customer |
| Excel file sizes and photo count and size per month | Customer |
| Slides per deck (about 50) and images per deck | Customer |
| Reminders sent per month | Schedule decision |
| Revision rounds per deck | Customer |
| Chosen Claude model | Decision |
| Whether Fargate is needed | Result of task 5.6 |
| Retention periods and SharePoint versions kept | Customer |

## Estimate

| Scenario | Monthly USD | Annual USD | Calculator URL |
|---|---|---|---|
| On-Demand (Lambda generator) | pending | pending | pending |
| On-Demand (Fargate generator) | pending | pending | pending |
| 1-year | pending | pending | pending |
| 3-year | pending | pending | pending |

Where a service has no commitment option, say so in the table. No assumptions are recorded yet. Volume is expected to be small (about 3 engineers, one deck per month), but that is not yet confirmed.
