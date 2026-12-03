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

Each development milestone has a corresponding chapter covering all of the
following, in this order:

1. What we are building and why.
2. Foundational programming concepts needed to understand it.
3. How those concepts are applied in our actual codebase.
4. Walkthroughs of important code sections.
5. Architectural decisions, alternatives and tradeoffs.
6. Common mistakes, potential bugs and debugging techniques.
7. How the functionality is tested.
8. Optional beginner-friendly exercises.
9. Definitions of newly introduced technical terminology.

All nine sections must be present. Their length follows the complexity of the
milestone (see the proportion rules in [DOCUMENTATION.md](DOCUMENTATION.md)).
A section may be brief, or state "Not applicable" with a reason.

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
| Terminology | Short definition at first use, plus section 9 | `docs/GLOSSARY.md` (full definition) |
| Decisions | Explains them for a learner | `docs/ARCHITECTURE.md` decision record |
| Bugs that occurred | Teaches the lesson and debugging technique | `docs/DEVELOPMENT_LOG.md` (factual record) |
| Tests | Explains how the tests work | `docs/TESTING.md` (strategy and commands) |

## 6. File naming

Chapters are named `NN-short-slug.md` (for example `01-project-setup.md`),
numbered in the order milestones are completed.
