---
name: decide
description: Record an owner decision in a cdad repo - a new OQ-n, a spec deviation, an answered inbox entry. Use when the owner answers a question, picks an option, overrides a mockup or rule, or says "decided", "go with b", "park it".
---

A **decision** is the owner's; your job is to make it durable in exactly one authoritative place and point everything else at it.

## Steps

1. **Pin the decision.** Restate it in one or two sentences, including the option chosen and anything the owner added. If the answer is
   ambiguous between options, ask once (AskUserQuestion) before writing.
2. **Record it** in `docs/product/open-questions.md` › Resolved, under the right area, as the next free `OQ-n`: `**decision** (owner,
   YYYY-MM-DD; from A01-2)`. A decision that only steers how one task is built may live in that task's block instead; say which.
3. **Deviation?** If it overrides the spec (a dropped screen, changed behaviour or copy), add a row to `docs/product/deviations.md`
   citing the `OQ-n`. The screen assets stay untouched.
4. **Propagate.** Update the flow rules, Copy, task blocks and docs that the decision changes, each citing `OQ-n`. A task already in
   `REVIEW` or `DONE` that now contradicts the decision gets an inbox `BUG`/`DOC` entry, not a silent edit.
5. **Close the loop.** The inbox entry gets `Answer (owner, date): ...` and status `CLOSED`; a `BLOCKED` task returns to `TODO` (or
   `DOING` if it was yours). "Park it" moves an `IDEA` to `parked.md` instead.
6. Log it in the board's change log in one line (`A01-2 answered -> OQ-14`).

Done when the decision lives in one place, every doc it changes cites it, and nothing still says the old thing (search for the old
wording).
