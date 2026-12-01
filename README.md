# Bedrock AI Solution (Proof of Concept)

Requirements, design, and task plans for three AI use cases built on Amazon Bedrock and AWS serverless services.

**Status:** design stage. This repository contains documents and diagrams only. No application code has been written, nothing is deployed, no tests have been run, and no cost estimate has been produced yet.

![Overview architecture](docs/architecture.png)

## Use cases

| Folder | Use case | Intake | Output |
|---|---|---|---|
| [`P1-machine-breakdown`](P1-machine-breakdown) | AI-powered machine breakdown investigation | LINE group (~20 technicians), optional email | Provisional root causes with evidence, daily and weekly reports by email |
| [`P2-progress-tracking`](P2-progress-tracking) | AI-powered project progress tracking | LINE webhook and hourly Microsoft 365 email sync | Daily project progress report by email |
| [`P3-monthly-action-plan`](P3-monthly-action-plan) | AI-powered monthly Action Plan presentation | Microsoft Teams chat and SharePoint files (~3 engineers) | Draft PowerPoint (~50 slides) in SharePoint for manager approval |

## Design principles

- AI extracts and summarizes. Deterministic code calculates numbers, validates IDs, and builds files.
- All AI output follows a JSON schema and is validated before use.
- Results are provisional until a person confirms them. Nothing controls equipment, and no deck is released without manager approval.
- Progress percentages come from approved milestone weights, never from the model. Without rules the report shows "Not Quantified".
- Uncertain mapping becomes an exception for review. It is never guessed.
- Waiting for a person uses a Step Functions task token, so no compute stays running while waiting.

## Technology

AWS (default region `ap-southeast-7`, fallback `ap-southeast-1`): API Gateway, Lambda, SQS with DLQ, Step Functions Standard, Amazon Bedrock (Claude, AgentCore, Knowledge Bases), DynamoDB, S3, EventBridge Scheduler, Secrets Manager, KMS, CloudWatch. Integrations: LINE Messaging API, Microsoft Graph, Teams bot, SharePoint. The infrastructure-as-code tool (CDK or Terraform) has not been chosen.

## Repository layout

```
.kiro/
  specs/bedrock-ai-solution/   overview of all three projects
  steering/                    shared guidance: product, tech, structure, security
docs/                          overview diagram, shared deployment and cost-estimation notes
P1-machine-breakdown/
P2-progress-tracking/
P3-monthly-action-plan/
  .kiro/specs/<name>/          requirements.md, design.md, tasks.md
  docs/                        architecture.png, deployment.md, cost-estimation.md, limitations.md
  diagrams/                    Mermaid source (.mmd) and rendered .png
  requirementPn.md             requirements (Thai)         requirementPnENG.md  (English)
  designPn.md                  design (Thai)               designPnENG.md       (English)
  taskPn.md                    task plan (Thai)            taskPnENG.md         (English)
```

`n` is the project number. Files without a suffix are Thai, and files ending `ENG.md` are the English translation. In each project, the files under `.kiro/specs/` mirror the `ENG.md` files so Kiro can run the spec. Update both when one changes.

## Where to start

1. Read the overview in `.kiro/specs/bedrock-ai-solution/`.
2. Open a project folder and read `requirementPnENG.md`, then `designPnENG.md`, then `taskPnENG.md`.
3. Check the project's `docs/limitations.md` for open issues, and `docs/deployment.md` for prerequisites.

## Open items before any build

Each task plan starts with Phase 0, which lists the gates to clear first. The main ones:

- P1: LINE Official Account access to the technician group, manual and maintenance-history samples, latency target.
- P2: stage definitions and approved milestone weights, daily cutoff time, exception owner, user count.
- P3: proof that Teams messages can be read through Microsoft Graph in the customer tenant, Teams bot installation approval, the real PowerPoint template.
- All: report language, data retention and PDPA, service availability in the chosen AWS region.

## Cost

No prices are recorded. Estimates must come from the AWS Pricing Calculator and be validated against the AWS Pricing API. See `docs/cost-estimation.md` and each project's `docs/cost-estimation.md` for the services to price and the inputs still needed.

## Security

Do not commit secrets, keys, tenant credentials, or real customer data. Use synthetic samples. See `.kiro/steering/security.md`.

## Diagrams

Edit the `.mmd` source, then re-render the PNG (for example with `@mermaid-js/mermaid-cli`). Do not edit PNGs by hand.
