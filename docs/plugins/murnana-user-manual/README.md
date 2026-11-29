# murnana-user-manual

初めて使う人に向けた説明書（ユーザーマニュアル）とリリースノートを、Claude に書かせたり査読させたりするプラグイン。

## インストール

```
claude plugin marketplace add murnana/murnana-claude-code-plugin --sparse .claude-plugin
claude plugin install murnana-user-manual@murnana-claude-code-plugin
```

`plugin.json` の `defaultEnabled` が `false` なので、インストール後に別途有効化が必要（`/plugin` コマンドから対象プラグインを有効化する）。

## 収録スキルとサブエージェント

| 名前 | 起動 | 概要 |
|---|---|---|
| [manual-write](manual-write.md) | `/murnana-user-manual:manual-write` | 製品の資料を読んで、初めての人向けの説明書を書く |
| [manual-review](manual-review.md) | `/murnana-user-manual:manual-review` | 説明書を読み、つまずく場所と直し方を報告する |
| [release-notes-write](release-notes-write.md) | `/murnana-user-manual:release-notes-write` | 前回のリリースからの変更を、利用者向けの日本語のリリースノートにする |
| [manual-reviewer](manual-reviewer.md) | `@agent-murnana-user-manual:manual-reviewer` | 査読を担当するサブエージェント |

## 想定している読み手

製品を初めて使う、義務教育を終えた程度の読み書きができる人。分からないところで誰にも聞かずにあきらめてしまう人を想定し、子ども扱いはせず、です・ます調の落ち着いた文章で書く。

## 知っておいてほしいこと

- 確かめられないことは書かず、その場所に「【要確認】」と書く。公開する前に確かめて書き直す。
- Claude の確認は本物の読み手の代わりにならない。公開する前に、実際に初めて使う人にも読んでもらう。

## 出典

表記の決まりの出典とライセンスは [THIRD_PARTY_NOTICES.md](../../../plugins/murnana-user-manual/THIRD_PARTY_NOTICES.md) を参照。
