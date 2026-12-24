---
name: agent-task-brief
description: >
  Use when a coding agent is about to start non-trivial or ambiguous work
  and nobody has written down what finished means. Triggers: "write a spec
  for this", "scope this before you build", "brief the agent", "interview
  me about this feature", "I have a rough idea", "what should we build".
  NOT for one-line fixes, NOT for multi-team product requirements (see
  prd-writing), and NOT for ordering the build steps once the brief is
  agreed (see plan-gate).
---

# Agent Task Brief

## Overview

An agent given a vague request doesn't stop; it fills the gaps with plausible guesses and builds those. This skill moves the guesses to the front, where correcting one costs a sentence, and leaves a one-page `SPEC.md` whose every requirement can be checked by running or observing something.

## When to Use

- The request names an outcome but not its edges ("add rate limiting", "make export work for big files").
- Two reasonable engineers would build different things from the same words.
- The build will happen in another session, by another agent, or while nobody is watching.

**When NOT to use:**
- The diff fits in one sentence — do it, then use `evidence-before-done`.
- Several teams need to agree on the problem and the priority — `prd-writing`.
- The brief exists and the question is order and risk — `plan-gate`.

## Prerequisites

- Read access to the code the work will touch. Questions the repo can answer must not be sent to the user.
- Someone who can approve the brief. If nobody is available, write assumptions into it and mark them (step 3).

## The Workflow

1. **Restate the goal as one sentence naming who gets what.** "API clients that exceed 100 requests a minute get a 429 with a retry time, so one client can't starve the rest." If the sentence needs an "and", check whether it is two briefs.

2. **Look before asking.** Search the repo for the nearest existing pattern, the dependencies already installed, and the test setup. Every answer found here is a question the user doesn't have to field, and it stops the brief from specifying something the codebase already does.

3. **Ask at most five questions, and only ones that fork the build.** Test each: if both answers lead to the same code, delete it. Offer 2–3 options with your recommended default first, so the user can answer with one word. No reply available → take the default and record it under `Assumptions`, never silently.

4. **Write `SPEC.md`, one page maximum:**

   ```markdown
   # <goal sentence>
   ## Must do            <- numbered requirements: R1, R2, ...
   ## Won't do           <- at least one; name the tempting neighbour
   ## Constraints        <- e.g. no new dependencies, keep the public API
   ## Edge cases         <- empty, limit, limit+1, concurrent, failure
   ## Checks             <- one line per requirement: R1 -> command or observation
   ## Assumptions        <- defaults taken without an answer
   ```

   Warning: "won't do" is where scope creep is stopped. An agent that notices a neighbouring improvement will make it unless the brief says not to.

5. **Turn every requirement into a check someone else could run.** "Fast" becomes "`time ./export big.csv` finishes under 10 s on the 200k-row fixture". "Looks right on mobile" becomes "screenshot at 375 px shows no horizontal scroll". A requirement with no possible check is a wish: sharpen it or move it out.

6. **Get an explicit yes, then build from the file in a fresh session.** The interview's rejected options are noise to the builder, and the file carries everything that survived. If building from `SPEC.md` alone feels unsafe, the brief is missing something; add that, not the chat history.

7. **When the build proves the brief wrong, edit the brief first.** Change `SPEC.md`, say what changed, then change the code. Otherwise the reviewer (`fresh-context-review`) judges the diff against a document nobody is following.

## Common Rationalizations

| Excuse | Why it doesn't hold |
|---|---|
| "The request is clear enough" | Then writing the checks takes two minutes. If you can't write them, it wasn't clear; it was familiar-sounding. |
| "I'll ask when I hit the ambiguity" | By then there is code built on one answer, and the question gets phrased to defend it. |
| "Asking questions looks like stalling" | Five one-word answers cost less than one rebuild. What stalls people is questions the repo could have answered, which step 2 removes. |
| "The user can correct me when they see it" | They will see the parts that show. The wrong assumption about concurrent writes doesn't show. |
| "Non-goals are obvious" | They're obvious to whoever is holding them. The builder in the next session isn't. |

## Red Flags

- `SPEC.md` contains "fast", "robust", "clean" or "user-friendly" with no number or observation attached.
- `Won't do` is empty.
- More than five questions, or a question whose answer is in the repo.
- Files are being edited before anyone has approved the brief.
- The diff contains something no requirement asks for.

## Verification

- [ ] `SPEC.md` exists and fits one page — path linked.
- [ ] Every numbered requirement has a line under `Checks` naming a command or an observation.
- [ ] `Won't do` has at least one entry.
- [ ] Unanswered questions appear under `Assumptions` with the default taken.
- [ ] The approval is quoted or linked, or the brief is marked unapproved.

## Example

Illustrative. Request: "add CSV export to the orders page." Step 2 found an existing streaming helper and a 50,000-row fixture, which settled two would-be questions. Three remained: export the current filter or everything (default: current filter), which date format (default: ISO 8601), and who may export (default: whoever can view the page). The user answered "defaults, but admins only". `SPEC.md` came out at 24 lines with four requirements. R3 read "non-admins get a 403 → `pytest tests/test_export.py -k forbidden`", and `Won't do` listed Excel format and scheduled exports. The admin rule is the point of the example: it appeared nowhere in the request, and a build from the original sentence would have shipped the export to every user.

## Related skills

- `plan-gate` — the next step: whether this brief needs a written plan, and what goes in it.
- `prd-writing` — the multi-team version, with evidence for the problem itself.
- `feature-scoping-cut` — when the brief is right and the time isn't.
- `edge-case-enumeration` — fills the `Edge cases` section systematically.
- `evidence-before-done` — runs the `Checks` section at the end.
