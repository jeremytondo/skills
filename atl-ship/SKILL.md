---
name: atl-ship
description: Executes one or more shaped Linear tickets end-to-end through implementation, layered verification, tiered cross-model review, PR creation, and Linear updates. Use only when explicitly asked to ship or autonomously implement Linear tickets into PRs.
disable-model-invocation: true
---

# ATL Ship

Execute Linear ticket(s) end-to-end using a **single flat orchestrator** pattern and deliver verified, reviewed pull request(s) with clear evidence.

## Orchestrator Pattern & Model Roster

The kickoff thread is the **sole Orchestrator** for the entire run—even for multi-ticket fan-out (never spawn task-specific sub-orchestrators). The Orchestrator coordinates tickets, branches/worktrees, delegates all build, verification, and review work to subagents, evaluates review findings, publishes PRs, updates Linear, and watches PRs. It may apply small, localized review fixes directly (per T3 Code rules), routing all implementation and non-trivial fixes to Builder subagents.

Call `orchestrator_capabilities` once per thread to resolve exact model IDs; never hardcode model version strings or shell out to provider CLIs. Only use models from this roster unless the user explicitly overrides them (never fall back to OpenAI/Codex or other unlisted providers):

| Role | Default Model | Effort | Delegation |
| --- | --- | --- | --- |
| **Orchestrator** | Current thread's model | — | Top-level kickoff thread |
| **Builder** | Latest **Opus** (`claudeAgent`) | **high** | `delegate_task` (`role: "implementation"`) |
| **Verifier** | Latest **Sonnet** (`claudeAgent`) | **high** | Fresh read-only `delegate_task` (`role: "test"`) |
| **Reviewers** | Per `atl-review`: **Gemini Neon** (`antigravity`) + **Opus** (`claudeAgent`) | **high** | Fresh read-only `delegate_task` (`role: "review"`) |
| **Expert Advisor** *(optional)* | Latest **Fable** (`claudeAgent`), fallback **Gemini Neon** (`antigravity`) | **high** | Fresh read-only `delegate_task` |

## Flow

```text
Analyze -> Build (Opus) -> Verify (Sonnet, cold) -> Tiered Review (Neon + Opus, cold) -> Decide/Fix -> Re-verify -> PR
```

Scale ceremony to risk: keep small fixes light (repro, fix, cold verify, light check); save deeper planning, walkthroughs, and multi-lens review for complex or risky tickets.

## Multi-Ticket Strategy

When given multiple Linear tickets, inspect all of them and their `blockedBy` relations before dispatching work. Keep **one flat Orchestrator** in the kickoff thread:

- **External blockers**: skip any ticket blocked by an open prerequisite outside the requested set and report the unmet dependency.
- **Independent tickets**: while the orchestrator `HEAD` is on the clean base branch (before any local stacked work), dispatch each independent ticket's **Builder** via `delegate_task` (`isolation: "worktree"`, `role: "implementation"`, latest **Opus** at high effort), capping concurrency (e.g., up to 3 at a time):
  - Brief each Builder with the verbatim ticket, `AGENTS.md` pointers, guardrails, and required return fields (branch name, worktree path, head SHA, changed files, implementation decisions, and any blockers). Builders work in their assigned worktree and do not create PRs, watch PRs, or delegate further.
  - Once a Builder commits, the **same Orchestrator** runs fresh read-only **Verifier** and **Reviewer** subagents (`isolation: "shared"`) pointed at that ticket's worktree path and `<base>..<branch>` diff.
  - Route non-trivial fix rounds (verify failures, accepted review findings, CI/PR feedback) back to that ticket's Builder via `t3_thread_send` on its `childThreadId` so edits stay in its worktree (pass `freshContext: true` when a clean slate helps).
  - Open each PR directly from the Orchestrator via `pull_request_create` (`head: "<branch>"`, `base: "<base>"`).
- **Dependent tickets (`blockedBy`)**: execute a chain sequentially in dependency order, stacking each branch on its prerequisite branch and targeting that branch as the PR base. If a prerequisite bails, do not start its dependents.
- **Single ticket**: prepare a clean ticket branch in the current checkout (when already on an appropriate clean base), then run Builder → Verifier → Reviewer(s) via `delegate_task` (`isolation: "shared"`).

## Execution

1. **Analyze and claim (Orchestrator).** Read the ticket, comments, and linked context. Link the issue (`link_issue` when supported) and move it to the team's in-progress state (if any workflow state is missing, note it and continue). Read the repo's `AGENTS.md` and relevant context needed to brief the Builder.
2. **Build (Builder subagent — Opus, high).** Delegate planning and implementation with the verbatim ticket, base/ticket branch, `AGENTS.md` pointers, and guardrails. Instruct the Builder to plan proportionally, capture a failing reproduction before editing for bugfixes when practical, write proof-of-behavior tests at public boundaries, keep diffs tightly scoped, commit its changes cleanly, and report decisions and commit/branch details. If an unshaped ticket lacks explicit outcomes or a demo, derive minimal ones and record them under **Decisions** (bail only if product intent is ambiguous).
3. **Verify (Verifier subagent — Sonnet, high, cold & read-only).** Delegate `atl-verify` to a fresh, read-only `delegate_task` (`role: "test"`, `isolation: "shared"`) with the ticket's `Observable Outcomes`, `Demo / How to Prove It`, and target checkout/worktree path + branch. The Verifier never edits code. On failures, route the exact command, error output, and diagnosis back to the Builder (Opus, high) to fix, then run a **fresh** Verifier subagent (within the fix cap).
4. **Review (Reviewer subagents — `atl-review`).** Run `atl-review`, anchoring cross-family diversity to the **Builder's** model family (Opus) and passing the verbatim ticket, diff scope (`<base>..<branch>` and worktree path if any), and Verifier report. Evaluate findings yourself and assign `Fix` / `Won't fix`. Apply small, localized fixes directly in the current checkout or route non-trivial / worktree fixes back to the Builder (Opus, high), then re-verify with a fresh Verifier subagent (and run round 2 if fixes are non-trivial, capped at 2 rounds).
5. **Publish PR and update Linear (Orchestrator).**
   - Open the PR with the harness's native PR tool (`pull_request_create`, setting `head` and `base` for worktree or stacked branches; else `gh`, then link it).
   - Write a clear, concise PR description:
     - **Summary**: what changed, why, and the Linear ticket reference.
     - **Decisions**: autonomous implementation choices or assumptions.
     - **Verification**: `atl-verify`'s report, including anything unverified.
     - **Review**: `atl-review`'s summary (tier, lenses, model families, dispositions).
     - **Stack / Merge Order**: base branch and merge sequence when stacked.
   - Comment on the Linear ticket with a brief summary (PR link, key decisions, verification status, and merge order if stacked) and move it to the team's in-review state.
6. **CI and PR feedback (Orchestrator).**
   - Never poll (`sleep`, `gh --watch`, loops). Advance all eligible tickets first, then from the top-level thread call `watch_pull_request` on each PR with pending checks or reviews and end your turn. Without a watch tool, report the PR URL and pending state and hand back. Unwatch before handback once clean or on bail.
   - **Failed CI**: diagnose and route fixes to the Builder (`t3_thread_send` for worktree tickets, or a Builder `delegate_task` for the current checkout) within the fix cap. **Review comments**: evaluate like review findings, apply trivial local fixes directly or route accepted fixes to the Builder, and reply with dispositions (within the post-PR cap). After fixes, re-verify with a fresh Verifier, push, and refresh PR evidence.

## Walk-Away Guardrails

- **Action boundaries**: never merge PRs, push to the default branch, or force-push shared branches.
- **Expert advisor (optional)**: for a thorny architectural decision, subtle bug, or after 2 failed fix attempts on the same issue, consult a fresh read-only `delegate_task` on latest **Fable** via Claude (`claudeAgent`) at **high** effort (or latest **Gemini Neon** via Antigravity at **high** effort if Fable is unavailable). Pass only the concrete problem, relevant code pointers, and options; evaluate its advice yourself.
- **Decide and continue** on ordinary implementation choices (naming, internal structure, minor copy/UI details, conventional defaults) and note them in the PR.
- **Bail** = open a **draft PR** preserving completed work (or stop at a clean commit if nothing is ready to push), stating the blocker and exact remaining failures or open findings. Bail only on:
  - Missing credentials, secrets, or environment access you cannot obtain
  - Destructive, irreversible, or contradictory product requirements where guessing risks real harm
  - Broken upstream infrastructure or failing baseline checks outside your scope
  - Hitting any loop cap: max **3** fix attempts per distinct failure class (**6** total across `atl-verify` / CI), max **2** pre-PR review rounds (`atl-review`), or max **2** post-PR feedback rounds.
