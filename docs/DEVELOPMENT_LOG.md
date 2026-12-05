# Development Log: {{PROJECT_NAME}}

<!-- TEMPLATE: A dated, factual record of what was done, what went wrong and
     how it was resolved. Newest entries at the top. Do not rewrite old
     entries. If something turns out wrong, add a new entry that corrects it.
     Every significant bug must be recorded with its cause and resolution.
     Keep entries brief; teaching material belongs in docs/learning/. -->

## How to write entries

- **Work entry:** use for each session or meaningful chunk of progress.
- **Bug entry:** use for every significant bug: one that took real effort to
  diagnose, affected users or data, or taught a lesson worth keeping.
- Link to the relevant milestone, requirement IDs, decisions, commits and files.

### Work entry template

```markdown
## YYYY-MM-DD: Short title

**Milestone:** M# (phase P#, if any)
**Summary:** What was done, in one or two sentences.
**Verification:** Tests run and their results (say which were reused, and from which commit); independent review, or the owner's waiver; anything incomplete or unverified.
**Changes:** Files, components or documents affected.
**Decisions:** Links to any new D-### entries in ARCHITECTURE.md.
**Next steps:** What remains.
```

### Bug entry template

```markdown
## YYYY-MM-DD: Bug: Short description

**Milestone:** M#
**Symptom:** What was observed, and how it was noticed.
**Cause:** The underlying reason, not just the line that failed.
**Diagnosis:** How the cause was found (tools, steps, dead ends).
**Resolution:** What was changed to fix it (link the commit or files).
**Prevention:** Test added or practice adopted so it does not recur.
```

---

## Entries

## {{YYYY-MM-DD}}: Project created from template

**Milestone:** M0
**Summary:** Repository initialized from the software project template.
**Changes:** Documentation structure created; no application code exists.
**Next steps:** Draft [REQUIREMENTS.md](../REQUIREMENTS.md) and [ROADMAP.md](../ROADMAP.md).
