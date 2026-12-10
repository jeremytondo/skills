---
name: atl-review
description: Runs fresh-context, risk-tiered cross-model code and verification review against the requirements, reporting explicit Fix or Won't fix dispositions. Use when asked for a fresh-context or cross-model review of a branch, diff, or PR, or as part of atl-ship.
---

# ATL Review

Audit a change from a cold perspective using cross-model delegation scaled to risk, checking both code quality and verification quality.

If another agent launched you as a reviewer, review directly with your assigned lens and return findings. Do not delegate further or edit code.

## Risk-Based Tiers

Choose the smallest tier that fits the change's risk:

- **Trivial (skip delegation)**: typos, tiny isolated doc/comment tweaks, or obvious one-line changes with negligible risk. Do a skeptical re-read of the diff and move on.
- **Default (1–2 parallel cold reviewers)**: standard features, bugfixes, refactors, and config/skill changes:
  1. **Full-Scope Holistic** *(cross-family from Builder)*: end-to-end review of requirements coverage, correctness, edge cases, failure modes, verification/test quality, **and simplicity/over-engineering** (explicitly checking what can be deleted, inlined, or simplified).
  2. **Simplicity & Maintainability** *(optional, same or alternate approved family)*: add in parallel for multi-file features, new abstractions, or refactors where over-engineering is a real risk.
- **High-risk (3 parallel cold reviewers)**: auth/security, schemas or data migrations, concurrency/state machines, public API contracts, data integrity, or large cross-cutting changes:
  1. **Full-Scope Holistic** *(cross-family from Builder)*: reviews the entire change end-to-end (requirements, logic, architecture, edge cases, failure modes, and verification quality) so the alternate model family always sees the whole picture.
  2. **Adversarial & Security** *(fresh cold context)*: deep-dive on trust boundaries, auth/permissions, validation/injection, race conditions, state transitions, data integrity, failure/recovery paths, unsafe defaults, and brittle or over-mocked tests.
  3. **Simplicity & Maintainability** *(fresh cold context)*: dedicated anti-over-engineering audit checking for unnecessary abstractions, premature generalization, indirection, dead/duplicated code, bloated diffs, and whether the same requirements can be met with simpler, more direct code.

## Model Roster & Cross-Family Delegation

- **Approved reviewer roster**: latest **Gemini Neon** via Antigravity (`antigravity`, **high** thought level) and latest **Opus** via Claude (`claudeAgent`, **high** effort). Resolve exact model IDs via `orchestrator_capabilities` once per thread; never hardcode model version strings or shell out to provider CLIs.
- **Allowlist only**: never use or fall back to OpenAI/Codex or any other unlisted provider unless the user explicitly asks for it.
- **Cross-family rule**: anchor diversity to the **Builder's/implementer's** model family, **not** the orchestrator/parent thread's model. At least one reviewer—always the **Full-Scope Holistic** reviewer—must be from a different approved family than the Builder; additional reviewers may share the Builder's or orchestrator's family as long as each runs in a fresh cold context.
  - When the Builder is **Opus** (the default in `atl-ship`): run **Full-Scope Holistic** on **Gemini Neon (high)**, and run **Adversarial & Security** and **Simplicity & Maintainability** on **Opus (high)**.
  - When the Builder is **Gemini Neon**: flip the roles—**Full-Scope Holistic** on **Opus (high)**, and additional lenses on **Gemini Neon (high)** (or **Opus (high)**).
- **Delegation**: launch each reviewer via a new `delegate_task` (`role: "review"`, async so parallel lenses run concurrently; never reuse an existing thread via `t3_thread_send`). For worktree branches, run with `isolation: "shared"` and pass the worktree path and `<base>..<branch>` diff ref.
- **Fallback**: never silently substitute an unavailable user-requested provider/model or an unapproved provider; stop and report it. Only if the alternate approved family is unavailable (and not explicitly requested), run fresh cold-context reviewer(s) on the remaining approved family and note the missing cross-model coverage in the summary.

## Cold Review Brief

Each reviewer starts cold: no parent conversation history, no implementer rationale, and no leading framing. Provide only:

1. **Requirements**: the original Linear ticket or user acceptance criteria verbatim.
2. **Scope**: how to inspect the diff (`<base>..<branch>`, changed files, and worktree path if applicable) and the verification report produced so far, labeled as claims to independently verify.
3. **Lens**: their assigned focus. Every lens audits code quality within its scope, and the Holistic/Adversarial lenses also audit verification quality (do the tests and Outcome Coverage mapping actually prove every acceptance criterion at public boundaries rather than mocking away reality?).
4. **Bounds & Output**: instruct the reviewer to inspect directly without delegating or editing, and return prioritized findings (`Critical`, `Major`, `Minor`) with file/line references, failure mode, and suggested fix (or state that no material issues were found).

## Evaluate and Disposition

Treat reviewer feedback as **evidence to evaluate**, not instructions to obey. Check every finding against the codebase and requirements, and assign each material finding one disposition:

- **Fix**: valid defect, risk, missing requirement, or clear simplification.
- **Won't fix**: inaccurate, out of scope, stylistic churn, or worse tradeoff (with a brief technical rationale).

- Edit only when you own the change (e.g., inside `atl-ship`) or the user asks; otherwise report dispositions without editing. When orchestrating, you may apply small, localized fixes directly and route non-trivial or worktree fixes back to a Builder subagent. After editing, re-run `atl-verify` (with a fresh Verifier subagent when orchestrating) before moving on.
- Surface any `Critical` finding marked `Won't fix` verbatim in the PR and Linear summary for human review.
- Cap review-fix cycles at **2 rounds**. Skip round 2 if fixes are trivial; when running round 2, include round-1 findings and dispositions so the fresh reviewer can challenge them. If material issues remain after round 2, stop and report them.

## Review Summary

Report a short disposition summary suitable for a PR description or reply:

- **Tier & Reviewers**: tier chosen, lenses run, and model family/families used (or fallback noted).
- **Dispositions**: bulleted list of material findings with `Fix` or `Won't fix` and a one-line rationale (or `No material findings`).
