# AGENTS: {{PROJECT}}

Working notes for agents building this repo. Keep this file short; details live in [`docs/`](docs/README.md).

## Source of truth

{{SOURCE_OF_TRUTH}}
<!-- spec module on:  The product is defined by the **client spec** in `docs/flows/NN-*/` (one README per flow: rules, exact copy, screens).
     **Spec > flow doc > code, EXCEPT where `docs/product/deviations.md` overrides the spec.**
     spec module off: The product is defined by `docs/product/overview.md` and the decisions in `docs/product/open-questions.md`;
     the code is checked against them. -->
Decisions live in `docs/product/open-questions.md` (`OQ-n`). When something is unspecified, **ask the owner and record the answer
there**; behaviour comes from the spec or a recorded decision, never from a guess.

**What to work on: [`docs/plan/README.md`](docs/plan/README.md)** (settings, milestones) and [`docs/plan/protocol.md`](docs/plan/protocol.md)
(mandatory). One task at a time, one reviewable change per task, then **stop for review**.
**Agent context pack (read first): [`docs/agents/README.md`](docs/agents/README.md)**: brief, code map, recipes, vocabulary, pitfalls.

## Commands

{{COMMANDS}}
<!-- The exact build / test / lint commands, and any gotcha needed to run them (flags, env vars, a command that hangs). -->

## Project facts

{{FACTS}}
<!-- 5-10 lines: stack, layout, architecture rule, vocabulary rule ("say X, not Y"), licence and dependency policy, languages.
     Only what an agent cannot find with one lookup. -->

## How to work

- One slice at a time, one task at a time, in board order; tests with the code; then the review stop (`protocol.md` §7).
- Keep `docs/` in sync in the same change as behaviour changes.
- Commit policy: see `docs/plan/README.md` › Settings.
