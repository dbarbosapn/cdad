---
name: accept
description: Close a reviewed cdad task - mark it DONE with its commit hash and archive finished work. Use when the owner says a task is approved, committed, merged, or "done", or asks to clean up the board.
---

The owner approved a task in `REVIEW`. You make that permanent on the board and move finished history out of the live plan, so
agents only read what is still open.

1. **Confirm it landed.** `owner-commits`: the working tree is clean and `git log` shows the commit; take its short hash. `branch-per-task`:
   the PR is merged; take the merge hash. If the change is not in the main line yet, say so and stop.
2. **Mark it.** Board row `DONE`, hash in Notes, one change-log line. Clear it from **Current focus** and set the next task.
3. **Archive** (protocol §12), mechanically, never changing the moved text:
   - the task's board row to `archive/board-done.md`; an emptied slice table becomes a line in **Finished slices**;
   - the task block to `archive/<milestone>-tasks.md` (or the whole slice file once every task in it is finished);
   - change-log rows beyond the last 10 to the top of `archive/changelog.md`;
   - CLOSED inbox entries to the top of `archive/inbox-closed.md`.
4. **Linked entries.** Outgoing handoff entries the owner confirms shipped: status `DONE`. Incoming entries whose tasks are now all `DONE`:
   `SHIPPED`, and remind the owner to tell the client side.
5. Report the hash, what was archived and the next task in one short block. Start the next task only if the owner asked for it.
