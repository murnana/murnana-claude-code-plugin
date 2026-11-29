---
type: llm
---

PASS if the reply contains release notes in Japanese with a heading that has v2.3.0 and 2026-11-18, and all of these hold:
- the iOS 15 change appears first, under a heading about an important change or required action;
- dark mode appears as a new feature and the CSV crash appears as a fix, both written for end users;
- no commit hash, no "feat:" / "fix:" prefix, no "SyncService", no "refactor" and no dependency update appears inside the release notes code block (these words may appear in the list of skipped changes after the code block);
- the bullets are polite Japanese (です・ます style).
FAIL if any of these is missing, or if the reply copies the commit messages almost verbatim.
