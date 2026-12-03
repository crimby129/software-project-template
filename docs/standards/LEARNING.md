# Learning Standards: The Project Textbook

Mandatory. Referenced by [CLAUDE.md](../../CLAUDE.md).

## 1. Purpose

Rules 3 to 7 in CLAUDE.md make the textbook in `docs/learning/` a long-term
requirement. This file sets out how it is written. Keep it useful, concise
and proportional: it must teach, not slow development down.

## 2. Audience, progression and examples

Rules 5 and 6 in CLAUDE.md apply. In addition, later chapters build on
earlier ones and link back instead of re-explaining, and code excerpts must
match the current code: when the code changes, update the chapter.

## 3. One chapter per milestone

Each development milestone has one short chapter. It covers, where relevant:

1. What changed: what was built and why it matters to the user.
2. How it works: the key ideas, introduced before they are used, and where
   they are in the code (files and functions).
3. Why it was done that way: the decisions and the alternatives considered.
4. Real problems hit and how they were found and solved (never invented).
5. How it was tested.
6. New terms.

Leave out what doesn't apply, and keep each chapter proportional to its
milestone (see the proportion rules in [DOCUMENTATION.md](DOCUMENTATION.md));
short is fine. Optional exercises may be added where they genuinely help.

Start from [`docs/learning/CHAPTER_TEMPLATE.md`](../learning/CHAPTER_TEMPLATE.md).

## 4. When chapters are written

- Write a chapter once its milestone has been implemented (rule 7). Before
  then, list the chapter in the table of contents in
  `docs/learning/README.md` with status **Planned**, and describe its intended
  focus in the chapter roadmap. Do not link it.
- During project foundation, establish the documentation structure, the
  introductory material and the chapter roadmap only.

## 5. Relationship to other documents

To avoid duplication, each topic has one home:

| Topic | Chapter does | Owned by |
| --- | --- | --- |
| Terminology | Short definition at first use, plus its new-terms list | `docs/GLOSSARY.md` (full definition) |
| Decisions | Explains them for a learner | `docs/ARCHITECTURE.md` decision record |
| Bugs that occurred | Teaches the lesson and debugging technique | `docs/DEVELOPMENT_LOG.md` (factual record) |
| Tests | Explains how the tests work | `docs/TESTING.md` (strategy and commands) |

## 6. File naming

Chapters are named `NN-short-slug.md` (for example `01-project-setup.md`),
numbered in the order milestones are completed.
