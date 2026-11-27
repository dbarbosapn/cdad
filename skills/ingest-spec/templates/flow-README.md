# Flow {{NN}}: {{TITLE}}

{{ONE_LINE}} **Tier:** {{TIER}}. Related: {{RELATED_FLOWS}}.

## Screens

Open the PNG to see the screen; the HTML has exact values.

| ID | Screen | Preview | Source |
|----|--------|---------|--------|
| {{NN}}.1 | {{SCREEN}} | [png](screens/{{NN}}-01-{{slug}}.png) | [html](screens/{{NN}}-01-{{slug}}.html) |
<!-- Server flows: replace this table with
## Endpoints
| Endpoint | Purpose | Contract |
|----------|---------|----------|
| `POST /v1/...` | ... | [api.md#...](../../architecture/api.md#...) | -->

## {{SECTION}} ({{NN}}.1)

- **R1** {{RULE}}
<!-- One testable statement per rule. Cite cross-cutting rules (X/n) and decisions (OQ-n) inline.
     Cover structure and controls, every state (empty, loading, error, offline, disabled), each action's result and destination,
     confirmations with counts, edge cases. Rule numbers run through the whole flow and are never reused. -->

## Copy

{{NN}}.1: {{STRING}} · {{STRING}} · `[N] items`.
<!-- Every visible string, verbatim, per screen. Runtime values in [BRACKETS]. -->

## Current code

{{CURRENT}}
<!-- Retrofit: what the code does today for this flow, or "not built". Kept true by the tasks that change it. -->
