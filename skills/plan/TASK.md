# Task block

The full format of a detailed task. Slice files start with the slice goal and slice-wide rules, then one block per task, separated
by `---`.

```markdown
## Slice C: <name>

Goal: <what the slice delivers, in user terms>. Rules for every task in this slice: <deviations, decisions, guards that apply>.

---

### C-01 <title>
- **Depends:** B-16, P-2
- **Size:** S | M | L | R
- **Detail:** done
- **Refs:** flow 2 (R12-R16), X/4, OQ-13, `architecture/data-model.md`, screens 2.4-2.5
- **Goal:** <one sentence: the behaviour that exists after this task>
- **Do:**
  1. <concrete step naming real files/types; include a type sketch when the shape matters>
  2. ...
- **Files:** `path/to/file.ext`, `path/to/other.ext`, tests
- **Tests:** <the test class and the cases, citing rule ids>
- **Accept:** [ ] <checkable outcome> [ ] <checkable outcome> [ ] checks green
- **Verify:** <commands, or "as README › Settings">
- **Result:** <filled by the agent at the end: max ~6 lines>
```

## Writing good blocks

- **Goal** is behaviour, not activity ("Import skips duplicates and reports them", not "work on import").
- **Do** names the real code. An agent should not need to explore to find where to start.
- **Files** is the expected blast radius; the agent justifies anything outside it.
- **Tests** prove the rules in **Refs**: one or more cases per rule, named after it.
- **Accept** items are observable and binary. "Looks right" is not an Accept item; "the `CartEmpty` preview matches screen 3.2" is.
- A UI task lists the screens to compare in Refs and asks for a preview/story/screenshot the owner can open.
- A task that changes a contract another repo depends on includes "handoff entry written (`cdad:handoff`)" in Accept.
