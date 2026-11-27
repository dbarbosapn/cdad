# Plan

This folder is a **living instruction set**. Agents execute it task by task and update it as they go. It is the only place that says
*what to do next*; the product (what to build) is in `docs/product/`{{SPEC_DIRS}}.

## How to use this folder

1. Read [`protocol.md`](protocol.md). **It is mandatory.**
2. Open [`board.md`](board.md): the **only** place task status lives. Pick the next task (protocol §2).
3. Open the task's block (linked from the board), read it and every doc in its **Refs**.
4. Do exactly that task. Update the board, the task's **Result** and [`inbox.md`](inbox.md). **Stop** (protocol §7).

| File | Purpose |
|------|---------|
| [`protocol.md`](protocol.md) | Task lifecycle, ready/done, the review stop, update rules |
| [`board.md`](board.md) | Status of every task + "Current focus" |
| [`inbox.md`](inbox.md) | Discovered work, assumptions, blockers, questions for the owner |
| [`parked.md`](parked.md) | Ideas the owner parked for later |
| [`archive/`](archive/README.md) | Finished work. **Not read** unless a task's Refs point there |
<!-- Milestone files (m1-*.md or m1-*/ folders) and module files (handoff.md, handoff-in.md) are added to this table as they appear. -->

## Settings

Owner choices that shape every task. Agents read them; only the owner changes them (record the change in the board's change log).

| Setting | Value |
|---------|-------|
| Commit policy | {{COMMIT_POLICY}} <!-- owner-commits: agents never stage or commit; the owner reviews the working tree and commits. branch-per-task: the agent commits the task on branch `task/<ID>` (and opens a PR if a remote exists); the owner merges. --> |
| Verification | {{VERIFY}} <!-- the commands every task runs, e.g. "unit tests + build"; running the app only when the owner asks --> |
| Modules | {{MODULES}} <!-- spec (client spec in docs/flows), handoff-out (docs/plan/handoff.md), handoff-in (docs/plan/handoff-in.md), milestone-exit --> |
| Pre-approved dependencies | {{DEPS}} <!-- anything else: inbox entry + stop --> |
| Release state | {{RELEASE}} <!-- e.g. "not released: no data migrations yet" --> |

## Standing assumptions

Smaller defaults the owner set; each line says who and when.

1. {{ASSUMPTION}}

## Milestones

| Milestone | Slices | Exit criteria |
|-----------|--------|---------------|
| {{M1}} | {{SLICES}} | {{EXIT}} |

Slice order within a milestone is the table order unless a task lists other **Depends**.

## Conventions in this plan

- **Task IDs** `A-01`: slice letter + number. Never renumber; append the next free number, or `A-05b` to insert after `A-05`; log the
  insertion in the board's change log.
- **One task = one reviewable change**, sized per protocol §3.
- **Refs** point to the docs that define the behaviour. If a Ref and the task text disagree, the more authoritative doc wins
  (`docs/README.md` rule of thumb) and the disagreement goes to the inbox.
- **Detail just in time:** tasks of later slices hold a title and `- **Detail:** pending` until the `X-00` "detail slice X" task
  expands them (protocol §8).
