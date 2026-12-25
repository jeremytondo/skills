# skills

Three skills for coding agents, from shaping an idea to writing a pull request you can review from the description alone.

Shape and PR each work on their own. To use Ship, install `atl-ship` and `atl-pr` together.

## [ATL Shape](atl-shape/SKILL.md)

> Shape this idea with me. I want to tell my Desktops apart at a glance.

Agree on one goal and a short **Done when** list. Shape saves the approved brief where the idea came from or creates a Linear issue.

## [ATL Ship](atl-ship/SKILL.md)

> Ship SKI-123 and SKI-124.

Ship makes the smallest change that meets the goal and checks it against **Done when**. Review and verification are built in. When seeing the result helps, builders capture before-and-after screenshots or a short walkthrough during testing.

Ship passes the brief, key decisions and their rationale, verification results, and any captures to ATL PR. In T3 Code, Ship uses PR watch to follow CI and feedback. You decide when to merge.

## [ATL PR](atl-pr/SKILL.md)

> Draft a PR description for this branch.

Ask for a draft, revise an existing description, or open a PR. ATL PR explains the goal, what changed, and the tradeoffs behind key decisions in plain English. It shows what was verified, flags important gaps, and calls out anything that needs your judgment.

For visual changes, ATL PR can embed screenshots and walkthroughs in the description. It uploads them directly to GitHub with `gh pr create --attach` or `gh pr edit --attach`, keeping them out of Git.

## Maintenance

The `atl-` prefix groups these skills in autocomplete and avoids collisions with built-in commands. Each skill has a `SKILL.md` entry point and Codex metadata in `agents/openai.yaml`.

The repo-local [audit-skills](.agents/skills/audit-skills/SKILL.md) checks for useful changes in Claude Code, Codex, Antigravity, and T3 Code and files recommendations in Linear. Run it on demand or on a recurring schedule.
