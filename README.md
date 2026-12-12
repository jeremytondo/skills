# skills

Lightweight, verification-first coding-agent skills built for modern models running in T3 Code across Claude Code, Codex, and Antigravity/Gemini.

Skills use the `atl-` prefix to group together in autocomplete and avoid colliding with built-in harness commands (like Claude Code's `/ship`, `/verify`, and `/review` or Codex's `/review`).

## Workflow

Work moves through two core modes, backed by two reusable playbooks:

```text
atl-shape --> atl-ship
                ├── atl-verify
                └── atl-review
```

| Skill | Role | What it does |
| --- | --- | --- |
| [`atl-shape`](atl-shape/SKILL.md) | Interactive shaping | Explores the codebase first, clarifies product ambiguity and non-goals with you, splits larger asks into ~1-PR Linear tickets (`blockedBy` when stacked), and writes short outcome-focused tickets. |
| [`atl-ship`](atl-ship/SKILL.md) | Flat orchestrator execution | Coordinates implementation, independent verification, tiered review, PR creation, and Linear updates from one kickoff thread. Isolates independent tickets in fresh worktrees. |
| [`atl-verify`](atl-verify/SKILL.md) | Reusable playbook | Runs cold, read-only layered verification (static checks, behavior/repro-first tests at public boundaries, live walkthroughs) and reports observed evidence along with anything unverified. |
| [`atl-review`](atl-review/SKILL.md) | Reusable playbook | Runs fresh-context, tiered cross-model review cold against the requirements (including holistic, adversarial/security, and simplicity lenses) and records explicit `Fix` or `Won't fix` dispositions. |

`atl-verify` and `atl-review` are used by `atl-ship` and can also be run standalone on any branch, diff, or PR. Each skill works on its own if installed individually.

## Model Roster

The kickoff thread orchestrates. An Astra or Opus kickoff keeps that model for implementation. Other kickoffs default to **Astra**. The Builder stays assigned through fixes. Explicit user choices take precedence.

Skills resolve model IDs and options via `orchestrator_capabilities` and use high effort for delegates. The actual Builder determines the defaults below.

| Role | Astra builds | Opus builds |
| --- | --- | --- |
| Routine verification | Sonnet | Sonnet |
| Complex verification | Opus | Astra |
| Holistic review | Opus | Astra |
| Adversarial & security review | Gemini Neon | Gemini Neon |
| Simplicity & maintainability review | Astra | Opus |
| Optional expert advice | Fable, then Gemini Neon if unavailable | Fable, then Gemini Neon if unavailable |

[`atl-verify`](atl-verify/SKILL.md) uses one fresh Verifier per pass. Sonnet and Opus share the Claude family. When the proof requires substantial judgment, choose a Verifier from a different family. [`atl-review`](atl-review/SKILL.md) selects lenses by risk and always uses a different family for delegated holistic review. PRs record the models used and the revision verified.

## Design Principles

- **Principle-driven:** Short guidance that adapts to task size instead of heavy PRD templates or multi-stage waterfalls.
- **Orchestrator-driven & verification-first:** One flat orchestrator coordinates dedicated Builder, cold read-only Verifier, and cold Reviewer subagents, prioritizing observed evidence over claims.
- **T3 Code-native, harness-agnostic:** Portable `SKILL.md` frontmatter, explicit role-to-model families (without hardcoded model versions), cross-family diversity anchored to the Builder, and reactive PR watching with no polling loops.
- **Repo-agnostic:** Target repositories supply their own build, test, and boot commands via `AGENTS.md` and native tooling.

## Structure

Each top-level directory follows the standard `<skill-name>/SKILL.md` layout with optional harness metadata:

```text
atl-<skill>/
├── SKILL.md            # Portable skill instructions and YAML frontmatter
└── agents/
    └── openai.yaml     # Optional UI metadata and invocation policy for Codex
```

## Maintenance

This repository also includes a repo-local [`audit-skills`](.agents/skills/audit-skills/SKILL.md) skill (discovered via `.agents/skills/` in Codex and Antigravity, and symlinked into `.claude/skills/audit-skills` for Claude Code). It checks the latest Claude Code, Codex, Antigravity, and T3 Code capabilities against these skills and files a Linear ticket in `SKI` when worthwhile additions, simplifications, or compatibility fixes come up. Run it on demand or on a recurring T3 Code schedule.
