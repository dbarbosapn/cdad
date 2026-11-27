# cdad: client-driven agentic development

A Claude Code plugin for building software with coding agents the way a good agency works with a client: **the client's spec is
the source of truth, the owner makes every decision, and agents work a written plan one reviewable task at a time.**

It came out of building a real mobile app almost entirely with agents. What made that work was not clever prompting but a
handful of plain-Markdown documents and one strict loop. This plugin packages that method.

## The method

**1. The spec comes from the client's side.** For an app, that's the mockups. Every screen is filed into a *flow* (`docs/flows/03-checkout/`) whose README holds numbered, testable rules (`03/R10`), the exact copy, and the screens themselves. For a server, the spec is the API contract its clients rely on, grouped by client journey.

**2. There's a strict order of authority, and nothing is invented.** The spec beats the flow doc, which beats the code. The one
exception is `deviations.md`, where the owner overrides the spec. Every decision is an `OQ-n` in one file. Any behaviour an agent can't find in the spec or the decisions becomes a question to the owner, and the answer is recorded before anything is built.

**3. The plan is an instruction set.** Work is organised as milestones, then slices, then tasks. Each task is a single reviewable change with Refs, Do, Files, Tests and Accept. The board is the only place status lives. The inbox collects what agents discover, and finished work moves to an archive that agents don't read. Later slices are detailed *just in time*, once the code they build on exists.

**4. The protocol has a review stop.** Agents follow definitions of ready and done, do one task, report in a fixed format and **stop**. The next task starts only after the owner approves. Agents either never commit (the owner's commit is the approval) or commit each task on its own branch for the owner to merge.

**5. Agents get a context pack.** A three-minute brief, a code map, recipes, shared vocabulary and pitfalls, so a fresh agent can start a task without exploring the whole repo.

**6. Handoffs connect repos.** When an agent in one repo (the app) needs work from an agent that can't see it (the server), it writes a self-contained entry: full API shapes, conventions, steps and acceptance scenarios. The owner pastes it across. The receiving repo files it as spec and plans tasks from it.

**7. Milestones end with an exit.** That means a rule-by-rule exit review against the code, plus a manual test suite that the owner runs on the real product.

Items 2-5 are the **core**, and they suit any project, servers included. The client spec (1) and handoffs (6) are **modules** you switch on. The milestone exit (7) is optional.

The documents are plain Markdown and work with any agent that reads `AGENTS.md`. The skills in this plugin are what drive the method from Claude Code.

## Skills

| Skill | When |
|-------|------|
| `/cdad:bootstrap` | Once per repo, new or existing. It surveys the code, interviews you one decision at a time, and scaffolds `AGENTS.md`, `docs/` and the first board tasks. On an existing codebase it writes a current-state gap analysis. |
| `cdad:ingest-spec` | You bring mockups (Claude Design canvas, Figma export, screenshots, HTML), an API contract, a changed design, or a handoff entry from a client. |
| `cdad:decide` | You answer a question or override the spec. It records an `OQ-n` or deviation and updates everything that depends on it. |
| `cdad:plan` | "Plan milestone 2", "detail slice C", or a new or split task. |
| `cdad:next-task` | "Next task" / "do C-04". It does one task by the protocol, then the review stop. |
| `cdad:accept` | "Approved" / "committed" / "merged". It marks the task DONE with its hash and archives finished work. |
| `cdad:handoff` | A task changes a contract another repo builds against. |
| `/cdad:milestone-exit` | Closing a milestone: the exit review and the manual test suite. |

`bootstrap` and `milestone-exit` only run when you type them. The others also trigger on their own from what you say.

## A typical loop

```
/cdad:bootstrap                       -> docs scaffolded, decisions recorded, board seeded   (review)
"here's the Claude Design canvas"     -> cdad:ingest-spec: flows, rules, copy, questions     (review)
"plan milestone 1"                    -> cdad:plan: slices A-F, slice A detailed             (review)
"next task"                           -> cdad:next-task: A-01 built, tested, reported        (review)
"committed"                           -> cdad:accept: A-01 DONE, archived
"next task" ... "detail slice B" ...
/cdad:milestone-exit                  -> exit review, manual test suite                      (review)
```

Every arrow ends at a **review stop**: you read the change, then decide.

## Install

From GitHub:

```
/plugin marketplace add dbarbosapn/cdad
/plugin install cdad@cdad
```

From a clone, for example to pin a version or try local changes:

```
git clone https://github.com/dbarbosapn/cdad.git ~/cdad
```

```
/plugin marketplace add ~/cdad
/plugin install cdad@cdad
```

Run `/plugin marketplace update cdad` after a `git pull` to pick up changes. To try a clone in one session without installing it,
start Claude Code with `claude --plugin-dir ~/cdad`.

## What a cdad repo looks like

```
AGENTS.md                 short: source of truth, commands, facts, how to work
docs/
  README.md               reading order, authority order, ID conventions
  product/                overview, glossary, open-questions (OQ-n)
                          [spec] deviations, behaviour-rules (X/n)
  flows/NN-slug/          [spec] README (rules NN/Rn, copy) + screens/
  plan/                   README (settings, milestones), protocol, board, inbox,
                          parked, archive/, m1-*.md, [handoff] handoff.md / handoff-in.md
  agents/                 context pack: brief, codebase-map, recipes, vocabulary, pitfalls
  architecture/           overview, current-state (code vs target), decisions
  engineering/            build-and-test, conventions
```

## Licence

MIT. See [LICENSE](LICENSE).
