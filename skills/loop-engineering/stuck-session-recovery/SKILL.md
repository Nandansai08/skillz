---
name: stuck-session-recovery
description: >
  Use when the current coding session is going in circles: the same error
  twice, three failed fixes, or edits undoing each other. Triggers:
  "you're going in circles", "still broken", "that didn't work either",
  "try again", "we've been at this for an hour", "start over". NOT for
  diagnosing an agent you built from its traces (see
  tool-use-loop-debugging), and NOT for a first failure with an obvious
  cause (just fix it).
---

# Stuck Session Recovery

## Overview

By the third failed fix, the session's context is mostly wrong theories, and the next attempt is drawn from them. More effort in the same place rarely helps. This skill stops the edits, saves what was learned, returns to known-good code, and restarts from a failing test instead of a hunch.

## When to Use

- The same error appears after two different fixes.
- Three attempts have failed, whether or not the errors match.
- Fix B reverts fix A, or the diff grows while no check turns green.
- The user says any version of "still broken" for the second time.

**When NOT to use:**
- First failure, clear message, obvious line: fix it.
- You're debugging an agent product's behavior from recorded runs — `tool-use-loop-debugging`.
- The work is fine and the session is just ending — `session-handoff`.

## Prerequisites

- Git history with at least one commit where the relevant checks passed. If there is none, finding or creating one is the first job.
- Permission to discard uncommitted edits, or somewhere to park them (step 3 parks them).

## The Workflow

1. **Stop editing and say so.** "Three attempts failed; I'm stopping to work out why." Announcing it matters, because the pull toward one more quick try is the problem being treated.

2. **Write `HANDOFF.md` while the evidence is still in view:**

   ```markdown
   ## Goal           <- what working looks like, as a check
   ## Exact failure  <- command and output, verbatim, not summarized
   ## Tried          <- change -> result -> what that rules out
   ## Known          <- facts confirmed by running something
   ## Suspected      <- ranked guesses, each with a test that would refute it
   ```

   Keep `Known` and `Suspected` apart. Warning: most stuck sessions contain one belief everybody treats as known and nobody ever checked. Moving it to `Suspected` is often the whole breakthrough.

3. **Park the failed work and return to green:**

   ```bash
   git switch -c stuck/session-cache && git add -A && git commit -m "wip: failed attempts"
   git switch -                       # back to the working branch
   git log --oneline -10              # find the last commit that passed
   ```

   Rerun the check there to confirm it's really green. If the last passing commit is several commits back, branch from it; don't rewrite shared history. Check `git status` before `add -A` so secrets and build output don't get committed.

4. **Reproduce the failure in the smallest form that still fails,** ideally one test. If you can't reproduce it, that is the finding: the problem depends on something you haven't identified, such as environment, order, data or timing.

5. **Find the cause before writing a fix.** Take the top suspicion and run the test that would refute it. Print the actual value at the actual line. When something used to work, use `debugging-by-bisection`. You're finished with this step when one sentence explains every symptom, including the odd one.

6. **Restart clean when the context is the problem.** Open a new session with `HANDOFF.md` and the failing test, a narrower goal, and more reasoning effort or a stronger model if you have one. Tell it what was ruled out, not what to try.

7. **Escalate after a second stuck round.** Give the user the one-sentence state, what was ruled out, and the specific thing you need: a credential, a decision, access to the failing environment. A clear "blocked on X" beats a fourth theory.

## Common Rationalizations

| Excuse | Why it doesn't hold |
|---|---|
| "I'm close, one more try" | That was also true of the last two. The count is the signal because the feeling isn't reliable. |
| "Starting over wastes everything we did" | The code is parked on a branch and the knowledge is in `HANDOFF.md`. What gets dropped is the pile of wrong theories. |
| "I'll add a guard so the error goes away" | Then the symptom moves somewhere quieter. If you can't say why the value was null, you've hidden the bug, not fixed it. |
| "It must be the library, or the cache" | Possible and testable. Reproduce it in ten lines without your code, or move it down the list. |
| "I'll change these three things together to save time" | If it works you won't know which one mattered, and if it fails you've learned nothing. One change per run. |

## Red Flags

- A fourth fix with no new information since the third.
- Error messages paraphrased instead of pasted.
- `sleep`, blanket `try/except`, a retry or a cast added "to be safe".
- The failing test edited until it passes.
- The diff growing with every attempt because failed fixes are never removed.

## Verification

- [ ] `HANDOFF.md` holds the verbatim failure and a `Tried` list with what each attempt ruled out.
- [ ] The restart point's check output is pasted and green.
- [ ] One minimal test reproduces the failure — failing output pasted.
- [ ] The root cause is one sentence that accounts for every observed symptom.
- [ ] That test passes after the fix, and the full suite does too — output pasted; or the escalation names exactly what is needed.

## Example

Illustrative. Login redirected back to the login page. Attempts one to three changed the cookie's `SameSite` value, the redirect code, and the session lifetime; each "should have" worked. Stopping to fill in `HANDOFF.md` exposed the unchecked belief: "the cookie is being set" was listed under `Known`, and nobody had looked. `curl -i` showed no `Set-Cookie` header at all. The minimal test (post a login, assert the header) failed on the last green commit too, so the last three hours of edits weren't the cause. The one-sentence cause: a proxy setting was missing, so the app believed it was on plain HTTP and refused to send a `Secure` cookie. That was one line of config. None of the three earlier fixes was kept, and they'd have shipped as unexplained changes to auth code.

## Related skills

- `tool-use-loop-debugging` — the same pathologies in an agent system you build, diagnosed from traces.
- `debugging-by-bisection` — the search method for step 5.
- `regression-test-from-bug` — turns step 4's reproduction into a permanent test.
- `session-handoff` — the calm version of step 2, for work that isn't stuck.
- `correction-to-rule` — if the same trap caught you before, make it the last time.
