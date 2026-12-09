---
name: ship
description: Autonomously execute one or more Linear tickets from analysis through implementation, layered verification, tiered cross-model review, pull request creation, and Linear status updates. Use for walk-away implementation of shaped tickets.
---

# Ship

Execute one or more Linear tickets end-to-end—scaling ceremony to the task—and deliver verified, reviewed pull request(s) with clear evidence.

Composes [`verify`](../verify/SKILL.md) for verification and [`review`](../review/SKILL.md) for cross-model code review.

## Flow

```text
Analyze → Plan → Build → Verify → Tiered Review → Decide/Fix → Re-verify → PR
```

Skip unnecessary ceremony on simple work. A small, contained bugfix needs a reproduction, a clean fix, verification, and a light check—not a design memo or multi-reviewer panel. Reserve thorough planning, deep walkthroughs, and multi-lens review for complex, risky, or cross-cutting tickets.

## Multi-Ticket Strategy

When given multiple Linear tickets, inspect all of them and their `blockedBy` relations before writing code:

- **External blockers**: if a ticket is blocked by an open prerequisite outside the requested set, skip it and report the unmet dependency.
- **Independent tickets**: run each from a clean base branch in a fresh context with an isolated checkout so branches and context never bleed across tickets. In T3 Code, dispatch independent `delegate_task` children (`isolation: "worktree"`) before making commits in the parent checkout—since worktree delegation branches from the parent commit. Either authorize each child to run [`review`](../review/SKILL.md) or run [`review`](../review/SKILL.md) from the parent once the child returns. Each child reports its PR URL, head SHA, and check/review state; do not poll—let async completions wake you.
- **Dependent tickets (`blockedBy`)**: execute sequentially in dependency order. Stack each branch on top of its prerequisite branch and target that prerequisite branch as the PR base. If a prerequisite stops on a hard blocker, do not start its dependents.
- **Single ticket**: execute directly in the current checkout when it is already on a clean, appropriate base; otherwise branch cleanly first.

## Execution

1. **Analyze and claim.** Read the Linear ticket, its comments, and linked context. Link the issue to the thread when supported (e.g., T3 Code `link_issue`) and move it to the team's in-progress state (if no matching state exists, note it and continue). Read the target repo's `AGENTS.md` and relevant code to learn local conventions and canonical build, test, and boot commands.
2. **Plan proportionally.** Confirm a minimal approach that satisfies every item in `Observable Outcomes` and respects `Guardrails / Out of Scope`. For non-trivial work, identify the affected boundaries and verification seams before editing.
3. **Build (repro-first for bugfixes).** For bugfixes, capture a failing reproduction test or command before editing when practical so you prove the fix catches the bug. Implement cleanly following existing repository patterns and keep diffs tightly scoped—avoid unrelated refactors or speculative abstractions.
4. **Verify.** Follow [`verify`](../verify/SKILL.md): run fast static checks, behavior-focused tests (including re-running any bugfix repro against the final change), and a live walkthrough matching `Demo / How to Prove It`.
5. **Review and refine.** Follow [`review`](../review/SKILL.md): choose a review tier by risk, run fresh-context cross-model review when warranted, evaluate findings with authorial judgment, apply accepted fixes directly, and **re-verify** after your final edit.
6. **Publish PR and update Linear.**
   - Push the branch and open the PR using the harness's native PR tools when available (e.g., T3 Code `pull_request_create`, which pushes and links automatically) or `gh` (linking the PR to the thread afterward).
   - Write a high-signal PR description containing:
     - **Summary**: what changed, why, and the Linear ticket reference.
     - **Decisions**: reasonable implementation choices or assumptions made autonomously.
     - **Verification**: exact commands/walkthroughs run, observed outcomes, and anything explicitly unverified.
     - **Review Dispositions**: review tier and model diversity used, fixes applied, and declined findings with rationale.
     - **Stack / Merge Order**: when part of dependent PRs, the base branch and merge sequence.
   - Comment on the Linear ticket with a concise summary (PR link, key decisions, verification status, and merge order if stacked) and move it to the team's in-review state (or report if unavailable and continue).
7. **CI and PR feedback (no manual polling).**
   - Never run manual polling loops (`sleep`, `gh --watch`, or shell loops).
   - Launch or advance all eligible tickets before ending your turn to wait on watches. Collect each child PR's reported check/review state and link or watch child PRs from the parent thread.
   - In T3 Code, when acting as a top-level thread and CI checks or reviews are pending, call `watch_pull_request` and end your turn to wait reactively. (Delegated children never watch; they return their PR URL, head SHA, and current state to the parent.)
   - On failed CI checks, diagnose the failure, fix cleanly, re-verify, and push (within the verification/CI fix cap). On PR review feedback, evaluate each comment like any review finding: batch accepted fixes, re-verify, push, and reply with dispositions (within the post-PR review cap). Unwatch before handing back to the user once checks pass and feedback is clean, or when a loop cap is reached.

## Walk-Away Guardrails

### Decide vs. Bail

- **Decide and keep moving** on ordinary implementation choices (internal structure, naming, minor copy/UI details, conventional defaults). Record notable choices in the PR description.
- **Bail** (stop cleanly—or open a **draft PR** preserving completed work and detailing the blocker) only on hard blockers:
  - Missing credentials, secrets, or environment access you cannot obtain
  - Destructive, irreversible, or contradictory product requirements where guessing risks material harm
  - Broken upstream infrastructure or failing baseline checks outside your scope
  - Hitting a loop cap without convergence

### Hard Loop Caps

Never silently restart a loop after hitting its bound:

- **Verification / CI fixes**: max **3** targeted attempts per distinct failure class.
- **Pre-PR cross-model review rounds**: max **2** rounds.
- **Post-PR review feedback rounds**: max **2** rounds after opening the PR.

When a cap is hit, stop, preserve a clean committed state (or draft PR), and report the exact remaining failure or open findings.
