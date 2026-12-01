# Product

Customer: (name withheld). Delivery: Xtremax. Three AI use cases on Amazon Bedrock, currently at the requirements and design stage (proof of concept). No code exists yet.

## Use cases

| ID | Name | Users | Output |
|---|---|---|---|
| P1 | AI-Powered Machine Breakdown Investigation | ~20 technicians in a LINE group | Provisional root causes with evidence, daily/weekly reports by email |
| P2 | AI-Powered Project Progress Tracking | Technicians (count TBD) via LINE and email | Daily project progress report by email |
| P3 | AI-Powered Monthly Action Plan Presentation | ~3 engineers via Teams and SharePoint | Draft PPTX (~50 slides) in SharePoint for manager approval |

## Product rules

- AI results are provisional until a technician or manager confirms them.
- The system never controls equipment and never publishes a deck without manager approval.
- Progress percentages come from approved milestone weights, never from the model. Without rules, report "Not Quantified".
- Every claim in a report or slide must trace to a source (manual, history, photo, message, Excel row).
- Missing or ambiguous data is flagged as an exception and shown, not hidden or guessed.

## Language

Documents are kept in Thai (`*.md`) and English (`*ENG.md`). Report and conversation language for end users is not yet decided.

## Source documents

Program-level overview: `.kiro/specs/bedrock-ai-solution/`. Per project, inside `P1-machine-breakdown/`, `P2-progress-tracking/`, `P3-monthly-action-plan/`: `requirementPn(ENG).md`, `designPn(ENG).md`, `taskPn(ENG).md`, plus `.kiro/specs/` and `docs/`.
