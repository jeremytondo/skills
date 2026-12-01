**Note:** Things are changing so fast that these skills have quickly become out of date. I'm currently working on something new to replace these.

# skills

Personal coding-agent skills I use to take an idea from rough notes to a merged pull request. Built for my own workflow (mostly around Linear and GitHub) and shared publicly for reference.

## Workflow

Most work moves through these skills in order:

```
explore → create-brief → grill → create-spec → implement → pr-watch
```

| Skill | What it does |
| --- | --- |
| [`explore`](explore/SKILL.md) | Focuses an early product or engineering idea through a short guided discussion before writing a brief. |
| [`create-brief`](create-brief/SKILL.md) | Turns notes or an explored idea into a plain-language brief and publishes it to Linear. |
| [`grill`](grill/SKILL.md) | Walks through a plan or Linear ticket one question at a time to settle design branches, assumptions, and edge cases. |
| [`create-spec`](create-spec/SKILL.md) | Synthesizes a completed grilling session into an implementation-ready spec on the same Linear ticket. |
| [`to-prd`](to-prd/SKILL.md) | Synthesizes the current conversation straight into a PRD on the issue tracker without an interview. |
| [`implement`](implement/SKILL.md) | Implements a Linear issue end-to-end—coding, review, pull request, summary, and ticket status update. |
| [`pr-watch`](pr-watch/SKILL.md) | Watches a GitHub PR for review feedback, evaluates findings, applies fixes, and repeats until clean. |

## Structure

Each directory contains a `SKILL.md` (along with any supporting templates or agent metadata) following the standard `SKILL.md` front-matter format so coding agents can discover and invoke them directly.
