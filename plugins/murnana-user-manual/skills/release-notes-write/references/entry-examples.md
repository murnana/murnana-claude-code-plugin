# Entry examples and reasons

Read this when you are unsure how to phrase an entry, or how to explain a rule to the user. The Japanese lines are example output.

## Contents

- Why the rules are what they are
- Before and after
- A full example
- Sources

## Why the rules are what they are

These come from common practice in release-notes and changelog guides (see Sources), restated in short form.

- **Readers decide in seconds whether a release affects them.** So the first lines carry the most important change, and each bullet starts with the effect on the reader.
- **Developer wording hides the effect.** A line that names a component the reader has never heard of tells them nothing. Rewrite it around what they will notice.
- **Grouping by type lets readers skip.** A reader who only cares about fixes goes straight to that heading. Keep the set of headings small and the same every release.
- **Breaking changes first, with the action.** A reader who misses a breaking change loses work. Say why it is needed only when the source gives the reason.
- **Raw commit logs are noise.** They mix merges, internal changes and cryptic titles. The notes list only meaningful differences.
- **Unambiguous dates.** `2026-11-18` cannot be read as two different dates.
- **Do not claim what the source does not show.** An invented benefit is worse than a missing line.

## Before and after

| Source | Output |
|---|---|
| `feat: add dark mode toggle to settings (#201)` | 設定画面に、画面の色を暗くする「ダークモード」の切り替えを追加しました。 |
| `fix: crash on CSV export when rows are empty` | 空の行を含むデータをCSVに書き出すと、アプリが終了してしまう問題を修正しました。 |
| `refactor: extract SyncService` | (Skip; name it in the reply) |
| `chore: bump lodash to 4.17.21` | (Skip) |
| `feat!: drop iOS 15 support` | iOS 15 では使えなくなりました。iOS 16 以降へのアップデートが必要です。アップデートできない場合は、前のバージョンを使い続けてください。 |
| `perf: optimize list rendering` (no figure in the source) | 一覧の表示を改善しました。【要確認】どのくらい速くなったか |

Bad: `リストのレンダリングを最適化 (a1b2c3d)` has a technical word, a hash and no effect for the user.

## A full example

Input (pasted):

```
a1b2c3d feat: add dark mode toggle to settings screen (#201)
b2c3d4e fix: crash when exporting CSV with empty rows (#204)
c3d4e5f refactor: split SyncService
d4e5f6a chore: bump dependencies
e5f6a7b feat!: drop iOS 15 support (#210)
```

Output, with version `v2.3.0` and date `2026-11-18`:

```markdown
## v2.3.0 (2026-11-18)

iOS 15 では使えなくなりました。あわせて、ダークモードを追加しました。

### 重要な変更（対応が必要です）
- iOS 15 では使えなくなりました。iOS 15 をお使いの方は、iOS 16 以降にアップデートしてください。【要確認】アップデートできない場合の案内

### 新機能
- 設定画面で、画面の色を暗くする「ダークモード」を選べるようになりました。

### 不具合の修正
- 空の行を含むデータをCSVに書き出すと、アプリが終了してしまう問題を修正しました。
```

Reply note: 載せなかった変更は「SyncService の分割」と「依存パッケージの更新」(どちらも画面や動作に変化がないため)。

## Sources

- Keep a Changelog 1.1.0: https://keepachangelog.com/en/1.1.0/ (changelogs are for people; group by type; dates; breaking changes and deprecations)
- Mintlify, "Five changelog principles from best developer brands": https://www.mintlify.com/blog/five-changelog-principles-from-best-developer-brands (write for human impact; hierarchy; include only what matters)
- ProductPlan, "Release notes best practices": https://www.productplan.com/learn/release-notes-best-practices (write for users, keep it short, know the audience)
- Capgo, "アプリケーション リリース ノート: 2026 年の完全ガイド": https://capgo.app/ja/blog/application-release-notes/ (what changed, why it matters, what to do next)
