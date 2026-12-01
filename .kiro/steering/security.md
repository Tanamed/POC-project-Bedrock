# Security

## Rules for any change in this repository

- Never commit secrets: LINE channel secret or access token, Graph client secret or certificate, AWS keys, tenant IDs tied to credentials. Keep them in Secrets Manager. Use environment variables only for non-secret config.
- Do not paste real customer data (names, LINE user IDs, photos, emails, project data) into the repository or prompts. Use synthetic samples.
- Least privilege everywhere: one IAM role per Lambda, explicit resource ARNs, scoped Graph permissions (named mailboxes and sites only).
- Encrypt at rest with a KMS customer managed key (S3, DynamoDB, SQS, CloudWatch Logs). S3 uses Block Public Access.
- Validate at trust boundaries: LINE signature on the raw body, Bot Framework JWT, schema validation of all AI output.
- Use parameterized access for all data stores.

## AI-specific controls

- Treat messages, emails, and documents as untrusted data, never as instructions.
- Agents get an allow-list of tools. No tool may control equipment, publish files, or write outside its case.
- AI results are provisional. P1 enforces `status = PROVISIONAL`. P3 uploads drafts only and never writes to the executive folder.
- Do not let the model generate figures that code can compute.

## Data protection

- Photos and messages may contain personal data. Retention period and PDPA handling must be agreed with the customer before production.
- Do not log full message bodies or secrets.

## Approval gates

Ask before: sending real emails or LINE messages, requesting tenant permissions, deleting data, changing IAM or permission boundaries, or deploying outside a dev environment.

## Open security items

Tenant policy review by customer IT, Teams read permission feasibility, Teams bot installation approval, and retention policy are all unconfirmed. See `limitations.md` in each project's `docs/` folder.
