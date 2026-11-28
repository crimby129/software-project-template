# Using This Template

This repository is a universal starting point for software projects. It does
not assume any language, framework, database, hosting platform or type of
application. It gives every project the same documentation structure and the
same development rules.

Delete this file once setup is complete. Everything it describes is then
recorded in the project's own documents.

## Conventions used in the templates

| Marker | Meaning | What to do |
| --- | --- | --- |
| `{{PLACEHOLDER}}` | A value specific to your project | Replace it |
| `<!-- TEMPLATE: ... -->` | Guidance for whoever fills in the document (hidden when rendered) | Follow it, then delete it |
| A section that does not apply | — | Delete it, rather than leaving it empty |

To find anything you have not filled in yet, search the repository for `{{`
and `TEMPLATE:`. A project is fully set up when both searches find nothing
outside this file, `CHAPTER_TEMPLATE.md` and `docs/standards/`.

## Starting a new project

1. Create a new repository from this template (on GitHub: **Use this template**).
2. Create the branch `docs/project-foundation`. All setup work happens there
   (see [docs/standards/WORKFLOW.md](docs/standards/WORKFLOW.md)).
3. Fill in, in this order:
   1. [REQUIREMENTS.md](REQUIREMENTS.md): what the project must do.
   2. [ROADMAP.md](ROADMAP.md): milestones that deliver those requirements.
   3. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): technology decisions made so far.
   4. [docs/learning/README.md](docs/learning/README.md): textbook introduction and chapter roadmap.
   5. [README.md](README.md): project overview and status.
   6. The **Project-specific instructions** section of [CLAUDE.md](CLAUDE.md).
4. Add a first entry to [docs/DEVELOPMENT_LOG.md](docs/DEVELOPMENT_LOG.md).
   Leave [docs/TESTING.md](docs/TESTING.md) and [docs/GLOSSARY.md](docs/GLOSSARY.md)
   mostly empty until there is something to record.
5. Check that every documentation link works.
6. Get the owner's approval of the requirements and roadmap. Application
   development begins only when the owner explicitly authorizes it.

## What each file is for

| File | Single source of truth for |
| --- | --- |
| [CLAUDE.md](CLAUDE.md) | Mandatory rules, read first by contributors and AI assistants |
| [docs/standards/](docs/standards/README.md) | Detailed standards that CLAUDE.md requires |
| [REQUIREMENTS.md](REQUIREMENTS.md) | What the project must do |
| [ROADMAP.md](ROADMAP.md) | When it is built; milestone status |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How it is built; technical decisions |
| [docs/DEVELOPMENT_LOG.md](docs/DEVELOPMENT_LOG.md) | What happened, including bugs and fixes |
| [docs/TESTING.md](docs/TESTING.md) | How it is verified |
| [docs/GLOSSARY.md](docs/GLOSSARY.md) | What terms mean |
| [docs/learning/](docs/learning/README.md) | Teaching how and why it works |

## Updating the template itself

Improve the template in this repository, not in individual projects, so
future projects benefit. Projects already created from it do not update
automatically. Copy improvements across by hand where they are wanted.
