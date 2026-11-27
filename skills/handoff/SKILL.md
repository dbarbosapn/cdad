---
name: handoff
description: Write a self-contained handoff entry for another agent that cannot see this repo (e.g. the server agent), or mark one shipped. Use when a task changes a contract another repo builds against - an endpoint, field, error code, or rule that side must keep.
---

The receiving agent sees **only the entry** the owner pastes to it: not this repo, its contract file, flows, tasks or screens. An entry
is complete when that agent can build and test the change from it alone.

## Steps

1. **First use:** create `docs/plan/handoff.md` from [`templates/handoff.md`](templates/handoff.md), turn handoff-out on in
   `docs/plan/README.md` › Settings, and add the protocol rule "a contract change gets a handoff entry in the same change".
2. **Update this side's record first:** the contract doc (e.g. `docs/architecture/api.md`) is this repo's source of truth for the
   contract; change it, then write the entry from it.
3. **Write the entry** at the top, next free `SH-n`, status `OPEN`, every section of the format filled. Self-contained means:
   - every endpoint, type, error code and convention it relies on is **restated in full** (base path, auth, units, error body), even if
     an earlier entry said it;
   - behaviour is described in plain words ("the Account screen shows `Plan ends <date>` with a Resume button"), never by this repo's
     ids, paths, task or rule numbers, screen numbers or decision ids;
   - Acceptance gives concrete scenarios with exact requests and expected responses;
   - Notes/risks says what this side assumed and has not verified.
4. **Hand it over:** paste the entry in full in the task report's `Handoff:` line so the owner can pass it on as is. Client code that
   needs an `OPEN` entry is built against fakes; its task notes name the entry.
5. **Shipped:** when the owner says the other side shipped it, set the entry `DONE`.

Done when someone with no access to this repo could implement and test the change from the entry alone: reread it as that agent and
fill every gap you find.
