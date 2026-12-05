# Workflow Standards

Mandatory. Referenced by [CLAUDE.md](../../CLAUDE.md).

Scale every part of this process to the real size and risk of the work.
Smaller implementation steps must not mean more administrative steps.

## 1. Project stages

### Stage 1: Project foundation (milestone M0)

Every project starts here. The goal is to agree on what will be built and to
establish the documentation before any application code exists.

- Work on the branch `docs/project-foundation`.
- Draft `REQUIREMENTS.md` and `ROADMAP.md`.
- Establish the documentation structure, the introductory material and the
  chapter roadmap (see [LEARNING.md](LEARNING.md)). Do not write full chapters
  for features that have not been implemented.
- Record any technology decisions already made in `docs/ARCHITECTURE.md`.
- Commit the documentation changes, and push the `docs/project-foundation`
  branch to the remote repository once the owner authorizes it (see
  [section 7](#7-branches-commits-and-pushes)).
- **Do not begin application development** until the owner explicitly
  authorizes it.

### Stage 2: Milestone development

Work proceeds one milestone at a time, in the order set in `ROADMAP.md`:
plan it ([section 2](#2-milestone-planning-and-phases)) and mark it **In
progress**; build it one authorized phase at a time (sections
[3](#3-working-within-a-phase) and [4](#4-testing-during-development)),
keeping documentation current; write its chapter (per milestone, not per
phase); check the [definition of done](#10-definition-of-done), then mark it
**Done**.

## 2. Milestone planning and phases

- **Plan before implementing.** Before writing code for a milestone, plan its
  design and identify its checkpoints, their size and complexity,
  dependencies, technical risks and **acceptance criteria** (how the owner
  and the tests will know each one is finished). Record the design in
  `docs/ARCHITECTURE.md` and the phases in the milestone's entry in
  `ROADMAP.md`. Do not create separate plan files.
- **Phases.** Divide a substantial milestone into phases. A phase is a group
  of checkpoints that ends at a meaningful, testable stopping point. A
  checkpoint is a piece of work that can be tested on its own.
- **Small milestones** may be a single phase when dividing them adds nothing.
  Say so in the plan.
- **Authorization.** Present the plan to the owner in plain language, so a
  beginner can judge it. The owner authorizes **one phase at a time**. Stop
  at the end of each phase and wait for authorization before starting the
  next one.
- Authorizing a phase does not authorize changes to established requirements
  or decisions ([section 5](#5-preserving-established-decisions)), a major
  architectural change ([section 3](#3-working-within-a-phase)) or a push
  ([section 7](#7-branches-commits-and-pushes)), unless the owner says so.

## 3. Working within a phase

Rule 19 in CLAUDE.md applies. In addition:

- Split a complex checkpoint into smaller, independently testable steps when
  that helps find faults. Do not split straightforward work.
- Significant decisions are still recorded in the `docs/ARCHITECTURE.md`
  decision record. Recording is not the same as asking for approval.
- If the phase can no longer be finished as authorized, escalate
  ([section 8](#8-escalation)).
- Prefer meaningful stopping points over time limits. Keep autonomous periods
  reasonably short by keeping phases small.
- **Reuse first.** Before writing a new function, module or dependency, look
  for existing project code, or a library the project already uses, that
  does the job, and reuse or extend it. Introduce a new implementation only
  when reuse would be wrong or more complicated, and say why.

### Improvements found while working

Work often reveals code that could be better. Handle it by size:

| Size | What it looks like | How to handle it |
| --- | --- | --- |
| Minor | Directly relevant to the code being changed, low risk, no change in behavior, covered by the tests already being run (for example, a misleading name, a duplicated line, an unclear condition in a function being edited) | Do it as part of the normal work, without asking |
| Moderate | Reaches beyond the current change or needs its own tests (for example, restructuring a module or consolidating duplicated code across files); also any nonessential cosmetic change, whatever its size | Don't do it now. Propose it, classify it ([section 11](#11-feature-design-and-scope-control)), and record it if deferred |
| Major (architectural) | Changes the system's structure, a component boundary, how data is stored, or a recorded decision | Never part of routine work. Write a justification (the problem, alternatives, risks, effect on data, migration and rollback), plan it as in [section 2](#2-milestone-planning-and-phases), add a Proposed entry to the decision record, and get the owner's explicit approval before starting. If one becomes necessary mid-phase, it is a High escalation ([section 8](#8-escalation)) |

## 4. Testing during development

| When | Run |
| --- | --- |
| During routine implementation | Targeted tests for the code being changed |
| At a checkpoint and at the end of a phase | The affected component's tests and relevant regression tests |
| Before milestone approval, and after any significant or risky change | The full test suite |

- **Verification gates.** Phase and milestone approval, and every merge,
  need a passing run of the full suite on the exact commit being approved or
  merged. If it cannot run, the approval waits and reports say "not yet
  verified"; a missing or skipped result is never a pass. A test that fails
  and then passes on retry in data-integrity code is investigated first.
- **Before any tests exist.** During project foundation, or any other
  documentation-only stage before code and tests exist, the gate is the
  documentation checks in [DOCUMENTATION.md](DOCUMENTATION.md#5-links-and-verification)
  (for example, every link and anchor resolves and no template markers
  remain in finished sections), run on the exact commit. Reports say
  plainly that no automated tests exist yet; never describe tests as passed.
- **Resource-aware testing.** Run checks where they cost least while still
  giving trustworthy evidence (for example, everyday runs locally or in a
  development workspace, and limited or paid hosted CI minutes at the gates).
  Record the arrangement in `docs/TESTING.md`.
- Resolve relevant test failures before building on the affected
  functionality.
- Avoid redundant test runs, but never reduce test coverage, reliability or
  data integrity to save time or tokens.
- Report the results of tests actually run. Never report a test as passing
  without running it.

## 5. Preserving established decisions

- Preserve all previously established project requirements and decisions.
  They are recorded in `REQUIREMENTS.md`, the decision record in
  `docs/ARCHITECTURE.md`, and `CLAUDE.md` with these standards.
- Do not remove or materially change an established standard, requirement or
  decision without the owner's approval. Record approved changes where the
  original is recorded.
- When an instruction appears to conflict with an established one, stop and
  ask the owner rather than choosing.

## 6. Bugs

- A significant bug is one that took real effort to diagnose, affected users
  or data, or taught a lesson worth keeping.
- Explain every significant bug and its resolution in
  `docs/DEVELOPMENT_LOG.md`, using the bug entry format there.
- Where practical, add a test that would have caught it.

## 7. Branches, commits and pushes

- Project foundation work uses the branch `docs/project-foundation`.
- Pushes, merges and commits follow rules 16 and 17 in CLAUDE.md.
- Commit documentation changes together with the code changes they describe,
  and batch documentation-only changes, since each push can use review time
  and CI resources.
- Incomplete work is committed on the working branch with "WIP" in the
  message, never on the main branch.
- Keep the documentation honest about what is complete, incomplete and
  unverified.

## 8. Escalation

Use one set of levels for technical concerns and for context health (how
reliably the session still remembers requirements and decisions).

| Level | Meaning | Action |
| --- | --- | --- |
| Low | Minor or non-urgent | Continue. Include it in the phase report. |
| Moderate | Affects the plan, quality or reliability, but nothing is at risk right now | Finish the current checkpoint safely, then raise it. For context health, recommend a fresh session at the next checkpoint. |
| High | Risk to data, security, established requirements or authorized scope, or failures that cannot be resolved; or context so degraded that further work is unreliable | Stop the affected work, preserve progress, and ask the owner now. |

Signs of degraded context include: the conversation has been automatically
summarized, the owner corrects the same thing twice, or work contradicts the
repository documentation. The owner's sense that the session has drifted is
reason enough to escalate. Never claim to know exactly how much context
remains unless that information is actually available.

Consolidate Low concerns and progress into the phase report instead of
interrupting the work. Review and audit findings
([section 12](#12-code-quality-review-and-audits)) use the same levels for
their severity.

## 9. Phase reports and session handoff

### Phase report

At the end of each phase, give the owner a concise report (in the
conversation, not as a file) covering:

1. Completed functionality.
2. Test results actually obtained.
3. Outstanding work and known limitations.
4. Significant technical concerns, including review findings not fixed in
   the phase.
5. Git branch, latest commit and whether it is pushed.
6. Context health, and whether a fresh session would help.
7. The recommended next phase.

The durable facts go into the documents that own them: a work entry in
`docs/DEVELOPMENT_LOG.md` and phase status in `ROADMAP.md`.

### Session handoff

When a fresh session is recommended:

1. Run the appropriate tests and state what is unverified.
2. Update the affected documentation, commit, and ask the owner to authorize
   a push.
3. Give a short, copy-and-paste handoff prompt naming the branch, latest
   commit, outstanding issues, relevant files and the next assignment. Point
   to the documents instead of repeating them.

Do not keep separate session logs. The repository is the source of truth.

## 10. Definition of done

A milestone is complete only when all of these are true:

- [ ] Its functionality works and meets the requirements it covers.
- [ ] Its tests exist, the full test suite passes, and `docs/TESTING.md`
      reflects them. (For a documentation-only milestone such as project
      foundation: the documentation checks pass, and the report says no
      tests exist yet.)
- [ ] All documentation affected by the change is updated and accurate.
- [ ] No planned functionality is described as though it exists.
- [ ] Its changes have been reviewed ([section 12](#12-code-quality-review-and-audits))
      and every finding is fixed or classified.
- [ ] Every improvement agreed for deferral during the milestone is
      recorded under Deferred improvements in `ROADMAP.md`.
- [ ] Significant bugs and their resolutions are in `docs/DEVELOPMENT_LOG.md`.
- [ ] Its short educational chapter is written (see
      [LEARNING.md](LEARNING.md)) and linked from `docs/learning/README.md`.
- [ ] New terms are in `docs/GLOSSARY.md`.
- [ ] `ROADMAP.md` and the `README.md` status are updated.
- [ ] Every documentation link has been verified.

## 11. Feature design and scope control

The core of the product comes first. Supplemental features should enhance it
without becoming essential to it.

### Reversibility and architectural simplicity

Rule 22 in CLAUDE.md applies. In addition:

- Prefer localized implementations and meaningful, self-contained commits.
- Before implementing a feature, consider what it would cost to simplify or
  remove it later.
- Challenge unnecessary coupling between unrelated parts of the system.

### Product discipline

- Define acceptance criteria before implementing, and stop refining once
  they are met. Further ideas become proposals, not extra work (minor
  improvements, as defined in [section 3](#improvements-found-while-working),
  are the exception).
- Priority order: critical safety (including data integrity), essential
  functionality, necessary usability, then discretionary polish.
- Challenge pre-MVP scope firmly. Desirable secondary features are deferred
  by default.
- Count the whole cost: development, testing, maintenance and resources
  (for example AI usage, CI minutes and the owner's review time).
- Respect the owner's purpose for the project, which may include enjoyment,
  creative exploration and learning, not only delivery or commercialization.
- Keep giving constructive technical disagreement when an idea or request
  adds unnecessary complexity, risk or cost, including requests from the
  owner, without interrupting the owner for routine, reversible decisions.

### Prioritization

Classify every proposed feature or improvement (including review and audit
findings) confidently as one of:

| Class | Meaning |
| --- | --- |
| Implement now | Belongs to the current, authorized work |
| End-of-milestone polish | Worth doing, after the milestone's functional work is approved |
| Later milestone | Belongs to a planned future milestone |
| Post-MVP | Not needed for the first complete version |
| Reject | Not worth its cost, or against the project's purpose |

Weigh cumulative complexity, maintainability, performance, reliability,
reversibility and alignment with the project's original purpose. Challenge
scope creep and unnecessary complexity rather than agreeing automatically,
and recommend a clear course of action. The owner makes the final call;
record it in `ROADMAP.md` (and `REQUIREMENTS.md` when a requirement changes).
Record each agreed deferral under Deferred improvements in `ROADMAP.md` when
it is agreed, and no later than the close of the milestone it came up in.

## 12. Code quality, review and audits

### Code quality

Rule 26 in CLAUDE.md applies. Prefer clear names, small focused functions,
explicit handling of failures and a structure that can be tested. Compact or
clever code that is harder to read, test or debug is not an improvement.
Optimize performance when there is evidence that it matters, but don't
choose a design that is known to perform badly at the expected data sizes.

### Code review

Every change is reviewed before it is merged. The author, including an AI
assistant, reviews the whole diff at each checkpoint before reporting it,
and the owner reviews the pull request. Review against this checklist:

| Area | Questions |
| --- | --- |
| Correctness | Does it meet the acceptance criteria? Does it handle failure, interruption and unexpected input (rule 24)? Do tests cover it? |
| Reuse and duplication | Does existing code already do this? Is logic repeated that should be shared? |
| Unnecessary complexity | Is this the simplest design that meets the criteria? Any speculative abstractions, flags or unused generality (rule 22)? |
| Performance | Is it reasonable at the expected data sizes? Any needless repeated work? Is each optimization justified by evidence? |
| Dead code | Any unused functions, variables, imports or files, commented-out code, or stale configuration? |
| Maintainability | Is it readable, well named, commented as rule 10 requires, testable and consistent with project conventions? Is the documentation updated? |

Handle findings by size ([section 3](#improvements-found-while-working)):
fix minor ones in the same change; classify the rest
([section 11](#11-feature-design-and-scope-control)). Rate their severity
with the escalation levels in [section 8](#8-escalation).

### Codebase audits

A review looks at one change. An audit looks at the whole codebase for
problems that build up between changes: duplication across modules, dead
code, drift from the architecture, outdated dependencies, gaps in tests,
and documentation that no longer matches the code.

- **When.** Schedule audits in `ROADMAP.md`: by default at the end of every
  third milestone, before a major architectural change, and whenever the
  owner asks. There is nothing to audit during project foundation.
- **Read-only.** An audit changes no code. It produces findings.
- **Classify each finding** before anything is implemented:

  | Field | Values |
  | --- | --- |
  | Severity | Low, Moderate or High ([section 8](#8-escalation)) |
  | Benefit | Low, Medium or High: what fixing it gains in reliability, maintainability, performance or clarity |
  | Regression risk | Low, Medium or High: the chance that fixing it breaks working behavior, given the current test coverage |
  | Recommendation | A class from [section 11](#prioritization) |

- **Report** the findings to the owner in plain language, as a table with a
  recommendation. Raise a High finding that puts data or security at risk at
  once, as section 8 requires.
- **Authorization.** Fix nothing until the owner authorizes it. Authorized
  fixes are planned as phases ([section 2](#2-milestone-planning-and-phases)),
  adding tests that protect existing behavior before changing code where the
  regression risk is not Low.
- **Record** the audit as a work entry in `docs/DEVELOPMENT_LOG.md`, and every
  agreed deferral in `ROADMAP.md`.
