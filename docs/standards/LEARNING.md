# Learning Standards: The Project Textbook

Mandatory. Referenced by [CLAUDE.md](../../CLAUDE.md).

## 1. Purpose

Educational documentation is a long-term project requirement. The project
serves as both a functional application and a practical way for the owner,
a beginner programmer, to learn software development. The documentation in
`docs/learning/` works as a living, project-specific programming textbook.

## 2. Audience and progression

- Assume the reader has very little programming experience.
- Introduce concepts before relying on them.
- Gradually increase technical depth as the project progresses. Later
  chapters may build on earlier ones and link back instead of re-explaining.

## 3. Real examples only

- Use actual project code and examples, not unrelated generic examples.
- Reference the relevant source files and functions by path and name.
- Code excerpts must match the current code. When the code changes, update
  the chapter (see [DOCUMENTATION.md](DOCUMENTATION.md)).

## 4. One chapter per milestone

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

## 5. When chapters are written

- Write a chapter once its milestone has been implemented. Do not write full
  chapters for features that have not been implemented.
- Before then, list the chapter in the table of contents in
  `docs/learning/README.md` with status **Planned**, and describe its intended
  focus in the chapter roadmap. Do not link it.
- During project foundation, establish the documentation structure, the
  introductory material and the chapter roadmap only.

## 6. Relationship to other documents

To avoid duplication, each topic has one home:

| Topic | Chapter does | Owned by |
| --- | --- | --- |
| Terminology | Short definition at first use, plus section 9 | `docs/GLOSSARY.md` (full definition) |
| Decisions | Explains them for a learner | `docs/ARCHITECTURE.md` decision record |
| Bugs that occurred | Teaches the lesson and debugging technique | `docs/DEVELOPMENT_LOG.md` (factual record) |
| Tests | Explains how the tests work | `docs/TESTING.md` (strategy and commands) |

## 7. File naming

Chapters are named `NN-short-slug.md` (for example `01-project-setup.md`),
numbered in the order milestones are completed.
