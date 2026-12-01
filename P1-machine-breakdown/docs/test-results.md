# P1 Test Results: Machine Breakdown Investigation

Status: no tests have been run. No code exists. Every row below is `Not run`. Record real results here, with date, environment, and evidence, only after the test is executed.

## Acceptance tests

| # | Acceptance criterion | Task ref | Result | Evidence |
|---|---|---|---|---|
| 1 | LINE messages are received, correlated to a case, and not duplicated on webhook redelivery | 8.2, 1.5 | Not run | - |
| 2 | Insufficient information triggers a follow-up with the Case ID, and the reply continues the same case | 8.2, 5.2, 5.3 | Not run | - |
| 3 | Every result cites evidence and is marked provisional | 4.5, 8.2 | Not run | - |
| 4 | Daily and weekly reports are generated on schedule with photos and reach Microsoft 365 email | 8.4 | Not run | - |
| 5 | Failed messages land in the DLQ and raise an alert | 8.3 | Not run | - |
| 6 | No function can command or control machinery | 8.5 | Not run | - |

## Other planned tests

| Test | Task ref | Result |
|---|---|---|
| Invalid LINE signature returns 401 and is not enqueued | 1.3 | Not run |
| Ambiguous message prompts a Case ID question | 2.4 | Not run |
| Retrieval accuracy on a real question set | 3.4 | Not run |
| Prompt injection through messages and manual content | 4.7 | Not run |
| Timeout, one reminder, escalation | 5.4 | Not run |
| Duplicate or late reply after timeout | 5.7 | Not run |
| Latency against the agreed target | 8.6 | Not run |
| UAT with technicians | 8.7 | Not run |

## Test data

Use synthetic messages and photos. Do not commit real customer data.
