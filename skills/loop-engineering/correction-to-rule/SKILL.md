---
name: correction-to-rule
description: >
  Use when a user has corrected an agent on the same thing twice, or when
  the project's instruction file is growing and being ignored. Triggers:
  "I already told you", "you keep doing this", "remember this for next
  time", "add this to CLAUDE.md", "update AGENTS.md", "the agent ignores
  my rules", "clean up our agent instructions". NOT for one-off
  preferences on the current task, and NOT for recording where work
  stopped (see session-handoff).
---

# Correction to Rule

## Overview

A correction given in chat lasts until the session ends. A correction written in an instruction file lasts longer but is still a request, and every added line makes the others easier to miss. This skill puts each repeated lesson at the strongest level that can enforce it, and removes lines that aren't earning their place.

## When to Use

- The same correction has been made twice, in one session or across several.
- A mistake got through that a machine could have caught.
- `CLAUDE.md` or `AGENTS.md` has grown long, or its rules aren't being followed.

**When NOT to use:**
- First occurrence. Correct it and move on; most mistakes don't recur.
- A preference for this task only. Say it in the prompt or put it in `SPEC.md`.
- Session state and next steps — `session-handoff`.

## Prerequisites

- The two occurrences, as specific cases. A rule written from a vague annoyance will be vague.
- Permission to change shared config. A lint rule or hook affects everyone who works in the repo.

## The Workflow

1. **State the lesson as something observable.** Not "be careful with dates" but "`new Date(string)` without a timezone appeared in two PRs". If you can't say how to spot a violation, you can't enforce it at any level.

2. **Ask why the agent got it wrong before writing a rule.** Often it copied a bad example that's still in the repo, or couldn't find the good helper. Deleting the bad example fixes the cause; a rule beside it starts an argument the example usually wins.

3. **Take the highest level that works:**

   | Level | Use when | Holds because |
   |---|---|---|
   | 1. Make it impossible | A type, an API change or deleting the old path can remove the mistake | The wrong version doesn't compile or exist |
   | 2. Test or lint rule | A machine can recognize it | CI fails, whoever wrote the code |
   | 3. Hook or permission rule | It must be stopped before it happens (secrets, force-push) | The harness blocks it, not the agent's judgment |
   | 4. One line in the instruction file | It needs judgment, or a fact the repo doesn't show | It's read every session, if the file is short |
   | 5. A skill | It's a procedure with several steps | It loads only when relevant |

   Warning: the instinct is to start at level 4 because it takes ten seconds. It is also the weakest level that still feels like a fix.

4. **If it's level 4, write one line with the fact and the reason.** "Run `make test-unit`, not `pytest`: plain pytest hits the live sandbox." The reason lets the agent handle the case you didn't foresee.

5. **Prove the rule catches the original mistake.** Reintroduce it: the test, lint rule or hook should fail. For a level 4 line, start a fresh session, give it a task that used to trigger the mistake, and look at what it does.

6. **Pay for each new line by checking old ones.** Go through the file and delete any line where the answer is yes: could the agent find this by looking? Does a tool already enforce it? Has nothing gone wrong without it? Aim for under about 60 lines and treat 200 as the limit.

7. **Promote what's still ignored.** When a level 4 line is violated again, don't add capitals or "IMPORTANT". Move it up to a hook, lint rule or test, and delete the line.

## Common Rationalizations

| Excuse | Why it doesn't hold |
|---|---|
| "I'll just add it to CLAUDE.md" | That's a request, repeated every session and paid for in every task. If a linter can check it, the linter never forgets. |
| "I'll make the rule stricter, in bold" | Emphasis competes with other emphasis. A line that was ignored once in plain text needs a stronger level, not a louder one. |
| "More context can only help" | Each line dilutes the rest. The rule that matters is easier to miss at line 180 than at line 12. |
| "Writing a lint rule for this is overkill" | Compare it with correcting the same thing every week. If it really is overkill, the mistake is probably cheap enough to leave alone. |
| "The agent can write its own rules from what went wrong" | It can draft them. Unreviewed, it generalizes from one case and records its guess about the cause. A person approves each line. |

## Red Flags

- An instruction file that only ever grows.
- "ALWAYS", "NEVER" and "IMPORTANT" on most of its lines.
- Rules that restate what the linter config or `package.json` already says.
- A rule telling the agent not to copy a pattern that's still all over the repo.
- A hook nobody has ever seen fire.

## Verification

- [ ] Both occurrences are cited — links or quotes.
- [ ] The chosen level is named, with one clause on why the level above wouldn't work.
- [ ] Reintroducing the mistake makes the test, lint rule or hook fail — output pasted; or a fresh-session trial is shown for a level 4 line.
- [ ] `wc -l` of the instruction file before and after is reported, along with any lines removed.
- [ ] The user approved changes to shared config or instruction files.

## Example

Illustrative. An agent called `console.log` in server code in three sessions running, despite a `CLAUDE.md` line saying to use the logger. Step 2 found why: 14 existing files still used `console.log`, so the repo was teaching the opposite. The line moved up to level 2 — a `no-console` lint rule for `server/`, with the 14 files fixed in the same change — and was deleted from `CLAUDE.md`. Reintroducing one call failed lint, as intended. The same pass through the file removed 41 of its 96 lines: directory listings, the framework's version, and style rules the formatter already applied. One new line went in, because no tool could know it: "`src/legacy/billing` is still live; don't treat it as dead code."

## Related skills

- `session-handoff` — for state that expires with the task; this is for lessons that don't.
- `stuck-session-recovery` — a frequent source of lessons worth promoting.
- `eval-loop-for-agents` — measures whether an instruction change helped across many tasks.
- `human-in-the-loop-checkpoints` — choosing what a level 3 gate should block.
- `code-comments-that-last` — when the lesson belongs beside one line of code.
