---
name: atl-verify
description: Verifies code, config, or documentation changes through static checks, proof-of-behavior tests, and live walkthroughs, reporting observed evidence and gaps. Use when asked to verify, test, or prove a change, or before opening a PR.
---

# ATL Verify

Prove that a change satisfies its requirements through concrete, observed evidence before claiming it is done.

## Core Rule: Evidence Over Claims

- Never claim a check, test, or workflow passes unless you ran it against the **final state after your last edit** and observed the output.
- If a check or path cannot be verified in the current environment (missing credentials, external service, hardware/UI unavailable, no existing test harness), explicitly list it under **Unverified** with the reason. Never imply coverage you did not observe.
- Never weaken assertions, skip failing tests, or silence linters to make a check pass.

## Layered Approach

Use the repo's canonical lint, typecheck, build, test, and boot commands from `AGENTS.md`, manifests, and CI config—assume no language or tooling. Run every applicable layer, scaling depth to risk:

1. **Fast static checks.** Run formatting, linting, typechecking, compilation/build, and structural validation (e.g., frontmatter/YAML/JSON syntax, relative links, and cross-references).
2. **Proof-of-behavior tests.**
   - Anchor tests to `Observable Outcomes` and **public boundaries** (API handlers, CLI commands, exported interfaces, user workflows)—not private internals or over-mocked code.
   - **Repro-first for bugfixes**: whenever practical, reproduce the bug with a failing test or command *before* applying the fix, observe it fail for the expected reason, then re-run after the fix to prove it passes (if the fix is already applied, confirm the test fails against the base revision when practical).
   - Prefer existing test suites and seams over creating new harnesses.
   - For non-code changes (docs, skills, prompts, config), validate structure and walk through realistic scenarios instead of inventing synthetic unit tests.
3. **Live end-to-end walkthrough.**
   - Exercise the real changed behavior end-to-end following `Demo / How to Prove It` (run the built CLI, query the running endpoint, inspect rendered output, or walk the UI when browser/preview tools are appropriate).
   - Run walkthroughs only against local, dev, or sandbox environments—never trigger production or real external side effects; list those under **Unverified**.
   - Check key failure and edge paths alongside the happy path.

## Bounded Fixing

Diagnose root causes and fix cleanly, then re-run every check you report. Cap fix attempts at **3** per distinct failure class (**6** total); if still failing, stop and report the exact command, error output, and diagnosis (under `atl-ship`, this is a bail).

## Verification Report

Summarize results concisely so they can be dropped directly into a PR description or reply:

- **Outcome Coverage**: one line per `Observable Outcome` (when a ticket/spec exists), marked `Verified (<evidence>)` or `Unverified (<why>)`.
- **Checks & Tests**: exact command(s) run and observed result (pass/fail, relevant counts).
- **Walkthrough / Demo**: scenario(s) exercised and observed behavior.
- **Unverified**: anything that could not be verified and why (or `None`).
