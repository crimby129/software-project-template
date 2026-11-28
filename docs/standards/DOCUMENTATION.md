# Documentation Standards

Mandatory. Referenced by [CLAUDE.md](../../CLAUDE.md).

## 1. Required documents

Every project maintains these documents. Each one is the single source of
truth for its topic. Other documents link to it instead of repeating it.

| Document | Source of truth for |
| --- | --- |
| `README.md` | Project overview, current status, and links to every document below |
| `REQUIREMENTS.md` | What the project must do; established requirements |
| `ROADMAP.md` | Milestones, their scope and status |
| `docs/ARCHITECTURE.md` | System design and the decision record |
| `docs/DEVELOPMENT_LOG.md` | Chronological record of work, significant bugs and their resolutions |
| `docs/TESTING.md` | Testing strategy, how to run tests, coverage and gaps |
| `docs/GLOSSARY.md` | Canonical definitions of technical terms |
| `docs/learning/` | The educational textbook; `docs/learning/README.md` is its linked table of contents |

The main `README.md` must link to every one of these documents.

## 2. Keeping documentation accurate

- Update the relevant documentation whenever the implementation changes, in
  the same change as the code, not later.
- Documentation accuracy is part of the completion criteria for every
  milestone (see the definition of done in [WORKFLOW.md](WORKFLOW.md)).
- Never document planned functionality as though it already exists. Use the
  status labels in `ROADMAP.md` (Planned, In progress, Done) and label
  anything not yet built as planned or proposed.
- When code and documentation disagree, treat it as a defect. Find out which
  one is wrong and fix it.

### What to update when

| When this changes | Update |
| --- | --- |
| A requirement is added, changed or withdrawn (owner approval needed) | `REQUIREMENTS.md` (including its change history), `ROADMAP.md` if scope moves |
| A technical decision is made or reversed | `docs/ARCHITECTURE.md` decision record |
| Structure, components or data change | `docs/ARCHITECTURE.md`, `README.md` project structure if top-level |
| Tests are added or the way to run them changes | `docs/TESTING.md`, `README.md` commands |
| A significant bug is diagnosed and fixed | `docs/DEVELOPMENT_LOG.md` bug entry |
| A milestone starts or finishes | `ROADMAP.md` status, `README.md` status, development log entry |
| A milestone is completed | Its chapter in `docs/learning/` and the table of contents |
| A new technical term appears in the docs | `docs/GLOSSARY.md` |
| Code covered by a chapter changes | That chapter (walkthroughs, links, excerpts) |

## 3. Proportion and redundancy

- Avoid redundant explanations and unnecessary documentation. Say each thing
  once, in the document that owns the topic, and link to it elsewhere.
- Keep documentation proportional to the complexity of each milestone. A
  small milestone gets short documentation.
- Delete template sections that do not apply rather than leaving them empty.

## 4. Separation from code

- Keep educational documentation separate from production code. Teaching
  material lives in `docs/learning/`, not in source comments.
- Source code uses professional, meaningful comments: explain intent, reasons
  and non-obvious behavior. Do not narrate what the code plainly does, and
  do not write tutorials in comments.

## 5. Links and verification

- Use relative links between documents so they work on any host and in any
  local copy.
- Link to files that exist. Link a planned document or chapter only once it
  has been created; until then name it without a link.
- Before a milestone or documentation change is complete, verify that every
  relative link resolves to an existing file, and every `#anchor` to an
  existing heading.

## 6. Template markers

Documents created from the template use `{{PLACEHOLDER}}` for values and
`<!-- TEMPLATE: ... -->` for guidance. Both are removed as each section is
completed. A remaining marker means the section is unfinished.
