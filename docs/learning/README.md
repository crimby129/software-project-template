# {{PROJECT_NAME}}: The Project Textbook

<!-- TEMPLATE: This is the table of contents and introduction for the
     project's living textbook. The rules for writing chapters are in
     docs/standards/LEARNING.md, and the chapter skeleton is in
     CHAPTER_TEMPLATE.md in this directory.
     Only link chapters that have been written. A chapter is written after its
     milestone is implemented; until then it is listed as "Planned". -->

## About this textbook

This textbook teaches software development by explaining how
**{{PROJECT_NAME}}** is actually built. Each chapter corresponds to one
milestone of the project and uses the project's real code as its examples.

**Who it is for:** {{readers with very little programming experience, or the
audience defined for this project}}.

**How it is organized:** Chapters follow the order in which the project was
built. Early chapters introduce foundational ideas slowly; later chapters
assume what came before and go deeper.

## How to read this textbook

1. Read the chapters in order. Each one builds on the previous chapters.
2. Keep the source code open beside the chapter and follow the file links.
3. Look up unfamiliar terms in the [glossary](../GLOSSARY.md).
4. Try the exercises at the end of each chapter. They are optional, but they
   are the fastest way to learn.
5. When something breaks, check the [development log](../DEVELOPMENT_LOG.md)
   to see how similar problems were solved.

## What you need before starting

<!-- TEMPLATE: List the tools a reader must install to follow along, once
     they are decided. Until then, say so. -->

- {{prerequisite, or "To be decided in Project foundation"}}

## Table of contents

<!-- TEMPLATE: One row per chapter. The Status column must match the real
     state: Planned (milestone not built, so no chapter yet), Draft (written,
     under review) or Complete. Link the title only once the file exists. -->

| # | Chapter | Milestone | Status |
| --- | --- | --- | --- |
| 1 | {{Chapter title}} | {{M1}} | Planned |

## Chapter roadmap

<!-- TEMPLATE: The concepts each planned chapter is expected to teach, taken
     from the "Learning focus" of each milestone in ROADMAP.md. This plans the
     learning progression. It does not promise that the features exist. -->

| # | Planned focus | Builds on |
| --- | --- | --- |
| 1 | {{main concepts}} | No prior chapters |

## Related documents

- [Roadmap](../../ROADMAP.md): milestone plan and status
- [Architecture](../ARCHITECTURE.md): how the system fits together
- [Testing](../TESTING.md): how the project is tested
- [Glossary](../GLOSSARY.md): definitions of terms
- [Development log](../DEVELOPMENT_LOG.md): what happened, including bugs and fixes
- [Learning standards](../standards/LEARNING.md): rules for writing chapters
