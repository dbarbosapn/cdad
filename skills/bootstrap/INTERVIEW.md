# Bootstrap interview

Ask in this order, one AskUserQuestion per question, recommended option first. Base every recommendation on what the survey found;
skip what the repo already answers and say so in the final report.

## Product

1. **What is it?** One paragraph: product, platform(s), who it is for. Offer a draft built from the survey (README, store listing,
   package description) for the owner to correct. -> `product/overview.md`.
2. **Principles.** The 2-4 rules that settle trade-offs (offline first, no account for the free tier, no analytics...). -> overview, OQ.
3. **Tiers / editions.** One edition, or free/paid (which areas are paid). -> overview, OQ.
4. **Vocabulary.** The product's own words for its main things, and legacy names in the code that must not spread. Propose the list
   from the survey. -> `glossary.md`, `current-state.md` legacy names.
5. **Languages.** UI/content languages; which is the source; translation rules. -> OQ, conventions.

## Source of truth

6. **Spec module.** Does a client spec exist or will one (mockups, Claude Design canvas, Figma export, screenshots; for a server: an
   API contract or handoff entries from a client)? Default: on for client apps with mockups; on for servers that receive handoffs.
7. **Handoff out.** Does another agent build something this repo depends on (a server, a library) without seeing this repo? Default: on
   when the survey finds a remote API the project owns.
8. **Handoff in.** Will this repo receive entries from a client's agent? Default: on for servers paired with a cdad client.

## Working agreement

9. **Commit policy.** `owner-commits` (agents never stage or commit; the owner's commit is the approval) or `branch-per-task` (agent
   commits on `task/<ID>`, opens a PR if there is a remote; the owner merges). Default: owner-commits for a solo owner, branch-per-task
   for a team.
10. **Verification per task.** Which commands every task runs (from the survey) and whether running the app is per task or only on request.
    Default: tests + build per task; the app only on request.
11. **Dependencies.** Licence constraints (e.g. no copyleft in a closed-source product) and any pre-approved libraries. Default: every new
    dependency asks the owner.
12. **Release state.** Released or not (decides whether data changes need migrations). -> Settings.
13. **Milestone exits.** Use the milestone-exit module (exit review + manual test suite run by the owner)? Default: on.

## First milestone

14. **What does milestone 1 deliver?** Propose from the survey (retrofit: the gaps; new repo: the smallest usable product). This seeds
    `A-01 Plan milestone 1`; the detail comes from `cdad:plan`.
