# Protocol (mandatory)

## 1. Task lifecycle

```
TODO ──agent starts──▶ DOING ──agent finishes──▶ REVIEW ──owner approves──▶ DONE
                         │                          │
                         └──blocked──▶ BLOCKED      └──owner requests changes──▶ DOING
```

| Status | Set by | Meaning |
|--------|--------|---------|
| `TODO` | initial | Not started |
| `DOING` | agent | In progress. **At most one task is DOING at a time.** |
| `REVIEW` | agent | Implemented, checks run, waiting for the owner |
| `DONE` | **owner** (or the agent when the owner says approved / committed / merged) | Reviewed and in the main line. Record the commit hash |
| `BLOCKED` | agent | Cannot proceed; reason and the exact question in `inbox.md` |
| `DROPPED` | owner | Will not be built (say why) |

## 2. Choosing the next task

1. Check the working tree (`git status`). It must hold nothing but your own in-progress task; anything else: **stop and ask**.
2. Open `board.md`. If any task is `DOING` or `REVIEW`: continue it or wait. **Never start a second task.**
3. Otherwise pick the **first `TODO` in board order** whose **Depends** are all `DONE` (a Depends not on the board was archived, so it is
   `DONE`, §12). If the owner named a task, use that one (still check Depends).
4. Depends not `DONE`, or `- **Detail:** pending`: say so and stop.
5. Archive what the owner finished since the last task (§12).

## 3. Task sizing

| Size | Meaning |
|------|---------|
| **S** | up to ~100 changed lines (excluding generated code) |
| **M** | up to ~300 lines |
| **L** | up to ~600 lines. Prefer splitting. |
| **R** | mechanical rename/move: any size, **zero behaviour change**, tests unchanged except names |

A task that outgrows its size while you work: **stop**, split it (`X-NNb`), log the split in `inbox.md` as `SPLIT`, finish only the first part.

## 4. Definition of ready

- Depends are `DONE`; Detail is `done`; you read every **Refs** doc{{SPEC_READY}}.
  <!-- spec module: "...and deviations.md, and opened every screen the task touches (PNG for layout, HTML for exact values)". -->
- The task is unambiguous. If not: write the question in `inbox.md` with options and a recommendation, set the task `BLOCKED`, stop.

## 5. Doing the work

- Do **only** what the task says. Out-of-scope improvements go to `inbox.md` as `IDEA`.
- Follow `docs/agents/recipes.md` and `docs/engineering/conventions.md`.
- Write the tests listed under **Tests** in the same change. Test names cite the rule or decision they prove (`07_R10_...`, `OQ12_...`).
- Behaviour comes from Refs and recorded decisions. A gap is a question for the owner (§9), never a guess.
- Never delete tests to make them pass; never weaken assertions.

## 6. Definition of done (before `REVIEW`)

1. Every **Accept** checkbox is satisfied (tick it in the task block).
2. The verification commands in `README.md` › Settings pass. Say so honestly if you could not run one.
3. Only files listed in **Files** (plus tests) changed; anything else is justified in **Result**.
4. Docs: fill **Result**; update `architecture/current-state.md` when the task closes a gap listed there; update `agents/codebase-map.md`
   when you add or rename modules.
5. `board.md`: status `REVIEW`, **one** change-log row (~200 characters: task, status, test count, owner decisions). `inbox.md`: anything
   you discovered.

## 7. The review stop

After setting `REVIEW`: output the report and **stop**. The next task starts only after the owner marks this one `DONE`, or says
"continue" explicitly (then the next task builds on this one's unreviewed changes; record that in the change log).

```
Task: A-02 <title>        Status: REVIEW
Changed: <N files>, +<a> -<b>   (notable files)
Accept: all ticked | not ticked: <which and why>
Checks: <command> -> PASS (N tests) | ...
Look at: <what the owner should inspect, and how>
Deviations/assumptions: <or "none">
Inbox: <new entries or "none">
Handoff: <entry pasted in full, or "none">
Next up: <next task id>
```

## 8. Editing the plan

- **Only `board.md` holds status.** Never write status inside task blocks.
- A task's spec (Goal/Do/Files/Tests/Accept) changes **only with owner approval**, except a factual fix (wrong path, wrong name): fix it
  and log it in the change log.
- **Result** holds at most ~6 lines: main types/files, surprises, assumptions taken under a standing assumption, files outside **Files**,
  what was checked, test count. The diff holds the rest.
- New tasks go at the end of their slice (or `X-NNb`), with every field; add the board row as `TODO` and log it.
- **Just in time:** a task with `- **Detail:** pending` cannot start. The slice's `X-00` task expands every task of the slice to the full
  format and sets `- **Detail:** done`; the owner reviews the expanded plan before any of it is built.

## 9. Blockers and questions

Write in `inbox.md` (format there): what you tried, the exact question, 2-3 options, your recommendation. Set the task `BLOCKED` and stop.
The owner answers in the inbox or in chat; the answer moves into `product/open-questions.md`{{SPEC_DEVIATIONS}} or the task block, and
the entry is closed.

## 10. Safety rails

- No new dependency outside the pre-approved list (README › Settings): inbox entry and stop.
- A check that fails for a reason unrelated to your change is reported (inbox + report), never hidden.
- External prerequisites (keys, accounts, URLs, console setup) the task needs and does not have: ask the owner with exact steps and
  stop; never stub around them.
{{EXTRA_RAILS}}

## 11. Commits

{{COMMITS}}
<!-- owner-commits:
- Agents never stage, commit, stash, reset or switch branches. Reading git state is fine.
- The owner reviews the working tree and commits; that commit is the approval. The hash goes in the board's Notes.
     branch-per-task:
- Start each task on a new branch `task/<ID>` from the main line; commit only that task's change, message `<ID> <title>`, citing rule/decision ids.
- Push and open a pull request if a remote exists; the PR description is the §7 report.
- The owner merges; the merge is the approval. Never merge your own branch, never rewrite the main line's history. -->

## 12. Archive: finished work leaves the working files

Agents read only what is still open. Finished history goes to `archive/`, which agents **do not read** unless a task's **Refs** point there.

When a task is `DONE` or `DROPPED`:

1. Move its **board row** to `archive/board-done.md` under the same slice heading. When a slice has no rows left, drop its table and add
   the slice to the board's **Finished slices** list.
2. Move its **task block** to `archive/<milestone>-tasks.md` under the same `## Slice` heading (or move a whole slice file once all its
   tasks are finished).
3. Keep the **last 10** change-log rows in `board.md`; move older ones to the top of `archive/changelog.md`.
4. Move **CLOSED** inbox entries to the top of `archive/inbox-closed.md`.

Archiving is mechanical: never change archived text.
