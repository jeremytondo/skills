---
name: atl-verify
description: Verifies code, config, or documentation changes through static checks, proof-of-behavior tests, and live walkthroughs, reporting observed evidence and gaps. Use when asked to verify, test, or prove a change, or before opening a PR.
---

# ATL Verify

Prove that a change satisfies its requirements through observed evidence before claiming it is done.

## Execution Mode

- **When delegated as a Verifier subagent (e.g., from `atl-ship`):** run directly, cold, and **read-only**—never edit repo code or delegate further. Run every applicable layer against the target checkout/worktree and return the Verification Report (including exact failing commands, output, and diagnosis so the orchestrator can route fixes back to the Builder).
- **When orchestrating** (standalone or in `atl-ship`), launch one fresh, read-only Verifier per pass (`delegate_task`, `role: "test"`, `isolation: "shared"`). For standalone checks, run directly if delegation is unavailable or the user asks to verify and fix inline. Disclose inline verification.

## Choosing the Verifier

Use the latest approved model at **high** effort. Resolve IDs and options via `orchestrator_capabilities` once per thread. Honor explicit overrides and report unavailable selections without silently substituting another model.

- **Routine** — Use **Sonnet** via Claude (`claudeAgent`) for established checks, reproducible bugs, and walkthroughs with clear expected results. This includes Opus builds. Sonnet is a different model in the same Claude family.
- **Complex** — When proof requires devising a new test strategy, reproducing an intermittent race, or reconciling conflicting evidence, choose a different family from the actual Builder. Use **Opus** via Claude for OpenAI builds and **Astra** via Codex (`codex`) otherwise. Choose directly when complexity is clear up front. Escalate a routine pass once if evidence remains ambiguous. Send ordinary failures to the Builder.
- **Other Builders** — If Sonnet built the change, use Astra even for routine checks. If the Builder is unknown, use Sonnet for routine checks and Astra for complex ones. Disclose that independence is unconfirmed in that case.

## Core Rule: Evidence Over Claims

- Check the target checkout's HEAD and working tree before and after verification when using Git. If the expected commit differs, unexpected edits are present, or the target changes during checks, report the mismatch and withhold a pass until the intended state is verified.
- Never claim a check, test, or workflow passes unless you ran it against the **final state after your last edit** and observed the output.
- If a check or path cannot be verified in the current environment (missing credentials, external service, hardware/UI unavailable, no existing test harness), list it under **Unverified** with the reason. Never imply coverage you did not observe.
- Never weaken assertions, skip failing tests, or silence linters to make a check pass.

## Isolate test processes

Give each run its own temporary files and endpoints. Capture each child’s handle or PID at launch and arrange cleanup immediately, including on failure or timeout. Stop only children you started and can still identify. Never kill by name or pattern (`pkill`, `killall`) or stop an existing service to free a port. If ownership is unclear, leave the process running and report it.

## Layered Approach

Use the repo's canonical lint, typecheck, build, test, and boot commands from `AGENTS.md`, manifests, and CI config. Do not assume a language or tooling. Run every applicable layer, scaling depth to risk:

1. **Fast static checks.** Run formatting, linting, typechecking, compilation/build, and structural validation (e.g., frontmatter/YAML/JSON syntax, relative links, and cross-references).
2. **Proof-of-behavior tests.**
   - Tie tests to `Observable Outcomes` and **public boundaries** (API handlers, CLI commands, exported interfaces, user workflows), not private internals or over-mocked code.
   - **Repro-first for bugfixes**: capture a failing test or command before fixing (or confirm it fails on the base revision if already fixed), then re-run to confirm it passes.
   - Prefer existing test suites and seams over creating new harnesses.
   - For non-code changes (docs, skills, prompts, config), validate structure and walk through realistic scenarios instead of inventing synthetic unit tests.
3. **Live end-to-end walkthrough.**
   - Exercise the real changed behavior end-to-end following `Demo / How to Prove It` (run the built CLI, query the running endpoint, inspect rendered output, or walk the UI when browser/preview tools are appropriate).
   - Run walkthroughs only against local, dev, or sandbox environments. Never trigger production or real external side effects; list those under **Unverified**.
   - Follow the change through downstream callers, including failures and edge cases. For related changes, run the shared demo on the combined build. Check new and released components together when they can ship separately.

## Mac VM checks

Skip unrelated work without Mac discovery. For relevant work run `atelier mac test-requirements --json` from the checkout root at the **head being verified**. Only a successful result of JSON `null` leaves relevance to the project and task. A missing CLI, unknown command, missing RPC (`not_found`) or incompatible revision blocks the affected checks. Report the need for revision 13 for preflight or revision 14 for Jump Desktop on the CLI, coordinator and selected Mac. Retry only those checks after upgrade. Confirm any established choice is in the diff or already tracked. Report missing decisions, invalid configuration and drift from the required app, signing identity or checks promptly.

When VM testing applies, follow `atelier skill show mac-test`. Repeat `atelier --request-timeout 40s api call mac_test.preflight 'JSON' --json` with current requirements, trusted app metadata and `artifact_sha256` when known. Check `denials` by ZIP hash. A prior denial blocks that build on that image. Investigate regressions before seeking renewal. A different signed build still requires all live checks. Pin the selected host, digest and permission mode. Verify the signed build and actual protected actions on a fresh clone, including every required `app_NAME` result, task behavior and cleanup. Report unexpected prompts, runtime mismatches and blockers immediately. Leave the existing request and private Jump Desktop readiness notice with the Orchestrator. Never open controls, connect a viewer, take over, grant consent, capture consent screens, substitute clean or start a second request. Continue independent checks and mark blocked outcomes **Unverified**. Resume after owner action with fresh preflight on the pinned host. Require a ready image with the expected identity and checks. For an owner refresh, also confirm the digest changed. Verify any known expected digest. A vanished request alone cannot establish success. Omit destinations, links, device and attempt IDs, credentials, input and consent material from evidence.

## Bounded Fixing

When authorized to edit (standalone mode when the user asks to fix failures), diagnose root causes and fix cleanly, then re-run every check you report. Cap fix attempts at **3** per distinct failure class (**6** total); if still failing, stop and report the exact command, error output, and diagnosis. When running as a delegated read-only Verifier, never edit—stop on failure and return the exact command, error output, and diagnosis.

## Verification Report

Summarize results briefly so they can be dropped directly into a PR description or reply:

- **Verified state** — Record the checked SHA, intended local edits, Verifier model and any escalation or limits on independence. For combined builds, confirm and list the base and each included head.
- **Outcome Coverage**: one line per outcome, including any shared goal, marked `Verified (<evidence>)` or `Unverified (<why>)`.
- **Checks & Tests**: exact command(s) run and observed result (pass/fail, relevant counts).
- **Walkthrough / Demo**: scenario(s) exercised and observed behavior.
- **Unverified**: anything that could not be verified and why (or `None`).
