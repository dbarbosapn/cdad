---
name: plan
description: Plan work on a cdad board - break a milestone into slices and tasks, detail a slice just in time, add, split or insert a task. Use for "plan milestone N", "detail slice X", a pending task that needs expanding, or new work found mid-task.
---

The plan turns the spec into **tasks**: each one a single reviewable change, small enough to review in one sitting, with everything an
agent needs to do it without asking. Read `docs/plan/README.md` and `docs/plan/protocol.md` first; their conventions bind here.

## Branches

| Request | Do |
|---------|----|
| Plan a milestone | **Outline**, then **Detail** the first slice |
| "Detail slice X" / an `X-00` task | **Detail** that slice |
| New work, a split, an insertion | **Add a task** |

### Outline (milestone)

1. Collect the scope: the milestone's goal in `plan/README.md`, the flows and rules it covers, the gaps in
   `architecture/current-state.md`, open inbox `IDEA`/`BUG`s the owner promoted.
2. Cut it into **slices** in dependency order: foundations first (renames, data, shared components), then one slice per area or flow
   group, then hardening and release work; with the milestone-exit module, end with the exit-review and manual-test slices.
3. Each slice gets a letter (next free), a goal line and its task **titles** with sizes and Depends; every task except the first
   slice's is `- **Detail:** pending`, and each later slice starts with `X-00 Detail slice X`.
4. Write the milestone file `docs/plan/m<N>-<slug>.md` (or a folder with one file per slice when large), add the milestone to the
   README table with exit criteria, and add every task to `board.md`.

Done when every rule in scope and every gap in `current-state.md` for this milestone is owned by exactly one task (list any left out,
with why, in the report).

### Detail (slice)

Expand every task of the slice to the block in [`TASK.md`](TASK.md) and set `- **Detail:** done`. Work from the code as it is now:
name the real files, types and functions to change; check that Refs exist; open the screens the task touches. Size each task honestly;
split anything over L. External prerequisites a task needs (keys, accounts, URLs) are listed in its Depends as `P-n` with exact setup
steps for the owner.

Done when an agent could execute each task from its block and Refs alone, with every Accept item checkable.

### Add a task

Next free number at the end of its slice, or `X-NNb` right after the task it splits from. Full block, board row `TODO`, one change-log
line. Changing an existing task's Goal/Do/Files/Tests/Accept needs the owner's approval (protocol §8).

## Review stop

Planning is a task: set it `REVIEW`, report the slices and tasks created (ids, titles, sizes) and anything left out, and stop. The owner
reviews the plan before any of it is built.
