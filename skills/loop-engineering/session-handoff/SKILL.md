---
name: session-handoff
description: >
  Use when agent work will continue in another session: pausing for the
  day, nearing the context limit, finishing one feature of several, or
  running unattended over many sessions. Triggers: "wrap up for today",
  "save progress", "write a handoff", "continue this tomorrow", "pick up
  where we left off". NOT for a session that is failing in circles (see
  stuck-session-recovery) and NOT for compaction within one run (see context-window-loop-management).
---

# Session Handoff

## Overview

The next session starts with the repo and nothing else. Whatever isn't in a commit or a file didn't happen, as far as it's concerned. This skill leaves a state that a stranger could resume from: working code, an honest list of what passes, and one obvious next action.

## When to Use

- Ending a work session with the task unfinished.
- Between features on a long build, even when continuing right away.
- Before starting unattended work that will span several sessions.

**When NOT to use:**
- The task is finished and verified. The commit and the PR are the record.
- The session is stuck — `stuck-session-recovery`, whose handoff records failures.

## Prerequisites

- Commit access on a working branch.
- The task's list of requirements or features, if one exists (`SPEC.md`, `PLAN.md`).

## The Workflow

1. **Get to a state that runs.** Finish the step or back it out. If you must stop halfway, commit to a clearly named `wip/` branch and say so in the first line of the handoff. The next session shouldn't have to work out whether the breakage is old or its own.

2. **Update `PROGRESS.md` by rewriting it, not appending:**

   ```markdown
   # <goal>, branch <name>, updated <date> at <commit>
   ## Next      <- ONE action, specific enough to start without asking
   ## Status    <- feature | passes / fails / not started | check command
   ## Blocked   <- what is needed, and from whom
   ## Decisions <- choice, because reason
   ## Traps     <- things that cost time and aren't visible in the code
   ```

   An append-only log becomes a diary by the fourth session. History belongs in Git; this file is the present.

3. **Mark a feature as passing only from a check run just now.** "Implemented" isn't a status. Copy the result from the receipt (`evidence-before-done`). Warning: a feature wrongly marked as passing is the most expensive error in this file, because no later session will look at it again.

4. **Write down what the diff can't show:** the approach you rejected and why, the odd line that looks removable and isn't, the service that has to be started first. Leave out anything `git log` or the code already says.

5. **Commit code and `PROGRESS.md` together,** with a message about the change rather than the session: `feat(export): stream rows instead of loading all`, not `end of day`.

6. **Test the handoff cold.** Open a new session and give it only: "Read PROGRESS.md and git log, then tell me the next action and how you'll check it." If it asks a question or gets it wrong, fix the file. This takes about a minute and is the only real proof.

7. **Start the next session by checking, not trusting.** Read `PROGRESS.md`, read `git log --oneline -15`, run the status commands, then take **one** feature. If something listed as passing now fails, that comes before new work.

## Common Rationalizations

| Excuse | Why it doesn't hold |
|---|---|
| "I'll remember where we were" | You might. The agent won't: the new session starts empty. |
| "The commit history tells the story" | It tells what changed. It doesn't say what's next, what was rejected, or that the import only works after the seed script. |
| "The old chat can just be resumed" | Until it's compacted, or you're on another machine or in another tool. A file in the repo has none of those limits. |
| "It's nearly working, I'll mark it done and finish tomorrow" | Tomorrow's session reads "passes" and moves on. Write "fails: empty file case". |
| "More detail is safer" | Three pages get skimmed and the trap on page two gets missed. One screen gets read. |

## Red Flags

- `Next` holds a list, or says "continue working on X".
- `PROGRESS.md` is older than the latest commit on the branch.
- Features marked passing with no check command beside them.
- The new session's first act is asking what the project is.
- Commit messages like `wip`, `more changes` or `end of session` on the main working branch.

## Verification

- [ ] `git status --short` is empty, or the leftover files are explained in `PROGRESS.md`.
- [ ] `PROGRESS.md` names the branch and commit, and has exactly one `Next` action.
- [ ] Every "passes" row has a check command that was run this session — output pasted.
- [ ] The cold-start test in step 6 returned the right next action — reply pasted.

## Example

Illustrative. A five-feature inventory app was built over six evenings. The first handoff said "export mostly done, continue tomorrow". The second session read that as finished, started on tags, and the empty-inventory crash in export surfaced four evenings later. After switching to a status table, the row read `export | fails: 0 rows raises IndexError | pytest -k export`, and `Next` was "make `pytest -k export_empty` pass". The next session began there. The cold-start test caught one more gap: the new session tried to run the app before its seed script, so that went into `Traps`. The file never passed 30 lines, because each update replaced the last one.

## Related skills

- `stuck-session-recovery` — the handoff for when things are going badly.
- `evidence-before-done` — supplies the honest `Status` column.
- `correction-to-rule` — for lessons that outlive this task; `Traps` covers the ones that don't.
- `context-window-loop-management` — what to keep inside a single long run.
