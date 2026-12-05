# Testing: {{PROJECT_NAME}}

<!-- TEMPLATE: How the project is tested and how to run the tests. Describe
     only tests that exist. Planned testing goes under "Planned" or in the
     milestone's deliverables. Before any code exists, write
     "No automated tests exist yet" in section 3. -->

**Last updated:** {{YYYY-MM-DD}}

## 1. Testing strategy

<!-- TEMPLATE: Which kinds of tests this project uses, and why. Delete the
     rows that do not apply. Explain the terms in docs/GLOSSARY.md. -->

| Test type | What it checks | Used in this project? |
| --- | --- | --- |
| Unit tests | Individual functions or components in isolation | {{Yes / No / Planned}} |
| Integration tests | Several components working together | {{Yes / No / Planned}} |
| End-to-end tests | The whole system, as a user would use it | {{Yes / No / Planned}} |
| Manual tests | Checks a person performs from a checklist | {{Yes / No / Planned}} |

**Tools:** {{test framework and supporting tools, once decided; see docs/ARCHITECTURE.md}}

## 2. Running the tests

```text
{{command to run all tests}}
{{command to run a single test or file}}
```

**Expected result:** {{what a passing run looks like}}

**Reusing results:** {{how the project shows that verification inputs are
unchanged (fingerprint, hash or other comparison), or "Not used: every gate
reruns"}}.

Which tests to run at each stage of development (targeted, checkpoint,
full suite) is set in
[WORKFLOW.md section 4](standards/WORKFLOW.md#4-testing-during-development).

## 3. Test organization

<!-- TEMPLATE: Where tests live and how they are named, so a newcomer can
     find the test for any piece of code. -->

- **Location:** `{{path/to/tests}}`
- **Naming convention:** {{convention}}

## 4. Coverage by milestone

<!-- TEMPLATE: Shows which requirements are verified, and how. Update this
     when a milestone is completed. A requirement with no test should be
     listed under section 6. -->

| Milestone | Requirement | Verified by | Type |
| --- | --- | --- | --- |
| {{M1}} | {{FR-001}} | `{{test name or checklist item}}` | {{Unit}} |

## 5. Manual test checklists

<!-- TEMPLATE: For behavior that is not tested automatically. -->

### {{Feature or milestone}}

- [ ] {{step and expected result}}

## 6. Known gaps

<!-- TEMPLATE: What is not tested yet, and why. Being honest here is part of
     documentation accuracy. -->

- {{gap}}
