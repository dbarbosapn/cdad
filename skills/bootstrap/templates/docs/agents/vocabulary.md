# Shared vocabulary

Words and IDs used in requests, docs, commits and reports, so owner and agents mean the same thing. Product terms are in
[`glossary.md`](../product/glossary.md); this page covers **working** vocabulary.

## References

| Form | Meaning | Example |
|------|---------|---------|
| `OQ-20` | An owner decision in `product/open-questions.md` | "per OQ-20" |
| `A-07` | A task (slice A, number 7) | "do A-07" |
| `A07-1` | Inbox entry 1 raised by task A-07 | "answered A07-1: b" |
| *slice* | A group of tasks that ship one coherent piece, in order | "detail slice C" |
| *milestone* | A group of slices with exit criteria | "M1 exit review" |
| *current code* vs *target* | What the repo does now vs what the spec/decisions describe | "target: resume" |
<!-- spec module adds: `8.4` screen, `flow 7`, `07/R10` rule, `X/12` cross-cutting rule, *deviation*. -->

## Phrases and what they imply

| Owner says | Agent does |
|------------|-----------|
| "next task" / "continue" | Protocol §2: the next task, then the review stop |
| "detail slice X" | Expand every pending task of slice X (that is task `X-00`), then stop |
| "approved" / "committed" / "merged" | Mark the REVIEW task `DONE` with its hash, archive |
| "mechanical refactor" | No behaviour change; tests unchanged and green |
| "spike" | Time-boxed exploration; no merge-quality code; report findings and a recommendation |
| "stub it" | Interface + fake/no-op implementation; no real backend work |
| "ask me" | Put the question with a proposed default; wait |
| "park it" | Move the inbox `IDEA` to `parked.md` |
