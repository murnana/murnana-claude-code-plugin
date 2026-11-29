---
name: manual-review
description: Reviews a user manual as a first-time Japanese reader, read-only.
when_to_use: |
  - Asked to review a manual or guide for clarity to first-time readers
  - Arguments: manual path, then optional fact-check files
  - Not for: writing a manual (manual-write), code review
---

# Manual Review

Review one user manual and return one report in Japanese. Never edit any file.

## Inputs

- The manual: the first path in the arguments or the user's message, or manual text pasted or attached to the chat. Read all of it.
- Fact sources (optional): any further paths (README, screen text, settings). Read them only to check facts such as screen names and button labels.
- If there is no manual, or the path cannot be read, do not guess. Reply in Japanese that the manual is missing and how to run the review again: `/murnana-user-manual:manual-review <マニュアルのファイル> [確認に使う資料]`, or attach the manual to the chat.

## How to run the review

1. **If you can start subagents and a `manual-reviewer` agent is available** (Claude Code with this plugin: `murnana-user-manual:manual-reviewer`), delegate the review to it. Pass the manual path and the fact-source paths, and nothing about your own opinion of the manual. Return its report unchanged.
2. **Otherwise review it yourself.** Read [references/review-criteria.md](references/review-criteria.md) first and follow it exactly: the imagined reader, the ten rules, the checklist and the report format. Where it says "the caller", read "the user".

In both cases, judge the manual on its own. Do not adopt the user's expectation ("分かりやすいはずだけど"), and do not ask questions in the middle of the review; put open questions in the report.
