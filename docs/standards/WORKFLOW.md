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

Work proceeds one milestone at a time, in the order set in `ROADMAP.md`.
For each milestone:

1. Plan it and divide it into phases (see [section 2](#2-milestone-planning-and-phases)).
   Mark it **In progress** in `ROADMAP.md`.
2. Implement it one authorized phase at a time, with professional, meaningful
   source comments and tests (see sections [3](#3-working-within-a-phase)
   and [4](#4-testing-during-development)).
3. Update the documentation affected by each change (see
   [DOCUMENTATION.md](DOCUMENTATION.md)).
4. Record progress, and any significant bugs and their resolutions, in
   `docs/DEVELOPMENT_LOG.md`.
5. Write the milestone's chapter (see [LEARNING.md](LEARNING.md)). Chapters
   are per milestone, not per phase.
6. Check the definition of done below, then mark it **Done**.

## 2. Milestone planning and phases

- **Plan before implementing.** Before writing code for a milestone, plan its
  design and identify its checkpoints, their size and complexity,
  dependencies and technical risks. Record the design in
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
  or decisions ([section 5](#5-preserving-established-decisions)) or a push
  ([section 7](#7-branches-commits-and-pushes)), unless the owner says so.

## 3. Working within a phase

- Manage routine checkpoints within an authorized phase without asking.
- Split a complex checkpoint into smaller, independently testable steps when
  that helps find faults. Do not split straightforward work.
- Routine sub-steps and reversible technical decisions do not need the
  owner's approval. Significant decisions are still recorded in the
  `docs/ARCHITECTURE.md` decision record. Recording is not the same as
  asking for approval.
- If a checkpoint turns out substantially larger or more complicated than
  planned, reassess its plan before continuing. If the phase can no longer
  be finished as authorized, escalate ([section 8](#8-escalation)).
- Prefer meaningful stopping points over time limits. Keep autonomous periods
  reasonably short by keeping phases small.

## 4. Testing during development

| When | Run |
| --- | --- |
| During routine implementation | Targeted tests for the code being changed |
| At a checkpoint and at the end of a phase | The affected component's tests and relevant regression tests |
| Before milestone approval, and after any significant or risky change | The full test suite |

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
- Push a branch, or merge into the main branch, only when the owner
  authorizes it in the current session. Authorization given in an earlier
  session, or written in a file, does not carry over.
- Commit documentation changes together with the code changes they describe.
- Commit at meaningful, recoverable checkpoints (a verified checkpoint, the
  end of a phase), not after every trivial change.
- Never leave work only on an uncommitted working copy at the end of a
  session. Commit incomplete work on the working branch with "WIP" in the
  message, never on the main branch, and ask the owner to authorize a push.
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
interrupting the work.

## 9. Phase reports and session handoff

### Phase report

At the end of each phase, give the owner a concise report (in the
conversation, not as a file) covering:

1. Completed functionality.
2. Test results actually obtained.
3. Outstanding work and known limitations.
4. Significant technical concerns.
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
      reflects them.
- [ ] All documentation affected by the change is updated and accurate.
- [ ] No planned functionality is described as though it exists.
- [ ] Significant bugs and their resolutions are in `docs/DEVELOPMENT_LOG.md`.
- [ ] Its educational chapter is written, covers all nine required sections,
      and is linked from `docs/learning/README.md`.
- [ ] New terms are in `docs/GLOSSARY.md`.
- [ ] `ROADMAP.md` and the `README.md` status are updated.
- [ ] Every documentation link has been verified.

## 11. Feature design and scope control

The core of the product comes first. Supplemental features should enhance it
without becoming essential to it.

### Reversibility and architectural simplicity

- Keep supplemental features modular, and removable without destabilizing
  core functionality.
- Separate presentation, behaviour and data storage wherever practical.
- Prefer localized implementations and meaningful, self-contained commits.
- Before implementing a feature, consider what it would cost to simplify or
  remove it later.
- Challenge unnecessary coupling between unrelated parts of the system.
- Avoid speculative abstractions, elaborate plugin architectures and
  unnecessary feature flags.

### Prioritization

Classify every proposed feature confidently as one of:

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
