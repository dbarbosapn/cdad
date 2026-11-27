# AGENTS: cdad

This repo is a Claude Code plugin. `skills/<name>/SKILL.md` drives the method; `skills/<name>/templates/` holds the files that skill
writes into a user's repo. The method itself is described in `README.md`.

- **Templates are the method.** A rule that a user's agents must follow lives in a template (usually `bootstrap/templates/docs/plan/protocol.md`);
  skills point at it instead of restating it. Change a rule in one place.
- Each module skill owns its templates and creates its files on first use; `bootstrap` only records which modules are on.
- Placeholders are `{{UPPER_SNAKE}}`; an HTML comment next to one explains it or names a variant. `bootstrap` must be able to fill or
  delete every one.
- Examples use invented products. Nothing from a real client project goes in here.
- Write skills by the `writing-for-agents` guidance: front-loaded descriptions, one trigger per branch, steps that end on a checkable
  "Done when", reference disclosed into sibling files.
- Bump `version` in `.claude-plugin/plugin.json` and add a `CHANGELOG.md` entry for every release.
