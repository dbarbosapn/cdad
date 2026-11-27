# API contract as the spec (servers)

For a server, the client spec is the contract its clients rely on. Flows group **endpoints by the client journey** they serve (sign
in, sync, sharing), not by resource, so each flow reads as "what the client needs to happen".

1. **Source.** An OpenAPI file, a contract doc, or the accumulated handoff entries ([`HANDOFF-IN.md`](HANDOFF-IN.md)). Keep the contract
   itself in `docs/architecture/api.md` (or the OpenAPI file); flows cite it, never restate it in full.
2. **Flow README** from `templates/flow-README.md`, with the **Endpoints** table in place of Screens. Rules cover, per endpoint:
   request validation, every response and error code and when it happens, authorisation (who may call it), side effects (what other
   data changes, what other clients see), limits and quotas, idempotency and ordering, and time/size units.
3. **Copy** holds the exact error codes and any user-visible text the server returns.
4. Gaps (a status code nobody specified, an unhandled race) follow step 3 of the skill: one question per call, `cdad:decide` records it.

Then continue with steps 4-5 of the skill.
