---
name: atl-ship
description: Executes one or more shaped Linear tickets end-to-end through implementation, layered verification, tiered cross-model review, PR creation, and Linear updates. Use only when explicitly asked to ship or autonomously implement Linear tickets into PRs.
disable-model-invocation: true
---

# ATL Ship

The kickoff thread is the **sole Orchestrator**. Own the user’s goal through delivery. Delegate implementation, verification and review directly. Only the Orchestrator publishes PRs, updates Linear and watches checks.

## Model Roster

Resolve exact model IDs and effort options via `orchestrator_capabilities` once per thread. Use **high** effort for delegated roles. Honor explicit user overrides. If a selected model is unavailable, report it without silently switching providers. Never hardcode versions or invoke provider CLIs.

- **Builder** (`role: "implementation"`). Inherit the kickoff model for **Astra** via Codex (`codex`) or **Opus** via Claude (`claudeAgent`). Otherwise default to the latest **Astra** via Codex. Keep that selection for every ticket and fix round unless the user specifies otherwise.
- **Verifier and Reviewers**. Select fresh, read-only delegates using the actual Builder and the rules in `atl-verify` and `atl-review`.

## Scope and ownership

Read all requested tickets, comments, linked context and `AGENTS.md` before dispatch. Give each agent the original goal, relevant requirements and its part in the end-to-end demo. Scale effort to risk. Keep small fixes light.

- **Shared behavior.** Check for shared contracts and callers even without `blockedBy`. Keep one Builder through fixes across related tickets and PRs. One PR can cover several tickets. Split a large change into reviewable PRs when useful.
- **Independent work.** Run independent outcomes in parallel from the clean base using `delegate_task` with `isolation: "worktree"` (limit concurrency, e.g. three at once). For one outcome, use a clean branch in the current checkout with `isolation: "shared"`.
- **Dependencies.** Work in prerequisite order. If stacking, base each branch and PR on its prerequisite. Report and skip work blocked by an open external dependency or a failed prerequisite.
- **Handoff.** Before changing Builders or handing off unfinished work, leave decisions and reasons, branches and SHAs, merge order and outstanding checks in the existing tickets or PRs so work can resume without chat history.

## Mac VM checks at kickoff

Apply this even to older tickets. Judge relevance from the project and change. Unrelated work skips configuration, discovery and owner questions. For relevant work run `atelier mac test-requirements --json` at the checkout root. Reuse the recorded choice and investigate only affected requirements. Only a successful result of JSON `null` is undecided. A missing CLI, unknown command, missing RPC (`not_found`) or incompatible revision is a tooling blocker. Report the affected checks and need for revision 13 on the CLI, coordinator and selected Mac. Keep independent work moving and retry only the affected checks after upgrade. If VM checks apply, establish clean or named with ordered permissions once. Include initial or revised `atelier.toml` in the Builder scope and PR. Report invalid settings promptly and have the Builder correct them. Never substitute clean.

**Dispatch the Builder without waiting for live checks.** Alongside implementation, delegate one background task per distinct required image with `delegate_task` (async, same model and effort as Builder, no edits or further delegation). Give it the following instructions.

- Use `atelier skill show mac-test` and `atelier api describe mac_test.preflight`. Call `atelier --request-timeout 40s api call mac_test.preflight 'JSON' --json` with resolved requirements plus trusted signing identifiers when available. Return silently on a match. Report missing or stale approval, incompatible tools, busy or offline hosts and other blockers immediately, with affected checks and next action.
- For `prepare` or `refresh`, use the authorized host and pinned host ID. Inspect `mac_test.inventory` and use `mac_test.prepare` through `atelier --host HOST api call` to find or create **one** persistent request for the app and checks. Flag missing signed input early. Return the request ID and prior digest (`previous_image` or the previously selected image) so the Orchestrator can resume preparation with the Builder’s verified artifact when available. Recheck inventory after interruption or conflict. Never replace a request, change policy, approve inputs, enter credentials or activate images.
- Notify the Orchestrator immediately when the owner can act or preparation fails. Include the app, permissions, affected checks and exact next step. Call `mac_test.console` privately with `host_id` and `request_id` when `console_eligible` or retrying after cleanup. A successful link response confirms availability. Return the authorized **Open VM Console** link only to the initiating private conversation. If unavailable, report the prerequisite and point the owner to `atelier skill show mac-test-setup`. Never open the console yourself.

Relay actionable alerts immediately in the initiating private conversation. Keep links and consent material out of tickets, PRs, logs and handoffs. Continue implementation, builds and independent tests. Only dependent checks wait. Preserve the host binding, request ID, expected app and checks, and prior digest privately across handoffs. Send the signed artifact to the preparation task when available. After alerting, a background task may check only the pending request’s status via `mac_test.inventory` at low frequency until it changes or work is handed off. Never poll PRs.

On a status change, disappearance or owner response, repeat preflight on the pinned host. A missing request alone proves nothing. For a first approval, resume when a ready image matches the expected identity and checks. For a refresh, also require a different digest from the previous image. In both cases, verify the expected digest when known. Report cancellation, failure or an unchanged or unexpected image immediately. Keep affected checks blocked and do not recreate a canceled request automatically. Never restart the ship or count a blocked check as passed.

## Execution

1. **Claim.** Link each eligible issue (`link_issue` when available) and move it to the team's in-progress state. If a workflow state is missing, note it and continue. Derive missing outcomes or demos from clear intent and record assumptions under **Decisions**.
2. **Build.** Give the Builder (`role: "implementation"`) the verbatim tickets, branch and base, repo guidance and guardrails. Ask for a failing repro for bugs when practical, tests at public boundaries and focused commits. Have the Builder report branch, worktree, head SHA, changed files, decisions and blockers. Builders never delegate.
3. **Verify.** For related PRs, assemble their committed heads in merge order on a clean local branch off the intended base. Reuse a stack tip that already represents that combination. Run `atl-verify` on the target checkout with the expected SHA, base, included heads, outcomes and demo. Withhold a pass on conflicts or missing pieces.
4. **Review.** Run `atl-review` on the same build with the original request, all included tickets, base-to-head diff, merge order and verification evidence. Evaluate findings and record dispositions.
5. **Fix.** Send failures (command, output and diagnosis) and accepted findings back to the owning Builder via `t3_thread_send` on its `childThreadId`. You may fix small local issues directly. After changes, including CI fixes or rebases, rebuild as needed, re-verify and re-review affected paths and findings within the existing limits.
6. **Publish and update Linear.** Open each PR with its intended head and base via `pull_request_create` (fallback: `gh`, then link it). In the PR description, use `Part of SKI-123` for each unfinished ticket and `Fixes SKI-123` only for tickets the PR completes. Summarize changes, decisions, actual models and effort per role, verification evidence and gaps, review dispositions and merge order. Share the combined recommendation across related PRs. Comment on each ticket with PR links, decisions, verification and merge order. Move it to the team's in-review state.
7. **CI and PR feedback.** Evaluate comments like review findings, reply with dispositions and follow the same fix path. Push fixes and refresh PR evidence.
   - Never poll. Advance all eligible work, then call `watch_pull_request` for pending checks or reviews from the kickoff thread and end the turn. Without a watch tool, report the PR URL and pending state. Unwatch before handback once clean or on bail.

## Walk-Away Guardrails

- **Action boundaries**: never merge PRs, push to the default branch, or force-push shared branches.
- **Expert advisor (optional)**: for a thorny architectural decision, subtle bug, or after 2 failed fix attempts on the same issue, consult a fresh read-only `delegate_task` on latest **Fable** via Claude (`claudeAgent`) at **high** effort (or latest **Gemini Neon** via Antigravity at **high** effort if Fable is unavailable). Pass only the concrete problem, relevant code pointers, and options; evaluate its advice yourself.
- **Decide and continue** on ordinary implementation choices (naming, internal structure, minor copy/UI details, conventional defaults) and note them in the PR.
- **Bail** = open a **draft PR** preserving completed work (or stop at a clean commit if nothing is ready to push), stating the blocker and exact remaining failures or open findings. Bail only on:
  - Missing credentials, secrets, or environment access you cannot obtain
  - Destructive, irreversible, or contradictory product requirements where guessing risks real harm
  - Broken upstream infrastructure or failing baseline checks outside your scope
  - Unresolved blockers when `atl-review` stops for lack of progress or reaches its pre-PR limit. Allow up to **3 rounds**, with a focused **fourth round** only for high-risk changes that meet the progress criteria in `atl-review`. Minor findings alone never extend review or trigger a bail.
  - Unresolved failures after **3** fix attempts per distinct failure class (**6** total across `atl-verify` / CI), or unresolved blockers after **2** post-PR feedback rounds.
