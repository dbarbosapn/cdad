# Receiving a handoff entry

A client's agent wrote a self-contained entry (`SH-n`) for this repo, and the owner pasted it. The entry is the client's request;
this repo decides how to build it.

1. **Log it.** On first use create `docs/plan/handoff-in.md` from [`templates/handoff-in.md`](templates/handoff-in.md) and turn
   handoff-in on in Settings. Paste the entry **verbatim** at the top with status `RECEIVED`; it is never edited afterwards.
2. **Fold into the spec.** Update the contract (`docs/architecture/api.md` or the OpenAPI file) and the flow(s) it touches
   ([`API-CONTRACT.md`](API-CONTRACT.md)); new rules cite the entry (`SH-n`).
3. **Check it.** Conflicts with existing rules, missing error cases, data the server does not have: each becomes a question for the
   owner (one per AskUserQuestion call). Something only the client side can answer goes to `inbox.md` as a `QUESTION` the owner relays.
4. **Tasks.** Add tasks for the work with `cdad:plan` (each task cites `SH-n` in Refs and copies the entry's **Acceptance** scenarios into
   its Accept list). Set the entry `PLANNED` with the task ids.
5. When the owner marks those tasks `DONE`, `cdad:accept` sets the entry `SHIPPED`; the owner tells the client side.

Stop after step 4 for the owner's review.
