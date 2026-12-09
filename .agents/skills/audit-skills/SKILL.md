---
name: audit-skills
description: Audits the skills in this repository against the latest Claude Code, Codex, Antigravity, and T3 Code docs, changelogs, and built-in features, filing a Linear ticket when meaningful improvements or simplifications are found. Use on demand or on a recurring schedule inside this repo.
---

# Audit Skills

Keep this repository's `atl-*` skills current, portable, and lean as coding-agent harnesses evolve. Do not edit skill files directly—research, synthesize, and file a Linear ticket when actionable changes exist.

## Process

1. **Read the current skills.** Inspect every `atl-*/SKILL.md`, `atl-*/agents/openai.yaml`, `.agents/skills/**`, `.claude/skills/`, and `README.md` so recommendations cover both the shipped skills and this repo's own discovery layout.
2. **Check the target harnesses.** Use web search and live session tool schemas/docs to review the latest official docs, changelogs, and skill-authoring guidance for:
   - **Claude Code** (Agent Skills best practices, bundled commands/skills, frontmatter and discovery rules)
   - **Codex** (skills spec, `agents/openai.yaml` fields/policies, built-in commands and `.system` skills)
   - **Antigravity / Gemini** (skills discovery, frontmatter, built-in commands/skills)
   - **T3 Code** (orchestration, worktree delegation, PR watch, issue, and scheduling primitives)
3. **Evaluate across four lenses:**
   - **Adopt**: new built-in workflow ideas, verification/review patterns, or harness primitives genuinely worth incorporating.
   - **Delete / Simplify**: rules, guardrails, or workarounds that newer models or harnesses now handle natively—prefer making skills leaner over adding prose.
   - **Compatibility & Collisions**: new built-in command/skill collisions, changed discovery paths, or updated `SKILL.md` / `openai.yaml` schemas.
   - **Drift**: outdated tool names, broken assumptions, or stale phrasing.
4. **Filter for signal.** Recommend only changes that materially improve reliability, portability, or simplicity. Back every claim with verified docs/changelogs or observed tool schemas—never invent unverified harness features, and explicitly note any harness whose docs could not be checked. In unattended/scheduled runs, never ask questions; if web search or Linear access is unavailable, report the gap and stop without filing.
5. **File a Linear ticket (or stay quiet).**
   - If nothing warrants action, report **No actionable skill updates found** along with the harnesses checked, and stop without creating a ticket.
   - Otherwise, check open and recently closed/canceled tickets in Linear team `SKI` first—comment on an existing open audit ticket if it already tracks the same items, and skip ideas previously rejected unless upstream docs changed.
   - File one concise ticket in `SKI` using the `atl-shape` format (`Goal`, `Observable Outcomes`, `Guardrails / Out of Scope`, `Demo / How to Prove It`), grouping proposed changes under **Adopt**, **Delete / Simplify**, and **Compatibility** with source links. Return the ticket key and URL.
