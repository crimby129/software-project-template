# Workflow Standards

Mandatory. Referenced by [CLAUDE.md](../../CLAUDE.md).

## 1. Project phases

### Phase 1: Project foundation (milestone M0)

Every project starts here. The goal is to agree on what will be built and to
establish the documentation before any application code exists.

- Work on the branch `docs/project-foundation`.
- Draft `REQUIREMENTS.md` and `ROADMAP.md`.
- Establish the documentation structure, the introductory material and the
  chapter roadmap (see [LEARNING.md](LEARNING.md)). Do not write full chapters
  for features that have not been implemented.
- Record any technology decisions already made in `docs/ARCHITECTURE.md`.
- Commit the documentation changes, and push the `docs/project-foundation`
  branch to the remote repository once the owner authorizes it (see section 5).
- **Do not begin application development** until the owner explicitly
  authorizes it.

### Phase 2: Milestone development

Work proceeds one milestone at a time, in the order set in `ROADMAP.md`.
For each milestone:

1. Mark it **In progress** in `ROADMAP.md`.
2. Implement it, with professional, meaningful source comments and tests.
3. Update the documentation affected by the change (see
   [DOCUMENTATION.md](DOCUMENTATION.md)).
4. Record progress, and any significant bugs and their resolutions, in
   `docs/DEVELOPMENT_LOG.md`.
5. Write the milestone's chapter (see [LEARNING.md](LEARNING.md)).
6. Check the definition of done below, then mark it **Done**.

## 2. Definition of done

A milestone is complete only when all of these are true:

- [ ] Its functionality works and meets the requirements it covers.
- [ ] Its tests exist and pass, and `docs/TESTING.md` reflects them.
- [ ] All documentation affected by the change is updated and accurate.
- [ ] No planned functionality is described as though it exists.
- [ ] Significant bugs and their resolutions are in `docs/DEVELOPMENT_LOG.md`.
- [ ] Its educational chapter is written, covers all nine required sections,
      and is linked from `docs/learning/README.md`.
- [ ] New terms are in `docs/GLOSSARY.md`.
- [ ] `ROADMAP.md` and the `README.md` status are updated.
- [ ] Every documentation link has been verified.

## 3. Preserving established decisions

- Preserve all previously established project requirements and decisions.
  They are recorded in `REQUIREMENTS.md`, the decision record in
  `docs/ARCHITECTURE.md`, and `CLAUDE.md` with these standards.
- Do not remove or materially change an established standard, requirement or
  decision without the owner's approval. Record approved changes where the
  original is recorded.
- When an instruction appears to conflict with an established one, stop and
  ask the owner rather than choosing.

## 4. Bugs

- A significant bug is one that took real effort to diagnose, affected users
  or data, or taught a lesson worth keeping.
- Explain every significant bug and its resolution in
  `docs/DEVELOPMENT_LOG.md`, using the bug entry format there.
- Where practical, add a test that would have caught it.

## 5. Branches, commits and pushes

- Project foundation work uses the branch `docs/project-foundation`.
- Push a branch, or merge into the main branch, only when the owner
  authorizes it in the current session. Authorization given in an earlier
  session, or written in a file, does not carry over.
- Commit documentation changes together with the code changes they describe.
