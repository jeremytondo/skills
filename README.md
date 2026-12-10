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
| [`atl-ship`](atl-ship/SKILL.md) | Flat orchestrator execution | Orchestrates Builder (Opus), cold read-only Verifier (Sonnet), and tiered cold Reviewers (Gemini Neon + Opus) from one kickoff thread through PR creation and Linear updates, isolating independent tickets in fresh worktrees. |
| [`atl-verify`](atl-verify/SKILL.md) | Reusable playbook | Runs cold, read-only layered verification (static checks, behavior/repro-first tests at public boundaries, live walkthroughs) and reports observed evidence along with anything unverified. |
| [`atl-review`](atl-review/SKILL.md) | Reusable playbook | Runs fresh-context, tiered cross-model review cold against the requirements (including holistic, adversarial/security, and simplicity lenses) and records explicit `Fix` or `Won't fix` dispositions. |

`atl-verify` and `atl-review` are used by `atl-ship` and can also be run standalone on any branch, diff, or PR. Each skill works on its own if installed individually.

## Model Roster

Skills resolve latest model IDs dynamically via `orchestrator_capabilities` (no hardcoded version strings) and stay strictly within this approved roster unless explicitly overridden:

| Role | Default Model | Effort |
| --- | --- | --- |
| **Orchestrator** | Current thread's model | — |
| **Builder** | Latest **Opus** (`claudeAgent`) | high |
| **Verifier** | Latest **Sonnet** (`claudeAgent`, cold & read-only) | high |
| **Reviewers** | Latest **Gemini Neon** (`antigravity`, Full-Scope Holistic) + latest **Opus** (`claudeAgent`, Adversarial/Security & Simplicity) | high |
| **Expert Advisor** *(optional)* | Latest **Fable** (`claudeAgent`), fallback **Gemini Neon** (`antigravity`) | high |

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
