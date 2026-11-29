---
name: manual-write
description: Writes a plain-Japanese user manual for first-time readers.
when_to_use: |
  - Asked for a beginner-friendly manual, guide or how-to in Japanese
  - Arguments: product or feature, then optional output path
  - Not for: reviewing a manual (manual-review), release notes
allowed-tools: Read Grep Glob Write Edit AskUserQuestion
---

# Manual Write

Write a user manual for a first-time reader, in plain Japanese. The reader, the language rules and the wording examples are in [references/reader-and-language.md](references/reader-and-language.md). Read it first and follow it for every sentence. For notation and wording questions (which words go in hiragana, okurigana, numbers, punctuation, 「ございます」 and the like), read [references/public-writing-guide.md](references/public-writing-guide.md). Don't fetch the original 公用文作成の考え方. Write the manual in Japanese. Ask the user questions in Japanese.

Treat the arguments or the user's message as the product or feature to explain and, optionally, the output path.

## Step 1: Gather facts

Read the files the user points to, or the ones attached to the chat: the product's README, source, settings, screen text, existing docs. The manual states only what you confirmed there or in the user's message.

- Do not invent screens, buttons, menu names or results. If something is not confirmed, leave 「【要確認】」 in the text at that spot and list it at the end.
- If the product is used on several devices, write for the one the user names. If none is named and the files don't settle it, ask the user (with a question tool such as `AskUserQuestion` if one is available, otherwise in plain text) and wait for the answer. Otherwise write for the device the files show as the main one, and say so at the top.
- Decide the output path. If the user gave none, ask; the fallback is `manual.md` in the current directory. Never overwrite an existing file without being asked.

## Step 2: Plan from the reader's goal

List what the reader wants to do, in their words ("友だちに写真を送りたい"), not the product's feature names. Order the manual by what they need first. One task per section.

## Step 3: Write

Use this structure unless the user gives another one:

1. **このマニュアルでできること**: two or three lines, in plain words.
2. **はじめる前に準備するもの**: a bullet list (device, account, internet, someone's permission if needed).
3. **手順**: numbered steps, one action per step, with a plain heading. After each step that changes the screen, say what the reader should see: 「〜と表示されます」. Do not use cheerful or encouraging phrasing (「やってみよう」「成功です」「がんばって」).
4. **よくある質問**: a short list of 「こうなったら → こうします」 in question-and-answer form. Use the exact words that appear on screen. End with who to ask next (the official support, an administrator), only if the files give a contact.

Add images only if the user supplies them; otherwise describe the screen in words and put 「【画像: 〜】」 where a screenshot would help.

## Step 4: Check your own draft

Read the draft once as a reader who carries out the text exactly as written and never fills in what it leaves out. Check it against the rules in the reference, and fix what you find. Do not say it was reviewed by a real person; it was checked against the imagined reader only.

## Step 5: Report

Return a short message in Japanese: the file path, the device assumed, the list of 【要確認】 spots, and the self-check result. Then say that the `manual-review` skill (`/murnana-user-manual:manual-review <path>` in Claude Code) can review the manual from the reader's point of view, and that real first-time readers should still read it before it is published.
