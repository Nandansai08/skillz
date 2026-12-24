---
name: parallel-agent-split
description: >
  Use when deciding whether to run several coding agents at once and, if
  so, how to divide and rejoin the work. Triggers: "run agents in
  parallel", "use subagents for this", "split this across agents", "git
  worktree per agent", "agents keep overwriting each other", "speed this
  up with more agents". NOT for edits that share files or undecided
  choices (keep one agent), and NOT for keeping one agent's context small
  (see context-window-loop-management).
---

# Parallel Agent Split

## Overview

Parallel agents multiply reading and exploring well, and multiply conflicting decisions just as well. Each one settles open questions alone, without telling the others. This skill tests whether the work really divides, gives each agent its own checkout and a closed brief, and treats the merge as the step where the risk sits.

## When to Use

- Several areas must be explored or researched, and each can report back on its own.
- A plan has two or more steps marked independent (`plan-gate` step 6).
- Unrelated bugs or modules with separate files and separate tests.

**When NOT to use:**
- The pieces touch the same files, schema or interface. One agent, in sequence.
- The design isn't settled. Parallel agents will each settle it differently.
- The goal is a cleaner context, not speed — `context-window-loop-management` step 5.

## Prerequisites

- A clean, committed base branch. Worktrees start from commits, so uncommitted work is invisible to them.
- A check for each piece and one for the whole.
- Token budget to spare. Anthropic reported its multi-agent research system using about 15 times the tokens of a chat, against about 4 times for a single agent, and named most coding work a weaker fit than research ([source](https://www.anthropic.com/engineering/multi-agent-research-system), 2025).

## The Workflow

1. **Run the independence test on each pair of pieces:**

   ```
   Do they write any of the same files?  ---- yes ---> one agent
        | no
   Does either depend on a name, type or
   format the other will invent?         ---- yes ---> settle it first,
        | no                                           commit it, retest
   Can each be checked alone?            ---- no ----> one agent
        | yes
        v
   Safe to split
   ```

   The second question catches what file lists miss: two agents building a client and a server will invent two payload shapes.

2. **Default to splitting the reading, not the writing.** Several agents exploring and one agent editing gets most of the benefit with none of the merge risk. Go to parallel writers only when step 1 passes for every pair.

3. **Cap it at three writers.** Reviewing is serial, and you are the bottleneck. A fourth finished branch waiting for attention is stale work, not speed.

4. **Give each agent a closed brief:**

   ```
   Goal:         one sentence
   May edit:     explicit paths
   Must not:     edit anything else; if you need to, stop and report
   Decided:      names, types and formats already fixed
   Check:        the command that must pass
   Return:       branch, check output, decisions made, anything unverified
   ```

   Warning: "decisions made" is the line people drop and the one that finds conflicts before the merge does.

5. **One worktree and one branch per writer:**

   ```bash
   git worktree add ../app-search -b agent/search
   git worktree add ../app-export -b agent/export
   ```

   Worktrees separate files and nothing else. Give each its own port, database name and cache directory, or the agents will break each other's tests in ways that look like flakiness. Ignored files such as `.env` aren't copied.

6. **Compare the decision lists before merging,** then merge one branch at a time into an integration branch, running the full check after each. When the second merge breaks something, you know which pair disagrees.

7. **Review the merged diff as a single change** (`fresh-context-review`), then clean up with `git worktree remove ../app-search`. If that refuses because of uncommitted files, look at them before forcing it.

## Common Rationalizations

| Excuse | Why it doesn't hold |
|---|---|
| "More agents means faster" | Only for the part that divides. Briefing, merging and review stay serial, and they grow with every agent. |
| "They only share one small file" | It's usually the routes, the types or the schema: small, and the place where every decision meets. |
| "Git will tell us about conflicts" | Git reports overlapping lines. Two branches that each add a different `formatDate` merge cleanly and are wrong. |
| "They can coordinate as they go" | They act on what they can see, and they can't see each other's half-made choices. Decide the shared parts first. |
| "Each branch is green, so the merge is fine" | Each was tested without the other. The merged result has never been run until step 6. |

## Red Flags

- Two agents running in the same checkout.
- Briefs with no `May edit` line.
- All branches merged at once and tested once.
- Finished branches queuing for review while more agents are launched.
- Tests that fail only while another agent is running (shared port or database).
- `git worktree list` showing leftovers from last week.

## Verification

- [ ] The independence test is written out per pair, with the answers.
- [ ] Each agent returned its branch, check output and decision list — linked.
- [ ] The full check ran after every individual merge — outputs pasted.
- [ ] Each branch's changed files stay inside its `May edit` paths — `git diff --stat` per branch.
- [ ] `git worktree list` shows only the checkouts kept on purpose.

## Example

Illustrative. Three features for a notes app: search, export, tags. The file lists didn't overlap, so all three looked parallel. Question two disagreed: search and tags both needed to know how a tag is stored. One commit settled that (`tags: string[]`, lowercase) before anything was split. Two writers then ran, search and export, with tags held back because it edited the same model as search. The decision lists showed export had chosen local-time dates while search used UTC. That took one line to fix before the merge, and neither branch's tests nor Git would have flagged it. Two agents finished sooner than one would have; three would have produced a conflict in the model file and a third branch waiting on the same reviewer.

## Related skills

- `plan-gate` — marks which steps are independent.
- `agent-task-brief` — the fuller version of step 4's brief.
- `context-window-loop-management` — delegating to protect context, with no parallelism needed.
- `evidence-before-done` — what each agent must return, and what the merge must pass.
- `runaway-cost-guardrails` — caps for when several agents spend at once.
