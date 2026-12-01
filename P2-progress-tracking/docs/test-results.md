# P2 Test Results: Project Progress Tracking

Status: no tests have been run. No code exists. Every row below is `Not run`. Record real results here, with date, environment, and evidence, only after the test is executed.

## Acceptance tests

| # | Acceptance criterion | Task ref | Result | Evidence |
|---|---|---|---|---|
| 1 | LINE and email updates enter the same queue, without duplicates, and trace to source | 7.2 | Not run | - |
| 2 | Each update maps to a project/task or is flagged as an exception | 7.3 | Not run | - |
| 3 | Progress uses approved milestone weights only, and shows "Not Quantified" when no rules exist | 7.4 | Not run | - |
| 4 | A daily snapshot exists and compares with the previous day | 7.5 | Not run | - |
| 5 | Reports pass number and link validation and reach Microsoft 365 email on time | 7.6 | Not run | - |
| 6 | Failed messages land in the DLQ and raise an alert | 7.7 | Not run | - |

## Other planned tests

| Test | Task ref | Result |
|---|---|---|
| Invalid LINE signature is rejected | 1.2 | Not run |
| Delta token is not advanced when enqueueing fails | 1.5 | Not run |
| Graph access to other mailboxes is denied | 1.7 | Not run |
| Mapping accuracy on real data against the agreed threshold | 2.5 | Not run |
| Malformed project master does not overwrite good data | 2.7 | Not run |
| Extraction accuracy per language against expert-labelled data | 3.7 | Not run |
| Model output with a percentage field is rejected | 3.5 | Not run |
| Prompt injection through email and LINE content | 3.8 | Not run |
| Conflicting evidence creates a `CONFLICT` exception | 4.2 | Not run |
| Progress formula matches customer-confirmed examples | 4.4 | Not run |
| Re-running a day does not duplicate snapshots or resend the email | 4.6, 5.7 | Not run |
| Load test at expected volume | 7.8 | Not run |
| UAT with real users | 7.9 | Not run |

## Test data

Use synthetic messages, emails and project data. Do not commit real customer data.
