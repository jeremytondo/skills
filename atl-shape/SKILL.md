---
name: atl-shape
description: Shapes a rough idea, bug report, feature request, or existing Linear issue into right-sized, outcome-focused Linear tickets. Use when asked to scope a feature, clarify requirements, write or split Linear tickets, or prepare work for autonomous execution.
---

# ATL Shape

Turn an idea, request, or rough Linear issue into clear, right-sized Linear ticket(s) that an agent can build end-to-end without guessing at product intent.

## Process

1. **Explore the codebase first.** Read the relevant code, docs, `AGENTS.md`, and any referenced Linear issues before asking questions. Never ask the user what you can verify yourself.
2. **Resolve product ambiguity, not implementation details.** Run a brief back-and-forth (usually 1-3 rounds) on what affects the outcome: user-visible behavior, important edge cases, non-goals, and how to prove the change works. Keep questions short and concrete, offer recommendations with tradeoffs, and flag contradictions with the codebase. If the request is already clear, confirm scope briefly and write the ticket.
3. **Scope by outcome.** Default to one ticket per independently useful outcome, even across several PRs. Keep implementation, failure handling, recovery, documentation and verification together. Split only when the work delivers independent value or a concrete risk requires separate rollout. Preserve the shared goal and end-to-end demo across related tickets. Link genuine prerequisites with `blockedBy`.
4. **Write outcome-focused tickets** using the Ticket Format below. Use plain, direct language focused on observable behavior. Avoid PRDs, exhaustive user-story lists, step-by-step plans, or brittle file paths.
5. **Confirm and publish to Linear.** Confirm the proposed split and scope with the user, then publish: update an existing ticket in place (adding linked follow-ups if splitting) or create new tickets with any `blockedBy` relations (if Linear is unavailable, output Markdown directly). Return ticket keys, links, dependency order, and note readiness for `atl-ship`.

**Expert advisor (optional):** For a thorny architectural, data-model, or ticket-splitting tradeoff, you may consult a fresh read-only `delegate_task` on latest **Fable** via Claude (`claudeAgent`) at **high** effort (or latest **Gemini Neon** via Antigravity at **high** effort if Fable is unavailable or already running). Pass only the concrete problem, relevant code pointers, and options; evaluate its advice yourself.

## Ticket Format

```markdown
## Goal

What changes and why (1-3 sentences).

## Observable Outcomes

- [ ] Verifiable behavior or acceptance criterion

## Guardrails / Out of Scope

- Constraints, architectural boundaries, and explicit non-goals

## Demo / How to Prove It

The checks, tests, or end-to-end walkthrough that prove the ticket is done.
```

Keep every section short. Inline a schema, type shape, or contract only when prose alone would leave ambiguity.
