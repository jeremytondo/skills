---
name: atl-shape
description: Shapes a rough idea, bug report, feature request, or existing Linear issue into right-sized, outcome-focused Linear tickets. Use when asked to scope a feature, clarify requirements, write or split Linear tickets, or prepare work for autonomous execution.
---

# ATL Shape

Turn an idea, request, or rough Linear issue into clear, right-sized Linear ticket(s) that an agent can execute end-to-end without guessing at product intent.

## Process

1. **Explore the codebase first.** Read the relevant code, docs, `AGENTS.md`, and any referenced Linear issues before asking questions. Never ask the user what you can verify yourself.
2. **Resolve product ambiguity, not implementation trivia.** Run a brief, high-signal back-and-forth (usually 1–3 rounds) on what materially affects the outcome: user-visible behavior, important edge cases, explicit non-goals, and how to prove the change works. Keep questions short and concrete, offer recommendations with tradeoffs, and surface contradictions with the codebase. If the request is already unambiguous, confirm scope briefly and write the ticket.
3. **Split larger asks into right-sized tickets.** Aim for **~1 ticket = 1 independently verifiable PR**. Split along clean behavioral or architectural seams. Link sequential or stacked tickets in Linear with `blockedBy` dependencies; leave independent tickets unblocked so `atl-ship` can run them in parallel worktrees.
4. **Write outcome-focused tickets** using the Ticket Format below. Use plain, direct language anchored to observable behavior—no PRDs, exhaustive user-story lists, step-by-step plans, or brittle file paths.
5. **Confirm and publish to Linear.** Briefly confirm the proposed ticket split and scope with the user, then publish: update an existing ticket's description in place (creating linked follow-up tickets if splitting), or create new ticket(s) in the right team/project with any `blockedBy` relations. If Linear is unavailable, output the Markdown ticket(s) directly. Return ticket key(s), links, and dependency order, and note that they are ready for `atl-ship`.

## Ticket Format

```markdown
## Goal

What changes and why (1–3 sentences).

## Observable Outcomes

- [ ] Concrete, verifiable behavior or acceptance criterion

## Guardrails / Out of Scope

- Constraints, architectural boundaries, and explicit non-goals

## Demo / How to Prove It

The checks, tests, or end-to-end walkthrough that prove the ticket is done.
```

Keep every section short; inline a schema, type shape, or contract only when prose alone would leave real ambiguity.
