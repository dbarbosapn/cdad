# M{{N}} manual test suite

Run by the owner on {{TARGET}} before the milestone is signed off. Each case states its preconditions, steps and the **exact**
expected result. A failure goes to `inbox.md` as `BUG` with the case id.

## Fixtures

<!-- Test accounts, sample data files, devices, server environment, how to reset to a clean state. -->

## Flow {{NN}}: {{TITLE}}

### {{NN}}-01 {{CASE}} {{RELEASE_BLOCKING}}
- **Pre:** {{PRECONDITIONS}}
- **Steps:**
  1. {{STEP}}
- **Expect:** {{EXPECTED}} <!-- quote the copy, name the screen id -->

## Run log

| Date | Build | Cases run | Failed | Notes |
|------|-------|-----------|--------|-------|
