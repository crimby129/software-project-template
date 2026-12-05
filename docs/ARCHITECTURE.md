# Architecture: {{PROJECT_NAME}}

<!-- TEMPLATE: Describes HOW the system is built and WHY it is built that way.
     Describe only what exists or has been formally decided. Label anything
     else as "Proposed". Keep diagrams and descriptions in step with the code:
     an inaccurate architecture document is worse than none.
     Educational explanations of these ideas belong in docs/learning/, not here. -->

**Last updated:** {{YYYY-MM-DD}}

## 1. Overview

<!-- TEMPLATE: A short paragraph a newcomer can read in one minute: what the
     main parts are and how they work together. Before any code exists, write
     "No application code exists yet" and list only decisions already made. -->

{{OVERVIEW}}

## 2. System context

<!-- TEMPLATE: What sits outside the system and talks to it: users, other
     services, devices, files, external data sources. A simple diagram is
     ideal. Any text-based diagram format works, for example: -->

```text
{{actor}} ──> [ {{PROJECT_NAME}} ] ──> {{external system}}
```

## 3. Technology choices

<!-- TEMPLATE: Fill in only once decided. Record the reasoning as a decision
     in section 7. Delete rows that do not apply to this project. -->

| Area | Choice | Decision |
| --- | --- | --- |
| Language(s) | {{choice}} | {{D-001}} |
| Framework(s) | {{choice, or "none"}} | {{D-...}} |
| Data storage | {{choice, or "none"}} | {{D-...}} |
| Testing tools | {{choice}} | {{D-...}} |
| Hosting / distribution | {{choice, or "not yet decided"}} | {{D-...}} |

## 4. Components

<!-- TEMPLATE: One subsection per major part of the system. Link to source
     files and the main functions or types once they exist. -->

### {{Component name}}

- **Responsibility:** {{what it does, in one sentence}}
- **Location:** `{{path/to/source}}`
- **Depends on:** {{other components}}
- **Key functions or types:** `{{name}}`

## 5. Data

<!-- TEMPLATE: What information the system stores or processes, its shape,
     and where it lives. Delete if the project handles no persistent data. -->

{{DATA_DESCRIPTION}}

## 6. Key flows

<!-- TEMPLATE: Step-by-step walkthroughs of the most important things the
     system does, e.g. "what happens when a user saves a record". -->

### {{Flow name}}

1. {{step}}

## 7. Decision record

<!-- TEMPLATE: Every significant technical decision, newest last. Decisions
     here are established and must be preserved unless the owner approves a
     change; record changes as a new decision that supersedes the old one,
     rather than editing history. If this section grows large, move each
     decision to its own file under docs/decisions/ and keep an index here. -->

### D-001: {{decision title}}

- **Date:** {{YYYY-MM-DD}}
- **Status:** {{Proposed / Accepted / Superseded by D-00X}}
- **Context:** {{the problem or need that required a decision}}
- **Decision:** {{what was chosen}}
- **Alternatives considered:** {{option: why it was not chosen}}
- **Consequences / tradeoffs:** {{what this makes easier and harder}}

## 8. Cross-cutting concerns

<!-- TEMPLATE: Topics that affect many components. Include only those that
     apply, and keep each short. -->

- **Error handling:** {{approach}}
- **Configuration:** {{how settings are supplied}}
- **Security and secrets:** {{how credentials are kept out of the code}}
- **Logging:** {{approach}}

## 9. Known limitations and technical debt

<!-- TEMPLATE: Limitations the design accepts, including any the owner has
     explicitly accepted (docs/standards/WORKFLOW.md section 3, defects and
     blocking findings). Agreed improvements that are
     scheduled for later are tracked under Deferred improvements in
     ROADMAP.md: link there rather than repeating them. -->

- {{limitation, and the plan to address it if any}}
