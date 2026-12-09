---
name: atl-ship
description: Executes one or more shaped Linear tickets end-to-end through implementation, layered verification, tiered cross-model review, PR creation, and Linear updates. Use only when explicitly asked to ship or autonomously implement Linear tickets into PRs.
---

# ATL Ship

Execute Linear ticket(s) end-to-end and deliver verified, reviewed pull request(s) with clear evidence.

## Flow

```text
Analyze → Plan → Build → Verify → Tiered Review → Decide/Fix → Re-verify → PR
```

Skip unnecessary ceremony on simple work. A small, contained bugfix needs a reproduction, a clean fix, verification, and a light check—not a design memo or multi-reviewer panel. Reserve thorough planning, deep walkthroughs, and multi-lens review for complex, risky, or cross-cutting tickets.

## Multi-Ticket Strategy

When given multiple Linear tickets, inspect all of them and their `blockedBy` relations before writing code:

- **External blockers**: skip any ticket blocked by an open prerequisite outside the requested set and report the unmet dependency.
- **Independent units**: treat each standalone ticket—and each self-contained `blockedBy` chain—as one unit. While the parent checkout's `HEAD` is on the intended clean base branch (before starting any stacked work in the parent), dispatch independent units via T3 Code `delegate_task` (`isolation: "worktree"`), capping concurrency (e.g., up to 3 children at a time). In each child's `task`, invoke `$atl-ship` / `/atl-ship` explicitly **and** include a self-contained contract so it still holds if the skill is not loaded: verbatim ticket text, base branch and PR base, permission to delegate review (no further ticket fan-out), the loop caps and bail/safety rules, no PR watching or merging, and required return fields (PR URL, head SHA, check/review state, bail status, and Unverified list).
- **Dependent tickets (`blockedBy`)**: execute a chain sequentially in dependency order (in the parent or one dedicated worktree), stacking each branch on its prerequisite branch and targeting that branch as the PR base. If a prerequisite bails, do not start its dependents.
- **Single ticket**: work directly in the current checkout when it is already on a clean, appropriate base; otherwise branch cleanly first.

## Execution

1. **Analyze and claim.** Read the ticket, comments, and linked context. Link the issue (`link_issue` when supported) and move it to the team's in-progress state (if any workflow state is missing, note it and continue). Read the repo's `AGENTS.md` and relevant code.
2. **Plan proportionally.** Confirm a minimal approach covering `Observable Outcomes` and respecting `Guardrails / Out of Scope`. If an unshaped ticket lacks explicit outcomes or a demo, derive minimal ones and record them under **Decisions** (bail only if product intent is genuinely ambiguous). For non-trivial work, identify affected boundaries and verification seams first.
3. **Build.** For bugfixes, capture a failing reproduction before editing when practical. Keep diffs tightly scoped to existing patterns.
4. **Verify.** Use the `atl-verify` skill with `Demo / How to Prove It` as the walkthrough (if unavailable, run the repo's static checks, boundary tests, and walkthrough, reporting observed evidence and anything unverified).
5. **Review.** Use the `atl-review` skill (if unavailable, run a fresh-context cross-model review scaled to risk and re-verify after fixes).
6. **Publish PR and update Linear.**
   - Open the PR with the harness's native PR tool (else `gh`, then link it).
   - Write a high-signal PR description:
     - **Summary**: what changed, why, and the Linear ticket reference.
     - **Decisions**: autonomous implementation choices or assumptions.
     - **Verification**: `atl-verify`'s report, including anything unverified.
     - **Review**: `atl-review`'s summary (tier, model families, dispositions).
     - **Stack / Merge Order**: base branch and merge sequence when stacked.
   - Comment on the Linear ticket with a concise summary (PR link, key decisions, verification status, and merge order if stacked) and move it to the team's in-review state.
7. **CI and PR feedback.**
   - Never poll (`sleep`, `gh --watch`, or loops). Launch or advance all eligible tickets first; from the top-level thread, call `watch_pull_request` on each PR with pending checks or reviews (including child PRs) and end your turn. Without a watch tool, report the PR URL and pending state and hand back. Unwatch before handing back once checks pass and feedback is clean, or on a bail.
   - **Failed CI**: diagnose, fix, re-verify, push, and refresh PR verification evidence (within the fix cap). For a child PR, dispatch a fresh `delegate_task` (`isolation: "worktree"`) on that PR's branch with the failure, remaining cap budget, and child contract.
   - **Review comments**: evaluate like any review finding; batch accepted fixes, re-verify, push, reply with dispositions, and refresh PR Verification/Review sections (within the post-PR cap; use a fresh worktree child for child PRs).

## Walk-Away Guardrails

- **Action boundaries**: never merge PRs, push to the default branch, or force-push shared branches.
- **Decide and continue** on ordinary implementation choices (naming, internal structure, minor copy/UI details, conventional defaults) and note them in the PR.
- **Bail** = open a **draft PR** preserving completed work (or stop at a clean commit if nothing is ready to push), stating the blocker and exact remaining failures or open findings. Bail only on:
  - Missing credentials, secrets, or environment access you cannot obtain
  - Destructive, irreversible, or contradictory product requirements where guessing risks material harm
  - Broken upstream infrastructure or failing baseline checks outside your scope
  - Hitting any loop cap: max **3** fix attempts per distinct failure class (**6** total across `atl-verify` / CI), max **2** pre-PR review rounds (`atl-review`), or max **2** post-PR feedback rounds.
