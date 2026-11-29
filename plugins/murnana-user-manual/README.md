# murnana-user-manual

初めて使う人に向けた説明書(ユーザーマニュアル)を、Claude に書かせたり、初めて読む人の立場で査読させたりする Claude Code プラグインです。

## スキル

- `manual-write`: 製品の資料を読んで、初めての人向けの説明書を書く
- `manual-review`: 説明書を読み、つまずく場所と直し方を報告する
- `release-notes-write`: 前回のリリースからの変更をもとに、お客さん向けのリリースノートを日本語で書く

## インストール

```
claude plugin marketplace add murnana/murnana-claude-code-plugin --sparse .claude-plugin
claude plugin install murnana-user-manual@murnana-claude-code-plugin
```

既定では無効のプラグインなので、使うときに有効化してください。

## ドキュメント

使い方は [GitHub のドキュメント](https://github.com/murnana/murnana-claude-code-plugin/tree/main/docs/plugins/murnana-user-manual) を参照してください。

## 出典

表記の決まりは文化庁「「公用文作成の考え方」について(建議)」をもとにしています。詳細は [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください。

## 補足

画面の名前やボタンの文字が資料で確かめられないときは、その場所に「【要確認】」と書きます。公開する前に、実際に初めて使う人にも読んでもらい、書き直してください。

専門用語を使わず、です・ます調の落ち着いた文章で、初めての人が一人で最後まで操作できる説明書を目指します。

読み手は、その製品を初めて使う人で、義務教育を終えた程度の読み書きができる人を想定しています。子ども扱いはしません。

動作環境: Claude Code 2.1.275 以降が必要です。
