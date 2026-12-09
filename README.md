# skills

Lightweight, verification-first coding-agent skills built for modern frontier models running in T3 Code across multiple harnesses (Claude Code, Codex, and Antigravity/Gemini).

## Workflow

Work moves through two core modes, backed by two reusable playbooks:

```text
shape ──▶ ship
            ├── verify
            └── review
```

| Skill | Role | What it does |
| --- | --- | --- |
| [`shape`](shape/SKILL.md) | Interactive shaping | Explores the codebase first, clarifies product ambiguity and non-goals with you, splits larger asks into ~1-PR Linear tickets (`blockedBy` when stacked), and writes lightweight outcome-focused tickets. |
| [`ship`](ship/SKILL.md) | Walk-away execution | Takes one or more Linear tickets through `Analyze → Plan → Build → Verify → Tiered Review → Decide/Fix → Re-verify → PR`, scaling ceremony to the task and isolating independent tickets in fresh worktrees. |
| [`verify`](verify/SKILL.md) | Reusable playbook | Runs layered verification (fast static checks, proof-of-behavior/repro-first tests at public boundaries, live walkthroughs) and reports observed evidence alongside anything unverified. |
| [`review`](review/SKILL.md) | Reusable playbook | Runs fresh-context, tiered cross-model review cold against the requirements—auditing code quality and verification rigor—and records explicit `Fix` / `Won't fix` dispositions. |

`verify` and `review` are composed automatically by `ship`, and can also be invoked standalone on any branch, diff, or PR.

## Design Principles

- **Principle-driven, not rigid:** Concise guidance that adapts to task size instead of heavy PRD templates or multi-stage waterfalls.
- **Verification-first:** Proof of behavior and observed evidence over claims.
- **T3 Code-native and harness-agnostic:** Uses portable `SKILL.md` frontmatter and model-family diversity via T3 Code orchestration and PR watch primitives—no hardcoded CLI commands, model version strings, or manual polling loops.
- **Repo-agnostic:** Target repositories supply their own build, test, and boot commands via `AGENTS.md` and native tooling.

## Structure

Each top-level directory follows the standard `<skill-name>/SKILL.md` discovery layout with optional harness metadata:

```text
<skill-name>/
├── SKILL.md            # Portable skill instructions and YAML frontmatter
└── agents/
    └── openai.yaml     # Optional UI metadata for Codex discovery
```
