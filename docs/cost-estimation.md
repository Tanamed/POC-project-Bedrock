# Cost Estimation

Status: not done. This file contains no prices. Per the workspace pricing rules, AWS prices must come from the Pricing Calculator MCP and be validated against the AWS Pricing API. Prices are never invented or recalled from memory.

## Rules to follow

- Region: `ap-southeast-7` by default; `ap-southeast-1` if a service is unavailable there. Verify availability first.
- Currency USD, 730 hours per month.
- Compare On-Demand, 1-year, and 3-year pricing where the service supports commitments.
- Include storage, backup, monitoring, networking, and data transfer.
- Report every assumption.
- Produce an AWS Pricing Calculator shareable URL, retrieve the calculated costs, and reconcile any Excel totals against them.

## Services to price

| Service | Used by | Main usage drivers |
|---|---|---|
| Amazon Bedrock (Claude) | P1, P2, P3 | Input/output tokens per case, per daily batch, per monthly deck; images in P1 |
| Bedrock AgentCore | P1 | Agent invocations and runtime |
| Bedrock Knowledge Bases | P1 | Storage, ingestion, retrieval queries, vector store |
| Lambda | All | Invocations, duration, memory (PPTX generator is the largest) |
| API Gateway | P1, P2, P3 (bot) | Requests |
| SQS | All | Requests |
| Step Functions Standard | All | State transitions |
| DynamoDB | All | On-demand reads/writes, storage, PITR backup |
| S3 | All | Storage, requests, versioning, lifecycle |
| EventBridge | All | Scheduler invocations |
| Secrets Manager, KMS | All | Secrets, key, API calls |
| CloudWatch, X-Ray | All | Logs ingestion and storage, metrics, alarms, traces |
| ECS Fargate | P3 (optional) | vCPU and memory hours, only if Lambda limits are exceeded |
| Data transfer | All | Internet egress (LINE, Graph), cross-AZ |

## Inputs still needed from the customer

| Input | Project |
|---|---|
| Messages and photos per day, average photo size | P1 |
| Cases per month, average follow-up rounds per case | P1 |
| Manual corpus size (pages / GB) and update frequency | P1 |
| Daily LINE messages and emails, attachment sizes, number of projects | P2 |
| Number of users | P2 |
| Teams messages per month, Excel and photo volume, slides per deck (about 50) | P3 |
| Report frequency and recipients | P1, P2 |
| Data retention periods | All |
| Chosen Claude model and any provisioned throughput | All |

## Estimate table (to fill from the Calculator)

| Project | Scenario | Monthly USD | Annual USD | Calculator URL |
|---|---|---|---|---|
| P1 | On-Demand | pending | pending | pending |
| P1 | 1-year | pending | pending | pending |
| P1 | 3-year | pending | pending | pending |
| P2 | On-Demand | pending | pending | pending |
| P2 | 1-year | pending | pending | pending |
| P2 | 3-year | pending | pending | pending |
| P3 | On-Demand | pending | pending | pending |
| P3 | 1-year | pending | pending | pending |
| P3 | 3-year | pending | pending | pending |
| Combined | On-Demand | pending | pending | pending |

## Assumptions

None recorded yet. Add each assumption with its source (customer-provided or agreed estimate) when the inputs above are available.

## Note on commitments

Many of these services are pay-per-use and have no 1-year or 3-year option. Where a service has none, state that in the table instead of leaving it blank.
