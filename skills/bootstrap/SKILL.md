---
name: bootstrap
description: Set up client-driven agentic development (cdad) in a repo, new or existing - docs, plan, protocol, agent pack, first decisions.
disable-model-invocation: true
---

Set up the cdad method in the current repo: the owner decides, the spec is the source of truth, and agents work a board one
reviewable task at a time. You produce the project's docs from the templates in [`templates/`](templates/), filled with facts you
dig up and decisions the owner makes. Facts are yours to find; decisions are the owner's.

## 1. Survey

Read the repo before asking anything (dispatch an Explore subagent for a large codebase). Done when you can fill every one of these:

- **Repo state:** empty, or existing code (this is a **retrofit**). Existing docs, `AGENTS.md` / `CLAUDE.md`, and whether `docs/` is taken.
- **Stack and commands:** language, frameworks, how to build, test and lint; any command that needs a flag or hangs (`--help`, CI config,
  scripts are the source).
- **Layout:** modules/packages and what each holds (feeds `codebase-map.md`).
- **Tests:** what exists, where, how they are named and faked.
- **Retrofit only:** working areas and their state, legacy names that differ from the product's words, obvious gaps.
- **Spec material:** mockups, design links, an API contract (OpenAPI, a contract doc), or handoff notes from another agent.

Existing docs are kept. Where a template would overwrite a file, merge into it or put cdad's file beside it and say so.

## 2. Interview

Put the owner's decisions to them **one question per AskUserQuestion call**, recommended option first, each one framed by what the
survey found. The questions and their defaults are in [`INTERVIEW.md`](INTERVIEW.md). Skip a question the survey already answered; ask
the next one the answers so far unlock. Done when every question in `INTERVIEW.md` is answered or explicitly skipped by the owner.

Every product answer becomes an `OQ-n` (owner, date) in `docs/product/open-questions.md`; settings go to `docs/plan/README.md` › Settings.

## 3. Scaffold

Copy `templates/` into the repo (`AGENTS.md` at the root, the rest under `docs/`) and fill every `{{PLACEHOLDER}}` from the survey and
the interview. Each HTML comment in a template explains its placeholder or names a variant: keep the chosen variant's text, delete the
comment. Add a `CLAUDE.md` containing `@AGENTS.md` when the repo has none.

- **Commit policy** decides protocol §11: keep the chosen variant.
- **Modules:** list the enabled ones in Settings. The module skills create their own files on first use: `cdad:ingest-spec` (spec,
  handoff-in), `cdad:handoff` (handoff-out), `cdad:milestone-exit`. With the spec module on, use the template comments that say
  "spec module" for the authority order and reading rows.
- **Module placeholders:** with the spec module off, every `{{SPEC_*}}` is empty. With it on: `SPEC_DIRS` = ` and docs/flows/`;
  `SPEC_READY` = the text in its comment; `SPEC_DEVIATIONS` = `, product/deviations.md`; `SPEC_ROW` = `, then deviations.md, then
  the screens (PNG for layout, HTML for exact values)`. `{{EXTRA_RAILS}}` holds project rails from the interview (release state,
  architecture guards such as "domain code has no framework imports"), or nothing.
- **Retrofit:** fill `architecture/current-state.md` with one row per area the survey found (state today, gap to target) and the
  legacy-names table. The target column may say "spec pending" until `cdad:ingest-spec` runs.

Done when no `{{` remains in the scaffolded files (search for it) and every link in `docs/README.md` resolves.

## 4. Seed the plan

Put the first tasks on the board, with blocks in `docs/plan/m1-<slug>.md` (format: the `cdad:plan` skill):

- Spec module on and no spec ingested yet: `A-00 Ingest the client spec` (run `cdad:ingest-spec`).
- Then `A-01 Plan milestone 1` (run `cdad:plan`), depending on A-00 if it exists.

Set **Current focus** to the first task. Record the bootstrap in the change log.

## 5. Review stop

Report what was created, which questions became which `OQ-n`, which settings were chosen, and what the owner should read first
(`docs/agents/README.md`, `docs/plan/README.md`). Commit only if the commit policy is `branch-per-task` (branch `task/bootstrap`).
**Stop**: the owner reviews the docs before any task starts.
