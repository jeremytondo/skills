---
name: atl-review
description: Runs fresh-context, risk-tiered cross-model code and verification review against the requirements, reporting explicit Fix or Won't fix dispositions. Use when asked for a fresh-context or cross-model review of a branch, diff, or PR, or as part of atl-ship.
---

# ATL Review

Audit a change from a cold perspective using cross-model delegation scaled to risk, checking both code quality and verification rigor.

If another agent launched you as a reviewer, review directly with your assigned lens and return findings—do not delegate further or edit code.

## Risk-Based Tiers

Choose the smallest tier that matches the change's blast radius:

- **Trivial (skip delegation)**: typos, tiny isolated doc/comment tweaks, or obvious one-line changes with negligible risk. Do a skeptical re-read of the diff and move on.
- **Default (1 cross-model reviewer)**: standard features, bugfixes, refactors, and config/skill changes. Launch one fresh-context reviewer from a **different model family** covering all lenses below.
- **High-risk (parallel specialized lenses)**: auth/security, schemas or data migrations, concurrency/state machines, public API contracts, data integrity, or large cross-cutting changes. Launch **2–3** fresh-context reviewers in parallel:
  1. **Correctness & Simplicity** — requirements coverage, logic bugs, regressions, edge cases, unnecessary complexity or over-engineering.
  2. **Security & Adversarial** — trust boundaries, auth/permissions, validation/injection, failure modes, race conditions, unsafe defaults.
  3. **Independent Verifier** *(optional)* — scrutinizes test quality, probes untested edge cases, and independently verifies key claims.

## Cross-Model Delegation

- Choose reviewers by **model-family diversity** (e.g., Claude, GPT/Codex, Gemini)—never hardcode model version strings or shell out to provider CLIs.
- In T3 Code, call `orchestrator_capabilities` once to inspect available providers and models, then launch each reviewer via `delegate_task` (`role: "review"`, async so parallel lenses run concurrently).
- **Fallback**: if the user requested a specific provider or model that is unavailable, stop and report it rather than silently switching. Otherwise, if no alternate model family is available, run a fresh-context subagent on the current provider where harness rules permit—or a structured cold self-review—and explicitly note the missing cross-model coverage in the review summary.

## Cold Review Brief

Each reviewer starts cold: no parent conversation history, no implementer rationale, and no leading framing. Provide only:

1. **Requirements**: the original Linear ticket or user acceptance criteria verbatim.
2. **Scope**: how to inspect the diff (base ref / branch / changed files) and the verification report produced so far, labeled as claims to independently verify.
3. **Lens**: their assigned focus. Every lens audits **both** code quality and verification rigor (do the tests and Outcome Coverage mapping actually prove every acceptance criterion at public boundaries rather than mocking away reality?).
4. **Bounds & Output**: instruct the reviewer to inspect directly without delegating or editing, and return prioritized findings (`Critical`, `Major`, `Minor`) with file/line references, concrete failure mode, and brief recommendation—or an explicit statement that no material issues were found.

## Evaluate and Disposition

Treat reviewer feedback as **evidence to evaluate**, not instructions to obey. Check every finding against the codebase and requirements, and assign each material finding one disposition:

- **Fix**: valid defect, risk, missing requirement, or clear simplification.
- **Won't fix**: inaccurate, out of scope, stylistic churn, or worse tradeoff—with a concise technical rationale.

Apply accepted fixes yourself only when you own the change (e.g., inside `atl-ship`) or when the user asks; otherwise report dispositions without editing. Surface any `Critical` finding marked `Won't fix` verbatim in the PR and Linear summary so a human reviews the call. After editing, re-run the `atl-verify` skill (or re-verify the final state directly if `atl-verify` is unavailable).

Cap review-fix cycles at **2 rounds** (only run round 2 when fixes are non-trivial or introduce new risk; include round-1 findings and dispositions in the round-2 brief so the fresh reviewer can challenge them). If material issues remain unresolved after round 2, stop and report them (under `atl-ship`, this is a bail).

## ATL Review Summary

Report a compact disposition summary suitable for a PR description or reply:

- **Tier & Reviewers**: tier chosen, lenses run, and model family/families used (or fallback noted).
- **Dispositions**: bulleted list of material findings with `Fix` or `Won't fix` and a one-line rationale (or `No material findings`).
