# M{{N}} exit review

Date: {{DATE}}. Baseline commit `{{HASH}}`. Method: each rule of the milestone's flows checked against the task Results, then spot-checked
in code and test names. **Not re-verified on a device** unless a row says so.

Checks: `{{COMMAND}}` -> {{RESULT}}

## 1. Rule table

| Flow | Rule | Implemented (file / test) | Gap |
|------|------|---------------------------|-----|
| {{FLOW}} | {{RULE}} | {{EVIDENCE}} | none |

## 2. Sweeps

| Sweep | Result |
|-------|--------|
| Dropped features (deviations) | |
| Literals instead of tokens / resources | |
| Debug code, logging, test keys in release config | |
| Legacy names | |
| Permissions, config, manifest changes | |
| Stale docs | |

## 3. Fixes

| ID | Gap | Recommendation | Owner decision |
|----|-----|----------------|----------------|
| FIX-1 | | fix now / accept / defer | |

## 4. Not verified

<!-- What this review could not check, and how the manual suite covers it. -->
