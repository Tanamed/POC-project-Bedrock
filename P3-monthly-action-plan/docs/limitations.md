# P3 Limitations and Open Issues: Monthly Action Plan Presentation

## By design

- Output is a draft. A manager approves before release. The system never writes to the executive folder.
- Numbers and tables come from Excel through code. The model does not type figures.
- Items still missing at the deadline appear in the slides as incomplete. They are not hidden.
- Mapping is not guessed. Unmapped items become exceptions.

## Open issues

| Issue | Impact | Next step |
|---|---|---|
| Reading Teams messages through Graph needs high-privilege access, and some APIs carry Microsoft protected-data requirements. Not yet confirmed for the customer tenant. | Intake may not be possible as designed | PoC (0.2). Fallbacks: dedicated channel, delegated permission, or engineers upload files (0.3) |
| Teams chat vs channel undecided | Permissions and read method depend on it | Agree scope (0.1) |
| Teams bot installation not approved | No proactive reminders | Approval and email fallback (0.5, 3.6) |
| Real template not yet seen | Layouts may not map cleanly | Obtain it and build the mapping (0.6, 5.2) |
| ~50 slide file with photos may exceed Lambda limits | Timeout or memory failure | Test (5.6), move to Fargate if needed |
| Layout overflow, fonts, line breaking | Distorted slides, more so with Thai or Japanese text | Automated layout check, confirm language and fonts (5.8, 0.11) |
| Excel format unknown | Parsing errors | Agree schema (0.7) |
| Reminder frequency, deadline, escalation undefined | Cannot configure the cycle | Agree (0.9) |
| Engineers who do not reply | Incomplete deck | Flag in slides and notify the manager at the deadline |
| Approval process and number of revision rounds undefined | Review loop unclear | Agree (0.10) |
| Retention and PDPA | Chats may hold personal data | Agree policy; read only the designated scope |
| Region availability | `ap-southeast-7` may lack services | Verify, fall back to `ap-southeast-1` |
| Cost | Not estimated | See `cost-estimation.md` |
