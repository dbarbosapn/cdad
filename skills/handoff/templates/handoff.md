# Handoff log

Instructions for the **{{RECEIVER}} agent**, which has no access to this repo. Each entry is the only thing it receives for that change,
so every entry must stand alone. This repo's record of the contract stays in {{CONTRACT_DOC}}.

## Rules

- **Every contract change gets an entry in the same change.** No entry = the change is not done.
- **Self-contained:** restate every endpoint, type, error code and convention the entry relies on; never "as before" or "unchanged"
  without the content.
- **No references into this repo:** no file paths, task, rule, screen or decision ids. Plain words about what the client does and shows.
- Newest at the top. `SH-<n>`, never renumbered. Status `OPEN` -> `DONE` (owner confirms the other side shipped it). The header line is
  for the owner; the body is what the receiver reads.

## Entry format

```
### SH-<n> <title> · task X-NN · YYYY-MM-DD · status OPEN|DONE
Context: <what the client now does that needs this, in plain words>
Conventions: <base path, auth, time/size units, error body shape this entry relies on>
API: <full shapes of every endpoint/type touched: method, path, request, responses, error codes>
Do: <numbered steps for the receiver>
Data/config: <ids, env vars, mappings the receiver needs>
Acceptance: <scenarios with exact requests and expected responses>
Notes/risks: <what is unverified, what the client assumes>
```

## Entries
