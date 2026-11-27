---
name: ingest-spec
description: Turn a client spec into cdad flow docs (docs/flows/NN-*/ with rules, exact copy, screens). Use when the owner brings mockups (a Claude Design canvas, Figma export, screenshots, HTML), an API contract for a server, a changed design, or pastes a handoff entry from a client's agent.
---

The **client spec** is what the client (the user, or the app that calls this server) sees. This skill files it as **flows**: one
folder per user-visible journey, `docs/flows/NN-slug/`, each with a `README.md` that holds numbered **rules** (`NN/Rn`), the
**exact copy**, and the **screens** (or endpoints) they come from. Code is later checked rule by rule against these files, so a rule is
a single, testable statement of behaviour.

## 0. First run in this repo

If `docs/flows/` does not exist, create the module files from [`templates/`](templates/): `docs/flows/README.md` (flow map, from `flows-README.md`),
`docs/product/deviations.md`, `docs/product/behaviour-rules.md`, `docs/design/screens-index.md` (screens only), and
`docs/design/SOURCE.md`: where the spec came from (link or path, snapshot date), how its assets were produced, how to re-ingest it. Turn the spec module on
in `docs/plan/README.md` › Settings and add the spec rows to `docs/README.md` and `AGENTS.md` (authority order: spec > flow doc > code,
except deviations).

## 1. Pick the branch

| The owner brings | Read |
|------------------|------|
| A Claude Design canvas (claude.ai artifact link) | [`CLAUDE-DESIGN.md`](CLAUDE-DESIGN.md), then step 2 |
| Screens as files: PNG/JPG screenshots, HTML, a Figma or other export | step 2 directly |
| An API contract (OpenAPI, a contract doc) for a server | [`API-CONTRACT.md`](API-CONTRACT.md) instead of step 2 |
| A handoff entry pasted from a client's agent | [`HANDOFF-IN.md`](HANDOFF-IN.md) instead of step 2 |
| A change to a spec already ingested | step 2 for the changed screens only, then step 4 |

## 2. Screens to flows

1. **Group** the screens into flows by journey (the canvas rows, the export's pages, or your proposal confirmed by the owner). Number
   flows `01`.., screens `flow.index` (`7.4`). Files: `docs/flows/NN-slug/screens/NN-MM-slug.png` (and `.html` when you have markup:
   the HTML is the authority for exact values). Keep the originals untouched; they mirror the source.
2. **Write each flow README** from [`templates/flow-README.md`](templates/flow-README.md). Look at every screen; for each, write rules
   for: structure and controls, every state (empty, loading, error, offline, disabled), what each action does and where it leads,
   confirmations and their counts, and the edge cases the screen implies. Copy every visible string verbatim into **Copy**; mark runtime
   values as `[N]`, `[DATE]`, `[NAME]`. Sample data in a mockup is illustrative, not a rule.
3. **Cross-cutting rules** (the same behaviour in several flows: delete cascades, confirmations, empty states, offline) go once into
   `behaviour-rules.md` as `X/n`; flows cite them.
4. **Index:** add every screen to `screens-index.md` and every flow to the flow map.

Done when every screen is in exactly one flow, every interactive element on every screen is covered by a rule, and every string on
every screen appears in a Copy section.

## 3. Gaps and conflicts

A spec always leaves gaps (what happens after X? what if the list is empty?) and the screens sometimes contradict each other.
Collect each one as a question with a proposed default; ask the owner **one question per AskUserQuestion call**, and record each answer
with `cdad:decide` (an `OQ-n`, plus a deviation when the answer overrides a screen). A gap the owner defers stays under **Open** in
`open-questions.md`. Rules state only what the spec or a decision says.

## 4. Update what depends on the spec

- `architecture/current-state.md`: fill the "gap to target" column for areas the spec now defines.
- A changed screen: list the affected rules, tasks and code in `inbox.md` as `DOC` entries; existing tasks change only with owner approval.

## 5. Review stop

Report: flows and screens added or changed, rule counts per flow, the decisions recorded, what is still open. Stop; the owner reviews
the flow docs before `cdad:plan` builds tasks from them.
