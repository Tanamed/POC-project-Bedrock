# Tasks: Bedrock AI Solution

Consolidated plan. The full task lists with references and "done when" criteria are in `taskP1ENG.md`, `taskP2ENG.md`, and `taskP3ENG.md` inside each project folder (Thai originals: `taskPn.md`). Legend: `[ ]` not started, `[~]` in progress, `[x]` done.

Nothing has been implemented yet. All tasks below are `[ ]`.

## Phase 0: Gates and setup (do first)

- [ ] 0.1 Confirm LINE OA access to the technician group and read messages and photos (P1, P2)
- [ ] 0.2 Obtain Microsoft Graph and Entra ID permissions with scoped mailbox and site access (P1, P2, P3)
- [ ] 0.3 Prove that Teams messages can be read through Graph in the customer tenant, or agree a fallback (P3)
- [ ] 0.4 Confirm the Teams bot can be installed and can send a proactive message (P3)
- [ ] 0.5 Obtain manuals, SOPs, and maintenance history samples (P1)
- [ ] 0.6 Obtain project master, stage definitions, and approved milestone weights (P2)
- [ ] 0.7 Obtain the real PowerPoint template and a sample deck (P3)
- [ ] 0.8 Agree languages, data retention (PDPA), latency targets, schedules and deadlines
- [ ] 0.9 Verify Bedrock model, AgentCore, and Knowledge Bases availability in ap-southeast-7, else ap-southeast-1
- [ ] 0.10 Choose IaC (CDK or Terraform), create the repo pipeline, KMS key, and Secrets Manager entries

## Phase 1: Shared platform

- [ ] 1.1 SQS + DLQ with KMS encryption and alarms
- [ ] 1.2 API Gateway + Lambda that verifies `X-Line-Signature` and enqueues
- [ ] 1.3 Graph sync Lambdas with stored delta tokens (email, Teams, SharePoint)
- [ ] 1.4 Message Processor with idempotent writes and partial batch response
- [ ] 1.5 DynamoDB tables and S3 buckets per project design
- [ ] 1.6 Structured logging, X-Ray, dashboards

## Phase 2: Project implementations

- [ ] 2.1 P1 knowledge base, agent, tools, case workflow, follow-up loop, reporting (taskP1ENG.md phases 2 to 6)
- [ ] 2.2 P2 mapping, daily batch, business rules, snapshots, report validation and delivery (taskP2ENG.md phases 2 to 5)
- [ ] 2.3 P3 data quality gate, monthly workflow, reminders, slide data, PPTX generator, publishing (taskP3ENG.md phases 2 to 6)

## Phase 3: Hardening and acceptance

- [ ] 3.1 IAM review, secret rotation, WAF, prompt injection tests
- [ ] 3.2 Unit, integration, and end-to-end tests per project acceptance criteria
- [ ] 3.3 Load and latency measurement; record in each project's `docs/test-results.md`
- [ ] 3.4 Cost estimate with the AWS Pricing Calculator; record in each project's `docs/cost-estimation.md` and in the shared `docs/cost-estimation.md`
- [ ] 3.5 UAT and customer sign-off

## Dependencies

- Phase 0 items 0.1 to 0.4 and 0.9 gate everything else. P3 must not proceed past Phase 0 until 0.3 and 0.4 are resolved.
- P2 business rules need 0.6 before they can report real percentages.
- P3 PPTX work needs 0.7.
