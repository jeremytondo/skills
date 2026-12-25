# skills

Three coding-agent skills for T3 Code. Shape and PR work independently. Ship uses PR to carry the goal and verification results through review.

## [ATL Shape](atl-shape/SKILL.md)

> Shape this idea with me. I want to tell my Desktops apart at a glance.

Agree on one goal and a short **Done when** list. Shape saves the approved brief where the idea came from or creates a Linear issue.

## [ATL Ship](atl-ship/SKILL.md)

> Ship SKI-123 and SKI-124.

Make the smallest change that solves the goal. Builders choose how to implement and verify their work. The orchestrator decides when extra checks or review would help and follows the PRs through CI and feedback. You decide when to merge.

## [ATL PR](atl-pr/SKILL.md)

> Draft a PR description for this branch.

Decide whether to approve from the description alone. See what changed and why, which choices mattered, how the result was verified, and what still needs your judgment.

## Maintenance

The `atl-` prefix groups these skills in autocomplete and avoids collisions with built-in commands. Keep it on `atl-ship`: Claude Code reserves `/ship` for its own skill and won't load a custom one with that name. Each skill has a `SKILL.md` entry point and Codex metadata in `agents/openai.yaml`.

The repo-local [audit-skills](.agents/skills/audit-skills/SKILL.md) checks for useful changes in Claude Code, Codex, Antigravity, and T3 Code and files recommendations in Linear. Run it on demand or on a recurring T3 Code schedule.
