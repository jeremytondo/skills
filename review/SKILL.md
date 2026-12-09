---
name: review
description: Run fresh-context, tiered cross-model code and verification review scaled by risk, then evaluate findings with explicit Fix or Won't Fix dispositions. Use standalone on a branch, diff, or PR, or as part of ship.
---

# Review

Audit a change from a cold perspective using cross-model delegation scaled to risk, checking both code quality and verification rigor.

## Risk-Based Tiers

Choose the smallest tier that matches the change's blast radius:

- **Trivial (skip delegation)**: typos, tiny isolated doc/comment tweaks, or obvious one-line changes with negligible risk. Do a quick cold self-check of the diff and move on.
- **Default (1 cross-model reviewer)**: standard features, bugfixes, refactors, and config/skill changes. Launch one fresh-context reviewer from a **different model family** covering correctness, simplicity, edge cases, and verification rigor.
- **High-risk (parallel specialized lenses)**: auth/security, schemas or data migrations, concurrency/state machines, public API contracts, data integrity, or large cross-cutting changes. Launch **2–3** fresh-context reviewers in parallel:
  1. **Correctness & Simplicity** — requirements coverage, logic bugs, regressions, edge cases, unnecessary complexity or over-engineering.
  2. **Security & Adversarial** — trust boundaries, auth/permissions, validation/injection, failure modes, race conditions, unsafe defaults.
  3. **Independent Verifier** *(optional)* — scrutinizes test quality, probes untested edge cases, and independently verifies key claims.

## Cross-Model Delegation

- Choose reviewers by **model-family diversity**, not hardcoded model version strings or provider CLI invocations (for example, pair Claude with OpenAI/Codex or Gemini, Gemini with Claude or OpenAI/Codex, OpenAI/Codex with Claude or Gemini).
- In T3 Code, call `orchestrator_capabilities` once to inspect available providers and models, then launch each reviewer via `delegate_task` with `role: "review"` in async mode so parallel lenses run concurrently. Wait for async completions—never poll.
- **Fallback**: if the user requested a specific provider or model that is unavailable, stop and report it rather than silently switching. Otherwise, if no alternate model family is available in the environment, run a fresh-context subagent on the current provider where harness rules permit—or perform a structured cold self-review—and explicitly note the missing cross-model coverage in the review summary.

## Cold Review Brief

Each reviewer starts with **no parent conversation history** so they evaluate cold against the source of truth. Provide only:

1. **Requirements**: the original Linear ticket or user acceptance criteria verbatim.
2. **Scope**: how to inspect the diff (base ref / branch / changed files) and the verification evidence produced so far.
3. **Lens**: their assigned focus area, explicitly auditing **both** code quality (correctness, regressions, simplicity, risk) **and** verification rigor (whether tests/checks actually prove the acceptance criteria at public boundaries rather than mocking away reality).
4. **Output format**: prioritized findings (`Critical`, `Major`, `Minor`) with file/line references, concrete failure mode, and brief recommendation—or an explicit statement that no material issues were found.

Do not include implementer rationalizations or leading prompts.

## Evaluate and Disposition

Treat reviewer feedback as **evidence to evaluate**, not instructions to obey. Check every finding against the codebase and requirements, and assign each material finding one disposition:

- **Fix**: valid defect, risk, missing requirement, or clear simplification. Apply accepted fixes yourself (avoid delegating small fixes) and re-run [`verify`](../verify/SKILL.md) against the final state.
- **Won't fix**: inaccurate, out of scope, stylistic churn, or worse tradeoff—with a concise technical rationale.

Cap review-fix cycles at **2 rounds** (only run a second round when fixes are non-trivial or introduce new risk). If material issues remain unresolved after round 2, stop and escalate to the user.

## Review Summary

Report a compact disposition summary suitable for a PR description or reply:

- **Tier & Reviewers**: tier chosen, lenses run, and model family/families used (or fallback noted).
- **Dispositions**: bulleted list of material findings with `Fix` or `Won't fix` and a one-line rationale (or `No material findings`).
