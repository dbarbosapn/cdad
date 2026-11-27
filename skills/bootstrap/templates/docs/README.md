# {{PROJECT}} docs

Documentation for agents (and humans) building {{PROJECT}}: {{ONE_LINE_DESCRIPTION}}

> **Rule of thumb:** {{AUTHORITY_ORDER}}
> <!-- spec on:  spec > flow doc > code, except where product/deviations.md overrides the spec.
>      spec off: recorded decisions > architecture docs > code. -->
> Every decision is in [`product/open-questions.md`](product/open-questions.md). Unspecified behaviour becomes a new open
> question for the owner, answered and recorded before it is built.

## Reading order

0. **Coding agents:** [`agents/README.md`](agents/README.md) (brief, code map, recipes, vocabulary, pitfalls), then
   [`plan/README.md`](plan/README.md) (what to do next).
1. [`product/overview.md`](product/overview.md): what this is, for whom, principles, scope.
2. [`product/glossary.md`](product/glossary.md): the vocabulary. **Use these exact terms in code and docs.**
3. [`product/open-questions.md`](product/open-questions.md): every owner decision (`OQ-n`).
4. [`architecture/`](architecture/): target architecture, [`current-state.md`](architecture/current-state.md) (code today vs target),
   [`decisions.md`](architecture/decisions.md) (technical decisions, dependencies).
5. [`engineering/`](engineering/): build, test, conventions.
<!-- spec module adds: deviations.md, behaviour-rules.md, flows/ and the flow map below. -->

## Conventions used in these docs

- **IDs:** `OQ-n` = owner decision; `A-01` = task (slice letter + number); `A01-2` = inbox entry 2 raised by task A-01.
<!-- spec module adds: `07/R10` = flow 7 rule 10; `X/3` = cross-cutting rule 3; `7.4` = screen 4 of flow 7. -->
- "**Current code**" notes describe the repo as it is today; the target is always the spec and the decisions.
