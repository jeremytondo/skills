---
name: atl-pr
description: Use when asked to draft or revise a PR title or description, or to file, open, or create a pull request.
---

# ATL PR

Write for someone deciding whether to approve the PR from the description alone. Assume they missed the conversation and haven't read the diff. Everything should be written concisely and in easy-to-understand plain English.

Read the original request or brief, compare the full change against the PR's base, and check the verification results.

## Write the PR

**Title** — Say what gets better. Follow the repo's conventions for recent merged PRs.

**Opening** — Explain the goal, why it matters, and what changed to achieve it.

**Key decisions** — List any choices a reasonable reviewer might have made differently. Briefly explain why each was made and the tradeoffs involved. Skip routine implementation details.

**Verification** — Briefly explain how you proved the change works. Use the brief’s **Done when** list if available. Include screenshots or short walkthroughs when they make the result easier to judge. Flag anything important that failed or went untested.

**For review** — Only include this if something still needs the reviewer's attention. Be specific about the risk, rollout step, or judgment call. If they need to try something, give the shortest way to see it and say what to look for.

Before filing, check whether a PR already exists for the branch. Check the title, description, quotes, and attachments for secrets and private details. Upload screenshots and recordings directly to GitHub using the GitHub CLI’s `--attach` flag.

## Example

**Give Desktops names you can recognize at a glance**

```markdown
“Desktop 2” gave you no clue what was open there, so you had to switch to find out. You can now double-click a Desktop in the list to name it, then pick it by name.

## Key decisions

- Double-clicking keeps the list uncluttered, but there's no visible hint that you can rename a Desktop.
- Names appear only in Atelier. That keeps macOS untouched, but Mission Control still shows numbers.

## Verification

Named two Desktops “Work” and “Personal,” swapped their order, and reopened Atelier. Each name still took me to the right windows.

## For review

Try naming a few Desktops in a row. Is that quick enough to use regularly?
```
