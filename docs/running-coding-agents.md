# Running coding agents with these skills

Eight skills in `loop-engineering` cover getting good work out of a coding agent. They're plain `SKILL.md` files with no tool-specific features, so they work in any agent that loads skills.

## The path

```
agent-task-brief ──▶ plan-gate ──▶ build ──▶ evidence-before-done ──▶ fresh-context-review ──▶ merge
   (SPEC.md)         (PLAN.md)       │            (receipt)               (triaged findings)
                                     │
             work divides ───────────┼──▶ parallel-agent-split
             three failed fixes ─────┼──▶ stuck-session-recovery   (HANDOFF.md)
             stopping for now ───────┼──▶ session-handoff          (PROGRESS.md)
             same correction twice ──┴──▶ correction-to-rule
```

A small fix skips the first two and still ends with `evidence-before-done`.

## Adopt them gradually

Add a few, and keep the ones that change your results.

| When | Add | Because |
|---|---|---|
| Week 1 | `evidence-before-done`, `agent-task-brief`, a short `AGENTS.md` (about 30 lines: commands and gotchas) | Clear goals and honest finishes fix the most |
| Week 2 | `plan-gate` | Pays off once changes span several files |
| Week 3 | `fresh-context-review` | Needs a spec and a receipt to review against |
| Week 4 | `stuck-session-recovery`, `session-handoff`, `correction-to-rule` | For longer work |
| When needed | `parallel-agent-split` | Only when work truly divides |

To test whether a skill earns its place, try three prompts that should load it and three near-misses that shouldn't, then compare the outcome with and without it. `eval-loop-for-agents` has the full method.

## Pairing with other packs

- **[ponytail](https://github.com/DietrichGebert/ponytail)** pairs well. It limits how much code gets written, which these skills don't cover.
- **[Vercel's React skills](https://github.com/vercel-labs/agent-skills)** are worth adding in React and Next.js repos only.
- **[Superpowers](https://github.com/obra/superpowers)** is a complete process of its own. Use it or these eight, not both: they answer the same moments, and it's unpredictable which one loads.

Read any third-party skill before installing it, including its scripts and hooks. A skill is instructions your agent will follow with your permissions.

## Where the ideas come from

The text here is original; several ideas aren't. Credit to:

- [Superpowers](https://github.com/obra/superpowers) — planning in small checked steps, verification before completion, root cause before fix.
- [gstack](https://github.com/garrytan/gstack) — questioning the request before building, and separating plan review from code review.
- [pstack](https://github.com/cursor/plugins) — evidence from the running app, and turning corrections into enforcement.
- [Claude Code best practices](https://code.claude.com/docs/en/best-practices) — spec by interview, a fresh session for the build, review that skips style, hooks for rules that can't be missed.
- [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — progress files and one feature per session.
