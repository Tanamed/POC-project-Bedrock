# P1 Limitations and Open Issues: Machine Breakdown Investigation

## By design

- Root causes are provisional. A technician or manager must confirm them.
- The system does not control equipment and has no tool that could.
- Follow-up is limited to a fixed number of rounds (3 proposed) and a timeout, after which the case escalates to a manager.
- Ambiguous messages are not guessed. The system asks the technician for the Case ID.

## Open issues

| Issue | Impact | Next step |
|---|---|---|
| LINE OA must be able to read the group | No intake without it | Confirm in task 0.1 |
| Email channel (FR-02) is in the objective but not in the customer's architecture diagram | Scope unclear | Customer decision (0.6). Proposal: Graph delta sync as in P2 |
| Manual quality (scan, OCR, language) | Retrieval may be inaccurate | Retrieval test (3.4, 3.5) |
| Latency target undefined | Cannot choose model or size | Agree an SLA, measure in a PoC |
| Maintenance history format and location unknown | Cannot ingest it | Identify source (0.4) |
| Customer tenant policy | May block Graph or SharePoint | Check with customer IT |
| Retention and PDPA | Photos and messages may hold personal data | Agree policy (0.7) |
| Report and conversation language | Prompts and tests depend on it | Confirm (0.7) |
| AgentCore, Knowledge Bases, Claude availability in `ap-southeast-7` | May need `ap-southeast-1` | Verify (0.8) |
| Cost | Not estimated | See `cost-estimation.md` |

## Technical limits to watch

- LINE webhook delivery is at-least-once, so idempotency is required.
- LINE Push messages may be subject to plan quotas. Check the account's quota before relying on follow-ups.
- Model output can be wrong. Citations, schema validation and human confirmation are the controls.
