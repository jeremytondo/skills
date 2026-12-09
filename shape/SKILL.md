---
name: shape
description: Interactively shape a rough idea, bug report, feature request, or existing Linear issue into one or more right-sized, outcome-focused Linear tickets ready for autonomous execution. Use when requirements, scope, or boundaries need clarification before building.
---

# Shape

Turn an idea, request, or rough Linear issue into clear, right-sized Linear ticket(s) that an agent can execute end-to-end without guessing at product intent.

## Process

1. **Explore the codebase first.** Read the relevant code, docs, `AGENTS.md`, and any referenced Linear issues before asking questions. Finding facts in the repo or issue tracker is your job—never ask the user for something you can verify yourself.
2. **Resolve product ambiguity, not implementation trivia.** Run a brief, high-signal back-and-forth (usually 1–3 rounds) to align on what materially affects the outcome:
   - Desired user-visible behavior and important edge cases
   - Explicit non-goals and boundaries
   - How to prove the change works
   Keep questions short and concrete. Offer a recommendation and tradeoffs rather than open-ended questionnaires, and surface contradictions when the codebase disagrees with an assumption. If the request is already unambiguous, confirm the scope briefly and write the ticket.
3. **Split larger asks into right-sized tickets.** Aim for **~1 ticket = 1 independently verifiable PR**.
   - Split multi-part work along clean behavioral or architectural seams so each PR can be reviewed and verified on its own.
   - Link sequential or stacked tickets in Linear with `blockedBy` dependencies. Leave independent tickets unblocked so `ship` can run them in parallel worktrees.
4. **Write outcome-focused tickets.** Use plain, direct language anchored to observable behavior—avoid rigid PRDs, exhaustive user-story lists, implementation step lists, or brittle file paths. Include four concise sections:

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

Omit empty filler. Only inline a small schema, type shape, or contract when prose alone would leave genuine ambiguity.

5. **Publish to Linear.**
   - If shaping an existing ticket, update its description in place (preserving title, project, and comments unless asked otherwise) and create linked follow-up tickets if splitting.
   - If starting fresh, check for duplicates before creating new tickets in the appropriate team/project, and wire any `blockedBy` relations.
   - Return the ticket key(s), links, and dependency order, and note that they are ready for `ship`.
