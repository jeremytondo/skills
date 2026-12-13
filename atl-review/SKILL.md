---
name: atl-review
description: Runs fresh-context, risk-tiered cross-model code and verification review against the requirements, reporting explicit Fix or Won't fix dispositions. Use when asked for a fresh-context or cross-model review of a branch, diff, or PR, or as part of atl-ship.
---

# ATL Review

Audit a change from a cold perspective using cross-model delegation scaled to risk, checking both code quality and verification quality.

If another agent launched you as a reviewer, review directly with your assigned lens and return findings. Do not delegate further or edit code.

## Risk-Based Tiers

Choose the smallest tier that fits the cumulative risk. For a behavior spanning tickets or PRs, use at least Default and review the combined build once per round.

- **Trivial (skip delegation)**: typos, tiny isolated doc/comment tweaks, or obvious one-line changes with negligible risk. Do a skeptical re-read of the diff and move on.
- **Default (1–2 parallel cold reviewers)**: standard features, bugfixes, refactors, and config/skill changes:
  1. **Full-Scope Holistic** *(cross-family from Builder)*: end-to-end review of requirements coverage, correctness, edge cases, failure modes, verification/test quality, **and simplicity/over-engineering** (explicitly checking what can be deleted, inlined, or simplified).
  2. **Simplicity & Maintainability** *(optional, same or alternate approved family)*: add in parallel for multi-file features, new abstractions, or refactors where over-engineering is a real risk.
- **High-risk (3 parallel cold reviewers)**: auth/security, schemas or data migrations, concurrency/state machines, public API contracts, data integrity, or large cross-cutting changes:
  1. **Full-Scope Holistic** *(cross-family from Builder)*: reviews the entire change end-to-end (requirements, logic, architecture, edge cases, failure modes, and verification quality) so the alternate model family always sees the whole picture.
  2. **Adversarial & Security** *(fresh cold context)*: deep-dive on trust boundaries, auth/permissions, validation/injection, race conditions, state transitions, data integrity, failure/recovery paths, unsafe defaults, and brittle or over-mocked tests.
  3. **Simplicity & Maintainability** *(fresh cold context)*: dedicated anti-over-engineering audit checking for unnecessary abstractions, premature generalization, indirection, dead/duplicated code, bloated diffs, and whether the same requirements can be met with simpler, more direct code.

## Model Roster & Cross-Family Delegation

Resolve the latest **Astra** via Codex (`codex`), **Opus** via Claude (`claudeAgent`), and **Gemini Neon** via Antigravity (`antigravity`) at **high** effort or thought level via `orchestrator_capabilities` once per thread. Use only these models unless explicitly overridden. Never hardcode versions or invoke provider CLIs.

Select only the lenses required by the tier. Base the choice on the **actual Builder**. The Holistic reviewer must come from a different family. Opus and Sonnet both count as Claude.

| Builder family | Holistic | Adversarial & Security | Simplicity & Maintainability |
| --- | --- | --- | --- |
| OpenAI (Astra) | Opus | Gemini Neon | Astra |
| Claude | Astra | Gemini Neon | Opus |
| Gemini | Opus | Astra | Gemini Neon |

For standalone reviews with an unknown Builder, use the Claude row and disclose that cross-family coverage is unconfirmed. If a selection is unavailable, report it. Never silently switch or claim cross-family coverage you could not obtain.

Launch each reviewer via a new `delegate_task` (`role: "review"`, `isolation: "shared"`, async for parallel lenses). Never reuse an existing thread for a review or re-check.

## Cold Review Brief

Each reviewer starts cold: no parent conversation history, no implementer rationale, and no leading framing. Provide only:

1. **Requirements**: the original goal and all included tickets or user acceptance criteria verbatim.
2. **Scope**: the full diff from the original base to the verified head, checkout path, proposed merge order and location of any verification report. Ask reviewers to map requirements to the diff and tests independently before reading the report. Treat its conclusions as claims to check.
3. **Lens**: their assigned focus. Have the Holistic reviewer check interactions between changes, safety at each merge and whether earlier dismissals still hold. Every lens checks code quality. Holistic and Adversarial also check whether the tests and evidence prove the outcomes at public boundaries.
4. **Bounds & Output**: instruct the reviewer to inspect directly without delegating or editing, and return prioritized findings (`Critical`, `Major`, `Minor`) with file/line references, failure mode, and suggested fix (or state that no material issues were found).

## Evaluate and Disposition

Treat reviewer feedback as **evidence to evaluate**, not instructions to obey. Check every finding against the codebase and requirements, and assign each material finding one disposition:

- **Fix**: valid defect, risk, missing requirement, or clear simplification.
- **Won't fix**: inaccurate, out of scope, stylistic churn, or worse tradeoff (with a brief technical rationale).

- Edit only when you own the change (e.g., inside `atl-ship`) or the user asks; otherwise report dispositions without editing. When orchestrating, you may apply small, localized fixes directly and route non-trivial or worktree fixes back to a Builder subagent. After editing, re-run `atl-verify` (with a fresh Verifier subagent when orchestrating) before moving on.
- Surface any `Critical` finding marked `Won't fix` verbatim in the PR and Linear summary for human review.

## Review Rounds

- Allow up to **3 rounds**, counting the initial review as round 1. Parallel reviewers on the same build count as one round. For each re-check, give fresh reviewers the updated diff, verification evidence and prior findings with dispositions to challenge.
- Start another round only to address **Critical** or **Major** findings. Minor findings alone never trigger another round. Stop early and report blockers if repeated fixes make no progress.
- For **High-risk** changes only, allow a **fourth and final round** if round 3 confirmed earlier fixes and fewer blockers remain than after round 2. Focus this round on the remaining blockers, their fixes and possible regressions.
- If blockers remain at the limit, stop and report them. Hold the merge recommendation.

## Review Summary

Summarize the review for the PR or reply. For related changes, give one reasoned merge recommendation for the reviewed revisions and order. Hold if required evidence is missing or stale, or material findings remain open.

- **Tier & Reviewers**: tier chosen, actual model and effort per lens, and any gaps in cross-family coverage.
- **Dispositions**: bulleted list of material findings with `Fix` or `Won't fix` and a one-line rationale (or `No material findings`).
