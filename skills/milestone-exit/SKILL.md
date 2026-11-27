---
name: milestone-exit
description: Close a cdad milestone - rule-by-rule exit review against the spec, then a manual test suite the owner runs before sign-off.
disable-model-invocation: true
---

A milestone ends with two board tasks, each with its own review stop: the **exit review** (you, against the code) and the **manual
test suite** (written by you, run by the owner on the real product). If they are not on the board yet, add them to the milestone's
last slice with `cdad:plan` (`X-NN Exit review`, then `X-NN Manual test suite`, depending on it) and stop for the owner's go-ahead.

## Exit review

From [`templates/exit-review.md`](templates/exit-review.md) into `docs/plan/m<N>-exit-review.md`.

1. **Baseline:** record the commit and run every verification command (plus the release build if one exists); results go at the top.
2. **Rule table:** every rule of every flow in the milestone (or every exit criterion, for a repo without the spec module), one row
   each: where it is implemented (file, test) and the gap, if any. Evidence comes from task Results (archive) and is **spot-checked in
   code and test names**: a claim you could not check says so.
3. **Sweeps:** search for dropped features that came back (`deviations.md`), literals where tokens are required, leftover debug code,
   legacy names, permissions/config that changed, stale docs (statements in `docs/` the code no longer matches).
4. **Fixes:** each gap becomes a `FIX-n` line in the review with a recommendation (fix now as a task, accept, or defer); the owner decides
   (`cdad:decide`), and accepted fixes become tasks via `cdad:plan`.
5. Refresh `architecture/current-state.md` to the milestone's end state.

Done when every rule in scope has a row, every row has evidence or an explicit "not verified", and every gap has a FIX line.

## Manual test suite

From [`templates/manual-tests.md`](templates/manual-tests.md) into `docs/plan/m<N>-manual-tests.md`: scenarios the owner runs on a real
device or deployment, covering what unit tests cannot (gestures, layout on real screens, store/billing, multi-device and multi-user,
network loss, upgrades). Each case: id, preconditions and fixtures, numbered steps, the exact expected result (quoted copy, screen ids).
Group by flow; mark the cases the release depends on. Include a run log table the owner fills (date, build, pass/fail, notes);
failures become inbox `BUG`s and fix tasks.

The milestone is exit-ready when the review's FIX lines are resolved and the owner's run log shows the suite passing.
