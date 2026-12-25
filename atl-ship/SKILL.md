---
name: atl-ship
description: Trigger this only when the user explicitly asks to ship something, such as 'ship ATE-123' or 'ship it'.
---

# ATL Ship

Start only on a direct request to ship. Questions about readiness or how to ship don’t count.

**Make the smallest change that solves the goal and file a PR**

You’re the orchestrator. Take the work from its current state to a PR the user can merge.

## Model defaults

Honor the user’s choices. Use high effort for delegates. Choose which roles you need before assigning models.

| Role | Default model |
| --- | --- |
| Builder | Kickoff model |
| Reviewer | Opus for OpenAI builders, Astra for Claude builders |
| Routine verifier | Sonnet |
| Complex verifier | Same as reviewer |
| Simplifier | Opus using Claude’s `/simplify` |

## Build

Move tickets to In Progress as work starts. Delegate to one or more builders. Run independent work in parallel in separate worktrees.

Give builders the brief and let them choose the approach. Each builder verifies their work and shows what they observed.

When seeing the result would help someone review it, have builders capture it during verification. Use before-and-after screenshots for visible changes or a short walkthrough when the interaction or timing matters. Use safe test data and keep private details out of frame.

Save captures with descriptive names in a fresh temporary directory per change, outside the repo. Each builder hands back absolute paths and a sentence about what the files show. Make sure the agent filing the PR can read them, especially across machines.

## Judge the result

Decide whether the evidence satisfies **Done when**, including how related changes work together.

Use independent verification, review, or simplification only when it would help. For a fresh review, prefer Claude’s `/code-review` or Codex’s `/review` when available. Run both in parallel if the risk warrants it.

## Deliver

Use `atl-pr` to open each PR. Pass along the brief, key decisions and their rationale, verification results, and any captures for that change. Link the PRs in Linear and move the tickets to In Review.

Use T3’s PR watch to follow CI and address any issues that arise. If a fix changes what the captures show, refresh the evidence and update the PR with `atl-pr`.

Hand back the PR links when the changes are verified, required checks pass, and the PRs are ready to merge. Leave merging to the user.

If blocked, preserve the work and explain what’s needed to continue.
