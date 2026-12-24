---
name: evidence-before-done
description: >
  Use when a coding agent is about to say work is done, fixed, working or
  passing, or is about to commit, open a PR or hand over. Triggers: "is it
  done", "did you test it", "prove it works", "are you sure", "ready to
  merge", any sentence containing "should work now". NOT for designing the
  tests themselves (see unit-test-design), NOT for stop conditions inside
  an agent you're building (see convergence-criteria-design), and NOT for
  judging code quality (see fresh-context-review).
---

# Evidence Before Done

## Overview

An agent tends to stop when the work looks finished, and work looks finished well before it is. This skill replaces the claim with a receipt: each requirement paired with the command that was run, what it printed, and an honest list of what nobody checked.

## When to Use

- Before any completion claim: done, fixed, passing, ready.
- Before a commit, a PR, or a handoff to a person or another agent.
- When a sub-agent reports success. Its claim needs evidence too.

**When NOT to use:**
- Mid-task progress notes that claim nothing.
- Deciding which tests ought to exist — `unit-test-design`, `edge-case-enumeration`.

## Prerequisites

- The list of what was asked for: `SPEC.md` checks, `PLAN.md` steps, or the request itself broken into items.
- The project's own commands for test, typecheck, lint and build. Find them in CI config or the package manifest instead of guessing.

## The Workflow

1. **List the claims before running anything.** One row per requirement, written from the request, not from the diff. Rows written from the diff can only confirm what you remembered to build.

2. **Run the project's checks now, on the final code.** Tests, typecheck, lint, build: whichever exist. Output from before the last edit is void. Capture the exit code as well as the text:

   ```bash
   set -o pipefail
   pytest -q 2>&1 | tail -15; echo "exit=$?"
   ```

   Warning: without `pipefail`, `pytest | tail` reports `tail`'s exit code, so a failing suite prints `exit=0`.

3. **Exercise the behavior the way its user would.** Call the endpoint, run the command, open the page and take a screenshot. A green suite proves the tests agree with the code; it doesn't prove the feature is wired in.

4. **For a bug fix, show it failing first.** Run the new test against the old code (`git stash push -- src/`, run, `git stash pop`) and keep both outputs. A test that never failed hasn't demonstrated anything about the bug.

5. **Count what ran.** "0 failed" next to "0 collected" is not a pass. Check that the number of tests is what you expect, that your new ones are among them, and that nothing was newly skipped.

6. **Write the receipt:**

   ```markdown
   | Requirement | Command or observation | Result |
   |---|---|---|
   | R1 429 after limit | curl loop, 101 requests | 100x 200, then 429 |
   | R2 retry header    | curl -i, request 101    | Retry-After: 37 |

   Not verified: behavior with two app instances (no local setup).
   ```

   `Not verified` is mandatory. If it's truly empty, write "none".

7. **A failed row means not done.** Fix it and repeat from step 2, or report it as open. Never weaken a check to turn a row green; if the check itself is wrong, say so and let the user decide.

## Common Rationalizations

| Excuse | Why it doesn't hold |
|---|---|
| "I only changed one line since the last run" | The last run tested different code. Rerunning costs seconds, and one-line edits are exactly the ones nobody re-reads. |
| "The tests pass, so the feature works" | The tests cover the function. Whether the route is registered, the flag is on, or the button calls it is step 3's job. |
| "I can't run it here, but the logic is right" | Then say exactly that under `Not verified`. An unverified claim labelled as one is useful; labelled "done", it's a trap. |
| "That failure was there before" | Maybe. Show it: run the same test on the base commit and paste the result. |
| "Pasting output is noise" | Fifteen lines are faster to read than rerunning the suite, and for a session nobody watched they're the only evidence there is. |

## Red Flags

- "Should work", "should now pass", or "I believe this fixes it" in a completion message.
- Test output older than the last edit.
- Test count unchanged after "added tests".
- A test deleted, skipped, or loosened in the same diff that makes the suite pass.
- A summary with no `Not verified` line.

## Verification

- [ ] Receipt table has one row per requirement — table pasted.
- [ ] Each row's command was run after the final edit — output with exit code pasted.
- [ ] At least one row exercises the behavior from outside the test suite, or its absence is listed under `Not verified`.
- [ ] Bug fixes show failing-then-passing output for the same test.
- [ ] `git status --short` output is shown, so uncommitted or stray files are visible.

## Example

Illustrative. An agent finished "rate-limit the public API" with 212 tests passing. Writing rows from the request gave four; three passed. The fourth, "limit applies per API key", was exercised with two keys through `curl`: the second key was blocked on its first request. The unit test had used a single key, so it couldn't have noticed that the counter was global. After the fix, a two-key test failed on the old code and passed on the new one, the suite read 213 passed, and the receipt listed "multiple app instances sharing a counter" as not verified. The user knew they ran three instances and asked for that next. The honest gap was worth as much as the green rows.

## Related skills

- `agent-task-brief` — writes the checks this skill executes.
- `fresh-context-review` — comes next, with the receipt as one of its inputs.
- `regression-test-from-bug` — the full method behind step 4.
- `convergence-criteria-design` — the same "checked, not asserted" rule for loops you build.
- `flaky-test-diagnosis` — when the receipt changes between identical runs.
