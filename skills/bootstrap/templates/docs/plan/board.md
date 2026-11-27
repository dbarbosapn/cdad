# Board

**Single source of truth for task status.** Protocol: [`protocol.md`](protocol.md). Statuses: `TODO` `DOING` `REVIEW` `DONE` `BLOCKED` `DROPPED`.

## Current focus

- **Next task:** {{NEXT}}
- **In progress / awaiting review:** none
- **Owner action needed:** {{OWNER_ACTION}}

## How to read

- Pick the first `TODO` (top to bottom) whose **Depends** are all `DONE`. A Depends not on the board was archived: it is `DONE`.
- "Detail: pending" means the task cannot start until its slice's `X-00` task expands it.
- Update only the **Status** and **Notes** columns; add the commit hash in Notes once the change is in the main line.

## Finished slices

All tasks DONE or DROPPED; rows in [`archive/board-done.md`](archive/board-done.md).

*(none yet)*

## {{MILESTONE}}

| ID | Task | Size | Depends | Status | Notes |
|----|------|------|---------|--------|-------|
| [A-00]({{SLICE_FILE}}) | {{TITLE}} | M | - | TODO |  |

## Change log (last 10; older in [`archive/changelog.md`](archive/changelog.md))

| Date | Entry |
|------|-------|
| {{DATE}} | Plan bootstrapped with cdad. |
