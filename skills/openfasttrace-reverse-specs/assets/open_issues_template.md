# Open Issues

This file collects every unresolved issue found while reverse-engineering the specification: contradictions, missing intent, duplicate behavior, weakly supported conclusions, and missing coverage.

It is the only place open issues are recorded. Do not add `Open Issues` sections to requirement or design documents.

Create this file at the project root only when at least one issue is unresolved. Delete it when you resolve the last entry.

Number entries `OI-1`, `OI-2`, and so on. Keep the numbers stable so that reports and decision checkpoints can cite them. Delete a resolved entry instead of marking it as done. List the entries that block a traceable draft first.

## OI-1: `<Short Issue Title>`

Affected items:

* `scn~<scenario-id>~1` in `doc/requirements/requirements.md`
* `dsn~<design-item-id>~1` in `doc/design/runtime_view.md`

Source evidence:

* `<source and location>`
* `<conflicting source and location>`

Issue:

`<The contradiction, missing intent, or uncertainty.>`

Decision needed:

`<Question for the user or future maintainer.>`

Recommended default:

`<The value to keep in the draft when no decision is available, or None.>`

## What to Look For

Record an entry when you find one of:

* **Requirements and design mismatches:** a scenario, requirement, or feature that the observed design does not cover.
* **Implemented behavior without requirement:** code, test, API, command, or UI behavior with no matching requirement.
* **Requirement without observed implementation:** a requirement or scenario with no matching implementation evidence.
* **Contradictions between sources:** one source says one thing, another says something else.
* **Architecture constraints:** constraint contradiction or unresolved assumption.
* **Context and scope:** context contradiction, undocumented external interface, or unclear system boundary.
* **Solution strategy:** strategy contradiction, unclear quality priority, or undocumented architectural tradeoff.
* **Building block view:** missing component responsibility, unclear dependency direction, or mismatch between code and requirements.
* **Runtime view:** scenario without design coverage, code behavior without requirement, or runtime contradiction.
* **Deployment view:** deployment contradiction, undocumented runtime dependency, or unclear operational boundary.
* **Crosscutting concepts:** crosscutting contradiction, missing policy, or unclear responsibility.
* **Architecture decisions:** decision contradiction, undocumented tradeoff, or missing decision.
* **Quality requirements:** quality-rule contradiction, missing gate, or unclear verification expectation.
* **Risks and technical debt:** risk contradiction, missing mitigation, or unresolved debt question.
* **Glossary:** unclear term, duplicate term, or terminology contradiction.
* **Decisions needed:** a question that requires user or maintainer resolution.
