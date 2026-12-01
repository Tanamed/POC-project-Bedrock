# Structure

## Current repository layout

```
.kiro/
  specs/bedrock-ai-solution/        program-level overview: requirements.md, design.md, tasks.md
  steering/                         shared: product.md, tech.md, structure.md, security.md
docs/                               program-level: architecture.png (+ .mmd source),
                                    deployment.md, cost-estimation.md (shared rules)
P1-machine-breakdown/
P2-progress-tracking/
P3-monthly-action-plan/
  .kiro/specs/<project-name>/       requirements.md, design.md, tasks.md
  docs/                             architecture.png, deployment.md, cost-estimation.md,
                                    test-results.md, limitations.md
  diagrams/                         designPn.mmd (source) and designPn.png (rendered)
  requirementPn.md / ...ENG.md      requirements (Thai / English)
  designPn.md / ...ENG.md           design (Thai / English)
  taskPn.md / ...ENG.md             task plan (Thai / English)
```

`n` is the project number (1, 2, or 3). Spec names: `machine-breakdown`, `progress-tracking`, `monthly-action-plan`.

## Conventions

- Each project folder is self-contained. Steering stays at the repository root and applies to all projects.
- Files without a suffix are Thai. Files ending `ENG.md` are the English translation. Keep the two in sync when either changes.
- In each project, `.kiro/specs/<name>/requirements.md`, `design.md`, and `tasks.md` are copies of the `...ENG.md` files so Kiro can run the spec. The `...ENG.md` files are the source. After editing one, update its copy.
- Requirement IDs are `FR-nn` and `NFR-nn`, scoped per project. In program-level files they are written `P1-FR-01`.
- Task IDs are `phase.number` (for example `0.3`) and reference requirement IDs and design sections.
- Diagrams: edit the `.mmd` source, then re-render the `.png`. Do not edit PNGs by hand. Each project's `docs/architecture.png` is a copy of its `diagrams/designPn.png`.
- `test-results.md` records only tests that were actually run. Cost files hold no prices until the Pricing Calculator has produced them.

## When code is added

No application code exists yet. When it is added, propose the layout (for example `src/` inside each project plus a shared platform folder) and record it here before creating many files.
