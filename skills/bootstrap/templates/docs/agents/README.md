# Agent context pack

Read this page first (about 3 minutes). It gives a coding agent enough context to start a task without exploring the whole repo.
Everything else is linked, not repeated.

## The project in 10 lines

{{TEN_LINES}}
<!-- 1. What it is, stack, licence.  2. Layout (modules, packages).  3. Source of truth and authority order.
     4. Tiers/editions.  5. Vocabulary rule.  6. Architecture rule.  7. What is built today (link current-state.md).
     8. Work one task at a time, then stop for review.  9. Never invent behaviour: ask, record OQ-n.  10. The one command gotcha. -->

## Reading order for a task

| You are about to... | Read |
|---------------------|------|
| build a feature | its Refs, then the spec it cites{{SPEC_ROW}} |
| touch data / persistence | `docs/architecture/` (data model) |
| write tests | [`recipes.md`](recipes.md), `docs/engineering/build-and-test.md` |
| not sure what a word means | [`vocabulary.md`](vocabulary.md), `docs/product/glossary.md` |
| something fails oddly | [`pitfalls.md`](pitfalls.md) |

## Pack contents

- [`codebase-map.md`](codebase-map.md): where everything lives today, and where new code goes.
- [`recipes.md`](recipes.md): step-by-step for the common changes.
- [`vocabulary.md`](vocabulary.md): working words and IDs, how requests and reports are worded.
- [`pitfalls.md`](pitfalls.md): environment and repo gotchas that waste time.
