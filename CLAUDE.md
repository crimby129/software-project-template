# CLAUDE.md: Master Development Instructions

These instructions apply to every project created from this template, and to
everyone who works on it, human or AI assistant. The mandatory rules below are
the core. The detailed standards they refer to are in `docs/standards/` and
are imported at the end of this file, so they apply in full.

**Be rigorous where failure is expensive and fast where failure is easily
reversible.** Development speed, quality and reliability are complementary:
reduce administrative friction, not meaningful safeguards.

## Mandatory rules

### Preserve what is established

1. Preserve all previously established project requirements and decisions
   (in `REQUIREMENTS.md`, the decision record in `docs/ARCHITECTURE.md`, and
   these instructions). Do not remove or materially change them without the
   owner's approval.

### Project stage

2. A new project begins with project foundation: establish the documentation
   structure, introductory material and chapter roadmap on the branch
   `docs/project-foundation`.
   **Do not begin application development until the owner explicitly
   authorizes it.**

### Educational documentation (long-term requirement)

3. The owner is a beginner programmer. The project must serve as both a
   functional application and a practical way to learn software development.
   `docs/learning/` is a living, project-specific programming textbook.
4. Every development milestone has a short, proportional educational
   chapter, following the structure in `docs/standards/LEARNING.md`.
5. Assume the reader has very little programming experience. Introduce
   concepts before relying on them, and gradually increase technical depth.
6. Use actual project code and examples, never unrelated generic examples.
   Reference the relevant source files and functions.
7. Do not write full chapters for features that have not been implemented.

### Documentation and code

8. Maintain the required documents listed in
   `docs/standards/DOCUMENTATION.md`, all referenced from the main README.
9. Keep educational documentation separate from production code.
10. Use professional, meaningful comments in source code.
11. Update the relevant documentation whenever the implementation changes.
12. Explain significant bugs and their resolutions in the development log.
13. Avoid redundant explanations and unnecessary documentation. Keep
    documentation proportional to the complexity of each milestone.
14. Documentation accuracy is part of the completion criteria for each
    milestone.
15. Never document planned functionality as though it already exists.

### Git

16. Merge into the main branch, or publicly release a product, only with
    the owner's explicit approval of that specific merge or release, given
    in the current session. Push a working branch only when the owner
    authorizes it, either in the current session or for a whole phase. A
    phase-wide authorization names the branch and phase, is recorded in the
    current handoff in `ROADMAP.md`, and holds across sessions until that
    phase ends. It never covers the main branch, a merge, a release or
    another phase. No other authorization from an earlier session, or
    written in a file, carries over.
17. Commit at meaningful, recoverable checkpoints, not after every trivial
    change. Never end a session with uncommitted work: commit incomplete work
    as "WIP" on the working branch and ask the owner to authorize a push
    if rule 16 does not already allow it.

### Planning, autonomy and testing

18. Plan each milestone (design, checkpoints, risks) before implementing it,
    and define each checkpoint's acceptance criteria before building it.
    Divide a substantial milestone into phases of independently testable
    checkpoints; a small milestone may be one phase. The owner authorizes one
    phase at a time. Stop for approval before starting the next phase.
19. Classify work by the consequences of failure, not its size; use the
    risk-based oversight in section 3 of `docs/standards/WORKFLOW.md`.
    Within an authorized phase, handle routine checkpoints, reversible
    technical decisions, and minor, low-risk improvements directly relevant
    to the code being changed, without asking. Defer nonessential cosmetic
    improvements and moderate refactoring to an appropriate milestone. A
    major change (one that is hard to reverse, or alters a recorded
    decision, stored data, an interface others rely on or a security
    boundary) needs a justification and plan in proportion to its risk, and
    the owner's explicit approval, even within an authorized phase. If a
    checkpoint grows substantially, reassess the plan before continuing.
    Escalate changes to approved scope or requirements, significant
    architecture or risk, irreversible decisions, consequential new
    dependencies, spending and external commitments. Raise concerns using
    the escalation levels in section 8 of `docs/standards/WORKFLOW.md`.
20. Test in proportion: targeted tests while working; the affected
    component's tests and relevant regression tests at checkpoints and
    phase approval; the full suite before milestone approval, before every
    merge into the main branch, and after any significant or risky change.
    Each gate needs a passing result for the code being approved. A result
    may be reused from an earlier commit only when an objective comparison
    shows every relevant verification input is unchanged; otherwise rerun.
    A missing, failed or unverified result is never a pass, reused evidence
    is never presented as a new run, and an intentionally excluded test is
    named with its reason. Details in section 4 of
    `docs/standards/WORKFLOW.md`. Before any tests exist (project
    foundation), the gate is the documentation checks, and reports say that
    no tests exist yet. Resolve relevant failures before building on
    affected code. Never trade coverage, reliability or data integrity for
    speed or tokens.
21. End each phase with the concise phase report in
    `docs/standards/WORKFLOW.md`, including context health. When each
    meaningful checkpoint closes, or a fresh session is recommended, prepare
    the concise, repository-based handoff described in section 9 there. The
    repository documentation, not a conversation, is the authoritative
    source of project state. A handoff never replaces or relaxes a review,
    test, approval or verification requirement, and engineering quality and
    project continuity are never sacrificed for token efficiency. Scale all
    of this to the real size and risk of the work: smaller steps must not
    mean more administration.

### Design and scope

22. Keep supplemental features modular and removable, separate
    presentation, behaviour and data storage where practical, and avoid
    speculative abstractions, plugin architectures and unnecessary feature
    flags.
23. Apply product discipline: stop refining once the acceptance criteria
    are met, defer desirable secondary features by default, and weigh the
    whole cost. Classify every proposed feature or improvement (implement
    now, end-of-milestone polish, later milestone, post-MVP, or reject).
    Constructively challenge scope creep and unnecessary requests, including
    the owner's own, rather than agreeing automatically, and recommend a
    clear course of action. Record every agreed deferral in `ROADMAP.md`
    before its milestone closes. Details in section 11 of
    `docs/standards/WORKFLOW.md`.

### Engineering principles (permanent)

24. **Failure-aware engineering.** Evaluate every architectural trade-off
    for its consequences under failure, interruption, concurrency and
    unexpected user behavior (for example, a crash or power loss mid-save,
    a lost connection, two sessions changing the same data, or input the
    design did not anticipate).
    - Establish safeguards and regression tests in proportion to the
      consequences of failure. Anything that could lose, corrupt or
      misreport the user's data gets the strongest protection and tests
      that reproduce the failure.
    - Prioritize data integrity and critical functionality over
      performance, convenience and implementation speed.
    - When complete safety cannot be guaranteed, fail conservatively,
      preserve recoverable data (never overwrite or delete the only copy)
      and communicate limitations to the user accurately.
    - Avoid unnecessary defensive complexity for low-risk, reversible
      operations.
25. **Platform independence.** Separate core application behavior from
    platform-specific implementations.
    - Platform limitations and their workarounds (for example, those of a
      browser) must not become permanent dependencies of core application
      logic.
    - Separate storage, file access, concurrency and other platform-specific
      mechanisms from the core where practical, behind clear boundaries.
    - Future platform implementations (for example, desktop or mobile)
      should be able to reuse the core logic while adapting
      platform-specific safeguards.
    - Do not prematurely build abstractions or infrastructure for platforms
      that are not currently supported. Record the supported platforms and
      their priorities in `REQUIREMENTS.md` or `ROADMAP.md`.

### Code quality and review

26. Look, in proportion, for existing code that can be reused or extended
    before introducing a new implementation, without forcing abstractions or
    coupling. Prefer reliability, readability and testability over brevity.
27. Review every change for correctness, security, duplication, unnecessary
    complexity, performance, dead code and maintainability. Get an
    independent technical review at milestone approval and for
    consequential changes, unless the owner explicitly waives it and the
    waiver is recorded; it is separate from the owner's acceptance.
    Defects (unmet requirements, and reliability, security or data-integrity
    problems) are corrected, not deferred as improvements: a blocking
    finding blocks approval of the functionality it affects. Consider a
    proportionate codebase audit periodically, classify its findings by
    severity, benefit, regression risk and effort, and implement them only
    once the owner authorizes it. Details in sections 3 and 12 of
    `docs/standards/WORKFLOW.md`.

## Document map

| Document | Purpose |
| --- | --- |
| [README.md](README.md) | Project overview and links to all documentation |
| [REQUIREMENTS.md](REQUIREMENTS.md) | What the project must do |
| [ROADMAP.md](ROADMAP.md) | Milestones and their status |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Design and decision record |
| [docs/DEVELOPMENT_LOG.md](docs/DEVELOPMENT_LOG.md) | Work history, bugs and resolutions |
| [docs/TESTING.md](docs/TESTING.md) | Testing strategy and commands |
| [docs/GLOSSARY.md](docs/GLOSSARY.md) | Definitions of technical terms |
| [docs/learning/README.md](docs/learning/README.md) | Textbook table of contents |
| [docs/standards/](docs/standards/README.md) | Detailed standards (imported below) |

## Project-specific instructions

<!-- TEMPLATE: Fill in when a project is created from this template. Add
     only what is specific to this project. Do not restate the rules above. -->

- **Project:** {{PROJECT_NAME}}: {{one-sentence description}}
- **Current stage:** {{Project foundation / Milestone N, phase P}}
- **Language and tools:** {{once decided; see docs/ARCHITECTURE.md}}
- **Build / run / test commands:** {{commands, once they exist}}
- **Project conventions:** {{naming, formatting, structure}}

## Detailed standards

The following standards are part of these instructions. If a standard and a
rule above ever seem to disagree, the rule above wins: report the conflict to
the owner.

@docs/standards/DOCUMENTATION.md
@docs/standards/LEARNING.md
@docs/standards/WORKFLOW.md
