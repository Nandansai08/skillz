---
name: fresh-context-review
description: >
  Use when agent-written code needs an independent check by a reviewer
  that didn't see it being written — a subagent, a new session, or a
  different model. Triggers: "get a second opinion on this diff", "review
  your own work", "have another agent check it", "review against the
  spec", before merging or submitting agent-written work. NOT for how to
  read a diff (see code-review-checklist, which the reviewer follows) and
  NOT for proving that it runs (see evidence-before-done, which goes first).
---

# Fresh-Context Review

## Overview

The session that wrote the code has already convinced itself. Asked to review, it re-reads its own reasoning and agrees with it. This skill sets up a reviewer who gets the requirement and the result but not the story in between, and then handles the findings without obeying all of them.

## When to Use

- Agent-written changes are about to be merged, submitted or deployed.
- The diff touches auth, money, data deletion or concurrency, whatever its size.
- The session was long, or changed direction partway through.

**When NOT to use:**
- The checks haven't been run — `evidence-before-done` first. Reviewers shouldn't be spent finding what the test suite finds.
- You are the reviewer and want the reading order — `code-review-checklist`.
- Mechanical changes a linter or compiler fully covers.

## Prerequisites

- A committed diff with a known base: `git diff <base>...HEAD`.
- The requirement in writing (`SPEC.md`, a ticket). Without one, the reviewer can only comment on taste.
- The receipt from `evidence-before-done`.

## The Workflow

1. **Assemble exactly three inputs:** the requirement, the diff, the receipt. Leave out the chat history, the plan's reasoning, and any "I did it this way because". If the code needs that explanation to be understood, that is a finding.

2. **Start a clean reviewer with read access to the repo and no permission to edit.** Any of these qualifies: a subagent, a new session, a different model. Access to the repo matters because broken callers live outside the diff.

3. **Give it a bounded question:**

   ```
   Compare this diff with SPEC.md. Report only:
   1. requirements missing or implemented wrongly
   2. inputs that produce a wrong result, crash, or data loss
   3. security holes the diff introduces
   4. behavior changed that the spec didn't ask for
   For each: file:line, the concrete input or state that triggers it,
   and what happens. Skip style. "No findings" is an acceptable answer.
   ```

   Warning: a reviewer asked to "find problems" will always return some. The trigger requirement and the permission to find nothing are what keep the list honest.

4. **Reproduce before believing.** For each finding, run the triggering input or trace it to the line. Reviewers are confidently wrong too, and a fix for an imaginary bug is a real change with real risk.

5. **Sort every finding into one of three bins:**

   | Bin | Test | Action |
   |---|---|---|
   | Must fix | Reproduced, and violates the spec, loses data or opens a hole | Fix now, with a test |
   | Worth it | Real, but outside this change's goal | Open an issue |
   | Reject | Can't happen, or is taste | One-line reason |

6. **Fix the must-fix items, then rerun `evidence-before-done` in full.** Review fixes are written quickly and late, which makes them a good place for new bugs.

7. **Re-review only the fixes, with another clean reviewer, and stop at two rounds.** If round two still finds must-fix problems, the change is too large or the spec is wrong. Go back to `plan-gate`; a third round mostly polishes.

## Common Rationalizations

| Excuse | Why it doesn't hold |
|---|---|
| "I reviewed it as I wrote it" | With the same assumptions that produced it. The missing requirement is missing from your review as well. |
| "I'll give the reviewer some background so it understands" | That background is the persuasion you're trying to remove. If it's needed, put it in the spec or a code comment, where everyone gets it. |
| "The reviewer listed nine issues, so I fixed nine" | Then you added code for cases that can't occur. Triage is the half of review that protects the codebase. |
| "It's a small diff" | Size doesn't measure risk. A one-word change to an authorization check deserves the reviewer; a 600-line generated file doesn't. |
| "It found nothing, so it was a waste" | A clean result from a bounded question is information. A clean result from "LGTM?" isn't. |

## Red Flags

- The writing session reviews its own diff and approves it.
- The prompt says "review this" with no requirement attached.
- Every finding accepted, or every finding rejected without reasons.
- Findings with no triggering input ("might cause issues").
- A third review round on the same change.

## Verification

- [ ] The reviewer's prompt is saved and shows only the requirement, the diff and the receipt.
- [ ] Every finding has a bin; every rejected one has a one-line reason — list pasted.
- [ ] Every must-fix finding has a reproduction and a test that now passes — output pasted.
- [ ] The receipt was regenerated after the last fix.
- [ ] Zero must-fix findings open, or the open ones are named to the user.

## Example

Illustrative. A 180-line diff added password reset by email, with checks green. The clean reviewer returned five findings. Two reproduced as must-fix: a reset token still worked after being used once, and the endpoint answered "no such user", which reveals who has an account. One was worth an issue (no rate limit; the spec put that in a later change). Two were rejected: a style preference, and a null check on a column the schema declares `NOT NULL`. The writing session had considered single-use tokens early on and noted "handle later" in its reasoning, so asked to review itself, it recalled the topic as covered. The reviewer never saw that note. It only saw a token that worked twice.

## Related skills

- `code-review-checklist` — how the reviewer should read the diff; this skill decides who reads it and with what.
- `evidence-before-done` — runs before and after.
- `secure-code-review` — the deeper pass when step 3 finds a security surface.
- `agent-task-brief` — the source of the requirement being reviewed against.
- `parallel-agent-split` — when several agents wrote the change, review the merged diff.
