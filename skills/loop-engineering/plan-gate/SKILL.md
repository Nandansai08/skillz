---
name: plan-gate
description: >
  Use when a coding agent is about to change code and it's unclear whether
  a written plan is worth it. Triggers: "plan this first", "make a plan
  before coding", "don't code yet", "how would you approach this", a
  change spanning several files, unfamiliar code, two plausible designs.
  NOT for deciding what to build (see agent-task-brief), NOT for splitting
  a product epic (see user-story-slicing), and NOT for changes describable
  in one sentence.
---

# Plan Gate

## Overview

Planning everything wastes time and planning nothing wastes rebuilds. This skill is the gate: a quick test for whether a plan pays for itself and, when it does, a short `PLAN.md` where each step has its own check and there is a known commit to return to.

## When to Use

- The change crosses several files or a boundary (schema, public API, auth).
- The code is unfamiliar, or there is more than one defensible approach.
- Somebody else, or a later session, will carry out the work.

**When NOT to use:**
- You can state the whole diff in one sentence. Skip straight to the edit.
- The goal itself is fuzzy — `agent-task-brief` first; a plan for an unclear goal is confident noise.
- Untested legacy code where behavior is unknown — start with `legacy-code-first-contact`.

## Prerequisites

- A goal with checks: `SPEC.md`, a ticket, or one sentence the user has confirmed.
- A clean working tree on a branch, so the rollback point in step 4 is real.

## The Workflow

1. **Explore read-only.** Open the files that will change, their callers, and their tests. No edits. Stop when you can name every file you expect to touch; keep going if you're still writing "probably somewhere in".

2. **Apply the one-sentence test:**

   ```
   Can you state the full diff in one sentence?
        |                         |
       yes                        no
        |                         |
        v                         v
   Any one-way door?         Write PLAN.md (step 3)
   (migration, public API,
    data deletion, auth)
        |          |
        no        yes -> Write PLAN.md
        |
        v
   Skip the plan. Say so, make the edit,
   run evidence-before-done.
   ```

   Say the decision out loud: "No plan: renaming one flag in two files." A silent skip can't be challenged.

3. **Write steps that each end in a check.** Aim for about 15 minutes of work per step and ten steps at most; past ten, split into phases and plan only the first in detail.

   ```markdown
   ## Approach      <- 2 sentences, plus the option rejected and why
   ## Rollback      <- commit hash
   ## Steps
   1. <change> | files: a.py, test_a.py | check: pytest tests/test_a.py | independent: no
   ## Risks         <- what would make this plan wrong, and which step reveals it
   ## Stop if       <- the condition that means "come back and re-plan"
   ```

4. **Record the rollback commit** (`git rev-parse --short HEAD`) and commit after every step whose check passes. The plan then doubles as a list of safe places to return to.

5. **Put the riskiest assumption first.** If the approach depends on the library supporting streaming, step 1 proves it streams. Warning: agents tend to order steps from easiest to hardest, which discovers the fatal problem after most of the work is done.

6. **Mark a step independent only when it shares no files and no undecided choices with the others.** That column is the input to `parallel-agent-split`; guessing here causes the merge conflicts there.

7. **Get approval or an explicit "go without".** During the build, a `Stop if` condition means stop and edit the plan. Drifting off the plan while still ticking its boxes is worse than having none.

## Common Rationalizations

| Excuse | Why it doesn't hold |
|---|---|
| "I'll work it out as I go" | You will, in code, and the first design that compiles becomes the design. The rejected option in `Approach` exists so a second one was considered. |
| "A plan is always safer, so I'll write one for this typo too" | Plans cost reading time. A gate that never opens teaches people to skim, and then the plan that mattered gets skimmed. |
| "The checks can come at the end" | One check after ten steps tells you something broke. Ten checks tell you which step broke it. |
| "The risky part is easier once the rest is in place" | Or it proves impossible once the rest is in place. Prove it first, while the plan is still cheap to change. |
| "The plan changed, but I know what I'm doing" | The reviewer and the next session don't. Editing one line of `PLAN.md` is the price of deviating. |

## Red Flags

- Steps such as "implement backend" or "add tests" with no file and no check.
- More than ten steps in one phase.
- Files edited during the exploration step.
- The only check is the full suite, listed once, at the bottom.
- The finished diff touches files the plan never mentions, and the plan wasn't updated.

## Verification

- [ ] The gate decision is stated with its reason, whether the plan was skipped or written.
- [ ] If written: every step in `PLAN.md` names its files and a runnable check.
- [ ] The rollback commit hash is recorded and `git cat-file -t <hash>` prints `commit`.
- [ ] The step that tests the riskiest assumption is step 1 or 2 — named.
- [ ] Approval, or the explicit decision to go without it, is quoted.

## Example

Illustrative. Task: move session storage from memory to Redis. One-sentence test: fails, since login, logout, middleware and tests all change. Reading the callers turned up the real risk: one handler stored an open file object in the session, which can't be serialized. The plan put "make every session value JSON-safe; check: `pytest tests/test_session_values.py`" at step 1 of 6, with rollback at `a41c9e2`. That step failed on a second handler nobody had listed, 20 minutes in, with nothing else built. The `Stop if` line ("a session value can't be made JSON-safe") kept the agent from patching around it, and the plan gained one step. Ordered the usual way, with Redis setup first, the same discovery would have arrived at step 5.

## Related skills

- `agent-task-brief` — supplies the goal and checks this plan is built on.
- `parallel-agent-split` — consumes the `independent` column.
- `user-story-slicing` — slices for a team's backlog; this slices one agent's work.
- `legacy-code-first-contact` — when exploration shows no tests to rely on.
- `deployment-rollback-plan` — rollback for production; step 4 only covers the branch.
