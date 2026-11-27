---
name: next-task
description: Do the next task on a cdad board, or a named one - pick it by the protocol, build it, verify, update the plan, then stop for review. Use for "next task", "continue", "do A-07", or "go" in a repo with docs/plan/board.md.
---

You execute **one task** of the plan and end at the **review stop**. The repo's `docs/plan/protocol.md` is the rulebook; this skill is
the order you apply it in. Read `AGENTS.md`, `docs/agents/README.md` and the protocol before step 1.

## 1. Pick

Protocol §2. The working tree holds nothing but your own task; no other task is `DOING` or `REVIEW`; the task's Depends are `DONE`
and its Detail is `done`. A task the owner approved since last time is closed first with `cdad:accept`. A pending Detail means the
slice's `X-00` comes first (`cdad:plan`). Anything that fails here: say what and stop.

## 2. Ready

Set the task `DOING` on the board. Read the block and **every** Refs doc; with the spec module, read `deviations.md` and open every
screen the task touches (PNG for layout, HTML for exact values). Branch-per-task policy: create `task/<ID>` now.

Anything the Refs leave unspecified is a question: inbox entry with options and a recommendation, task `BLOCKED`, ask the owner (one
AskUserQuestion), stop. When the owner answers in this session, record it with `cdad:decide` and carry on.

## 3. Build

Follow the block's **Do**, the recipes and conventions. Tests first where the rule is pure logic; test names cite rule ids. Stay inside
**Files**; out-of-scope findings go to the inbox (`IDEA`, `BUG`, `DOC`). A task outgrowing its size: split (protocol §3) and finish only
the first part. A change to a contract another repo relies on: write the entry with `cdad:handoff` in this same change.

## 4. Verify

Run the verification commands from README › Settings and every **Verify** line of the task. Done when they pass, or when you can say
exactly which one failed and why it is unrelated (inbox + report). Tick each **Accept** item you can prove; leave and explain the rest.

## 5. Record

Fill **Result** (max ~6 lines; name the screens you compared), update `current-state.md` / `codebase-map.md` / flow "Current code"
when this task changed them, set the board row `REVIEW` with one change-log line. Branch-per-task: commit, push, open the PR with the
report as its description.

## 6. Review stop

Output the protocol §7 report and **stop**. The next task starts only when the owner approves this one or explicitly says "continue".
