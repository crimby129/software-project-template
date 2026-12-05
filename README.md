# {{PROJECT_NAME}}

> **Template notice:** This project was created from the software project template.
> Follow [TEMPLATE_GUIDE.md](TEMPLATE_GUIDE.md) to set it up, then delete this notice.

<!-- TEMPLATE: Replace every {{PLACEHOLDER}} and delete every "TEMPLATE:" comment
     once it has been addressed. Keep this file short: it is the front door,
     not the manual. Detailed material belongs in the documents linked below. -->

{{ONE_SENTENCE_DESCRIPTION}}

## Project status

<!-- TEMPLATE: State honestly what works today. Never describe planned
     functionality as though it already exists (see ROADMAP.md for plans). -->

**Current stage:** {{e.g. Project foundation / Milestone 1, phase 2 in progress / Released}}

| What works now | What is planned |
| --- | --- |
| {{implemented capability, or "Nothing yet: documentation only"}} | See [ROADMAP.md](ROADMAP.md) |

## What this project does

<!-- TEMPLATE: Two or three short paragraphs for a newcomer: the problem,
     who it is for, and what it does about it. Link to REQUIREMENTS.md
     for the full list instead of repeating it here. -->

{{PROBLEM_AND_AUDIENCE}}

Full requirements: [REQUIREMENTS.md](REQUIREMENTS.md)

## Getting started

<!-- TEMPLATE: Leave this section as "Not yet available" until there is
     something to install or run. Then list exact, copy-pasteable steps. -->

### Prerequisites

- {{tool or runtime and minimum version}}

### Installation

```text
{{installation commands}}
```

### Running the project

```text
{{run command}}
```

### Running the tests

```text
{{test command}}
```

More detail: [docs/TESTING.md](docs/TESTING.md)

## Project structure

<!-- TEMPLATE: Show only the top-level layout and what each part is for.
     The detailed design lives in docs/ARCHITECTURE.md. -->

```text
.
├── README.md            Project overview (this file)
├── REQUIREMENTS.md      What the project must do
├── ROADMAP.md           Milestones and their status
├── CLAUDE.md            Mandatory development instructions
├── docs/
│   ├── ARCHITECTURE.md  System design and decisions
│   ├── DEVELOPMENT_LOG.md
│   ├── TESTING.md
│   ├── GLOSSARY.md
│   ├── learning/        Project textbook (educational chapters)
│   └── standards/       Detailed development and documentation standards
└── {{source directory}}/  {{what it contains}}
```

## Documentation

| Document | Purpose |
| --- | --- |
| [REQUIREMENTS.md](REQUIREMENTS.md) | What the project must do and the constraints it works within |
| [ROADMAP.md](ROADMAP.md) | Milestones, their scope and current status |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How the system is structured and why |
| [docs/DEVELOPMENT_LOG.md](docs/DEVELOPMENT_LOG.md) | Chronological record of work, significant bugs and their fixes |
| [docs/TESTING.md](docs/TESTING.md) | Testing strategy and how to run the tests |
| [docs/GLOSSARY.md](docs/GLOSSARY.md) | Definitions of technical terms used in this project |
| [docs/learning/README.md](docs/learning/README.md) | The project textbook: educational chapters for each milestone |
| [CLAUDE.md](CLAUDE.md) | Mandatory development rules for contributors and AI assistants |
| [docs/standards/](docs/standards/README.md) | Detailed documentation, learning and workflow standards |

## Contributing

<!-- TEMPLATE: Describe how changes are proposed and reviewed. Delete this
     section for a solo project with no outside contributors. -->

Read [CLAUDE.md](CLAUDE.md) before making changes. Every change must keep the
documentation accurate. Changes are reviewed against the checklist in
[section 12 of the workflow standards](docs/standards/WORKFLOW.md#12-code-quality-review-and-audits),
and a milestone is finished only when it meets the
[definition of done](docs/standards/WORKFLOW.md#10-definition-of-done).

## License

{{LICENSE, or "Not yet chosen"}}
