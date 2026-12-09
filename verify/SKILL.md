---
name: verify
description: Verify code, config, or documentation changes through layered checks—static analysis, behavior-focused tests, and live walkthroughs—and report concrete observed evidence rather than assumptions. Use standalone before finishing work or as part of ship.
---

# Verify

Prove that a change satisfies its requirements through concrete, observed evidence before claiming it is done.

## Core Rule: Evidence Over Claims

- Never claim a check, test, or workflow passes unless you ran it against the **final state after your last edit** and observed the output.
- If a check or path cannot be verified in the current environment (missing credentials, external service, hardware/UI unavailable, no existing test harness), explicitly list it under **Unverified** with the reason. Never imply coverage you did not observe.
- Never weaken assertions, skip failing tests, or silence linters to make a check pass.

## Discover Repo Tooling First

Do not assume a language, test runner, or build tool. Read the target repo's `AGENTS.md`, `README`, manifest files, and CI config to find its canonical lint, typecheck, build, test, and boot commands.

## Layered Approach

Run every layer that applies, scaling depth to the risk and type of change:

1. **Fast static checks.** Run formatting, linting, typechecking, compilation/build, and structural validation (for docs, skills, or configs: frontmatter/YAML/JSON syntax, relative links, cross-references, and dead references).
2. **Proof-of-behavior tests.**
   - Anchor tests to acceptance criteria (`Observable Outcomes`) and **public boundaries** (API handlers, CLI commands, exported interfaces, user workflows)—not private implementation details or over-mocked internals.
   - **Repro-first for bugfixes**: whenever practical, reproduce the bug with a failing test or command *before* applying the fix, observe it fail for the expected reason, then re-run after the fix to prove it passes.
   - Prefer existing test suites and seams over creating new harnesses.
   - For non-code changes (docs, prompts, skills, config), validate structure and walk through realistic scenarios instead of inventing synthetic unit tests.
3. **Live end-to-end walkthrough.**
   - Exercise the real changed behavior end-to-end following the ticket's `Demo / How to Prove It` (run the built CLI, query the running endpoint, inspect rendered output, or walk the UI when browser/preview tools are appropriate).
   - Check key failure and edge paths alongside the happy path.

## Bounded Fixing

When verification fails, diagnose the root cause and fix it cleanly, then re-run affected layers. Cap fix attempts at **3** per distinct failure class; if still failing, stop and report the exact command, error output, and diagnosis.

## Verification Report

Summarize results concisely so they can be dropped directly into a PR description or reply:

- **Checks & Tests**: exact command(s) run and observed result (pass/fail, relevant counts).
- **Walkthrough / Demo**: scenario(s) exercised and observed behavior.
- **Unverified**: anything that could not be verified and why (or `None`).
