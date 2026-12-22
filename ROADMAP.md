# Roadmap: {{PROJECT_NAME}}

<!-- TEMPLATE: The single source of truth for WHEN things are built and what
     state each milestone is in. A milestone is a coherent, testable increment
     that delivers something meaningful. Each completed milestone gets one
     educational chapter (see docs/standards/LEARNING.md).
     Keep milestones small enough to finish and explain in one chapter. -->

**Last updated:** {{YYYY-MM-DD}}

## Current handoff

<!-- TEMPLATE: Where the project stands now, for the next session or reviewer.
     Replace the contents when each meaningful checkpoint closes; don't append
     (git history keeps earlier handoffs). Keep it concise and link to details.
     See "Checkpoint handoff and context management" in
     docs/standards/WORKFLOW.md section 9. -->

| Item | Current state |
| --- | --- |
| Checkpoint and date | {{M#, phase P#, checkpoint; YYYY-MM-DD}} |
| Verified commit | {{branch, commit, pushed or not}} |
| Approval status | {{built / independently reviewed / owner approved / merged}} |
| Test results | {{results, or "no tests exist yet"}} |
| Outstanding issues | {{issues, or "none known"}} |
| Deferred checks | {{check, reason and when due, or "none"}} |
| Approved decisions | {{links to decisions since the last handoff}} |
| Next authorized action | {{action, and what is not authorized}} |

## Status legend

| Status | Meaning |
| --- | --- |
| Planned | Agreed but not started. Nothing exists yet. |
| In progress | Work has started. Only completed parts may be documented as existing. |
| Done | Meets the definition of done in [docs/standards/WORKFLOW.md](docs/standards/WORKFLOW.md), including documentation. |
| Deferred | Postponed. Record the reason in the milestone notes. |

## Milestone summary

| ID | Milestone | Status | Requirements | Chapter |
| --- | --- | --- | --- | --- |
| M0 | Project foundation | {{In progress}} | n/a | See [learning README](docs/learning/README.md) |
| M1 | {{name}} | Planned | {{FR-001, FR-002}} | Not written yet |

<!-- TEMPLATE: Link the Chapter column only once the chapter file exists.
     Unwritten chapters are listed in docs/learning/README.md as "Planned". -->

## Milestones

### M0: Project foundation

**Goal:** Establish requirements, roadmap and the documentation structure
before any application code is written.

**Deliverables:**

- [ ] [REQUIREMENTS.md](REQUIREMENTS.md) drafted and approved by the owner
- [ ] This roadmap drafted with initial milestones
- [ ] Documentation structure in place and linked from [README.md](README.md)
- [ ] Textbook introduction and chapter roadmap in [docs/learning/README.md](docs/learning/README.md)
- [ ] Initial technology decisions recorded in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

**Done when:** The owner approves the requirements and roadmap and explicitly
authorizes application development to begin.

### M1: {{name}}

<!-- TEMPLATE: Copy this block for each milestone. -->

**Goal:** {{what the user can do once this milestone is done}}

**Requirements covered:** {{FR-001, NFR-001}}

**Deliverables:**

- [ ] {{deliverable}}

**Phases:** <!-- TEMPLATE: Each phase ends at a testable stopping point and is
authorized separately (see docs/standards/WORKFLOW.md section 2). A small
milestone may have a single phase. Status: Planned / Authorized / Done. -->

- {{P1: name, main checkpoints}} ({{Planned}})

**Learning focus:** {{the main concepts the chapter for this milestone will teach}}

**Acceptance criteria (agreed before implementation):** {{milestone-specific, checkable criteria}}, plus the standard definition of done. Refinement stops once they are met.

**Notes:** {{risks, dependencies, reasons for deferral}}

## Deferred improvements

<!-- TEMPLATE: The project's single backlog of improvements the owner has
     agreed to defer: review and audit findings, moderate refactoring and
     nonessential cosmetic changes (see docs/standards/WORKFLOW.md sections
     3, 11 and 12). Defects are corrected, not listed here. Record
     actionable items with a practical benefit, and group related findings
     into one row. Trivial observations are fixed or dropped, not recorded.
     Add a row as soon as a deferral is agreed, and no later than the close
     of the milestone it came up in. When an item is done or rejected,
     remove its row and note it in the development log.
     Assessment: Severity (Low/Moderate/High), Benefit and Regression risk
     (Low/Medium/High), Effort (S/M/L). -->

**Codebase audits:** considered by default every third milestone. Last
audit: {{YYYY-MM-DD and scope, or "none yet"}}.

| ID | Improvement and reason | Source | Assessment | Target |
| --- | --- | --- | --- | --- |
| DI-001 | {{what, and why it was deferred}} | {{M# review, or audit YYYY-MM-DD}} | {{Severity Low · Benefit Medium · Risk Low · Effort S}} | {{M#, end-of-milestone polish or post-MVP}} |

## Future ideas

<!-- TEMPLATE: Ideas not yet committed to a milestone. Nothing here is
     promised or implemented. -->

- {{idea}}
