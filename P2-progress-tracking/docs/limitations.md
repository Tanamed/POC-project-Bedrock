# P2 Limitations and Open Issues: Project Progress Tracking

## By design

- The model never produces a progress percentage. Progress is the sum of approved completed milestone weights. If rules or weights are missing, the report says "Not Quantified".
- Unmapped, conflicting, or incomplete updates go to Exceptions for human review. They are shown in the report, not dropped.
- A report that fails validation is not sent. After a limited number of regenerations an operator is alerted.
- Analysis runs once per day, so the report reflects data up to the cutoff, not real time. LINE intake is event-driven but email syncs hourly.

## Open issues

| Issue | Impact | Next step |
|---|---|---|
| Data cutoff and report time undefined | Cannot set schedules | Agree with customer (0.1) |
| Milestone weights and stage definitions not approved | Progress cannot be quantified | Obtain approval (0.3, 0.4) |
| User count and volume unknown | Cannot size or cost | Collect real data in the PoC (0.9) |
| Exception owner not named | Exceptions pile up | Name a person and SLA (0.5) |
| Project master format unknown | Parsing risk | Agree schema (0.2) |
| Code formats and mapping thresholds undefined | Mapping accuracy unknown | Agree (0.6) |
| Graph mailbox permission | Cannot read or send mail | Admin consent with mailbox scoping (0.7) |
| Unrelated email in the mailbox | Noise and privacy | Filter by folder, sender, subject (0.8) |
| Message language (Thai, English, Japanese) | Extraction accuracy may differ | Test each language used (3.7) |
| Batch design (Map state vs single Lambda) | Lambda has a 15-minute limit and model context is finite | Decide after volume is known (3.1) |
| Retention and PDPA | Messages and attachments may hold personal data | Agree policy |
| Region availability | `ap-southeast-7` may lack services | Verify, fall back to `ap-southeast-1` |
| Cost | Not estimated | See `cost-estimation.md` |
