# P3 Test Results: Monthly Action Plan Presentation

Status: no tests have been run. No code exists. Every row below is `Not run`. Record real results here, with date, environment, and evidence, only after the test is executed.

## Feasibility checks

| Check | Task ref | Result | Evidence |
|---|---|---|---|
| Teams messages can be read through Graph in the customer tenant | 0.2 | Not run | - |
| Teams bot can send a proactive message to an engineer | 0.5 | Not run | - |

## Acceptance tests

| # | Acceptance criterion | Task ref | Result | Evidence |
|---|---|---|---|---|
| 1 | Teams and SharePoint data sync hourly, in scope only, without duplicates | 8.2 | Not run | - |
| 2 | Engineers who have not submitted are identified and reminded until complete or deadline | 8.3 | Not run | - |
| 3 | A reply resumes the same cycle and unanswered items are flagged | 8.4 | Not run | - |
| 4 | A ~50 slide PPTX uses the existing template and shows photos, charts and Excel data correctly | 8.5 | Not run | - |
| 5 | Every slide cites its sources | 8.6 | Not run | - |
| 6 | The draft is versioned in SharePoint and not released until a manager approves | 8.7 | Not run | - |

## Other planned tests

| Test | Task ref | Result |
|---|---|---|
| Reads outside the designated chats, files and month are impossible | 1.6 | Not run |
| Data Quality Gate creates an exception for every defined case | 2.5 | Not run |
| Bot requests with a bad JWT are rejected | 3.4 | Not run |
| Duplicate reply and reply after timeout | 3.8 | Not run |
| Slide validator rejects invalid samples | 4.4 | Not run |
| Slide numbers match Excel exactly | 4.5 | Not run |
| Prompt injection through chat and file content | 4.7 | Not run |
| ~50 slide generation: time, memory, file size, Lambda vs Fargate decision | 5.6 | Not run |
| Automated layout overflow check on the real template | 5.8 | Not run |
| Slide language and fonts | 5.9 | Not run |
| Writes to the executive folder are denied | 6.2 | Not run |
| Abnormal cases: no reply, malformed Excel, bot failure, Graph outage | 8.8 | Not run |
| Full-month UAT | 8.9 | Not run |

## Test data

Use synthetic chats, Excel files and photos. Do not commit real customer data.
