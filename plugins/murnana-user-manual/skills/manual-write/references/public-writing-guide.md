# Notation and wording guide

出典：文化庁「「公用文作成の考え方」について（建議）」(https://www.bunka.go.jp/koho_hodo_oshirase/hodohappyo/93651301.html)（令和8年10月27日に利用）をもとに、AI(Claude)が要約・加工して作成。原文そのものではなく、文化庁の見解でもありません。利用条件は文部科学省ウェブサイト利用規約(CC BY 4.0 互換)に従います。

A summary, in our own words, of the Cultural Council's 「公用文作成の考え方(建議)」 and its 解説 (文化審議会, 令和4年1月7日). Page numbers like 解説 p.11 point into the 解説 part of that document, for when a detail below is not enough. The wording of the original is not reproduced here; read the original only when this file lacks the answer.

The guide sorts documents by reader. A manual for first-time users belongs to **解説・広報等**: the reader has no specialist knowledge, so reader-friendliness comes before strict 公用文 notation (解説 p.3, p.8). Where the original allows "may write differently for readability", this file says what to do for a manual. Whatever you choose, use one way of writing per word within one manual (解説 p.2).

## Kanji (解説 pp.8-12)

- Use only the characters and readings in the 常用漢字表. Do not use 表外漢字 or 表外音訓 (「絆」, 「活かす」 as a verb of that reading), except in proper nouns (names, places).
- Use the standard printed forms (通用字体), not variant forms.
- When a word can't be written within the 常用漢字表, try these in order:
  1. Write it in hiragana (「敢えて」→「あえて」, 「予め」→「あらかじめ」, 「概ね」→「おおむね」, 「宜しく」→「よろしく」).
  2. Use a 常用漢字 with the same sound and meaning (「活かす」→「生かす」, 「歎く」→「嘆く」).
  3. Say it with other words (「陥穽」→「落とし穴」, 「塵埃」→「ほこり」).
  4. Only if nothing else works: hiragana for the one non-listed character (「絆」→「きずな」), or furigana.
- Furigana go on the non-listed character or reading only, and are decided once for the whole document (for example at the first occurrence). Markdown manuals don't use ruby; prefer steps 1 to 3, and if you must keep the word, put the reading in parentheses after the whole word (解説 p.10).
- For readers who may not read kanji well, the guide allows hiragana even for words that can be written in kanji (「進捗」→「進ちょく」, 「語彙」→「語い」). In a manual, prefer an easier word to a half-hiragana one.

### Words written in hiragana even when a kanji exists (解説 pp.11-12)

| Kind | Examples |
|---|---|
| Particles-like words | くらい, ほど, など (「等」 only when read 「とう」) |
| Helper verbs and adjectives | 〜ていく, 〜ていただく, 〜てください, 〜てくる, 〜てみる, 〜てほしい, 〜てよい. Real actions keep kanji: 「街へ行く」「賞状を頂く」 |
| Formal nouns | こと, とき, ところ, もの, うち, ため, とおり, ゆえ, よう, わけ. A concrete thing keeps kanji: 「事は重大」「所持する物」 |
| Pointing words | これ, それ, どれ, ここ, そこ, どこ |
| Words whose kanji meaning has faded | ありがとう, おはよう, こんにちは, ふだん, ちょっと, いつ, すばらしい, たばこ, さすが |
| Conjunctions | さらに, しかし, したがって, そして, そこで, ただし, ところが, ところで |
| Pre-noun words | あらゆる, ある(〜日), いかなる, いわゆる, この, その, どの |
| Prefix and suffix | お(お願い), 〜げ, 〜たち, 〜ら, 〜ぶり, 〜み |
| Verbs and adverbs | いる, できる, なる, いろいろ, おおむね, かなり, たくさん, ちょうど, とても, やがて, わざわざ |
| ある / ない | 「問題がある」「欠点がない」 (kanji only for 有無, 存在, 有り・無し) |
| Words that follow the law style | おそれ, かつ, ただし, ほか, よる |

In 解説・広報等, 「及び・又は・並びに・若しくは」 may be written 「および・または・ならびに・もしくは」, and also 「あくまで」「あまり」「すでに」「ただちに」 and 「ご指導」 (解説 p.12). Better still, rewrite them (below).

## Okurigana (解説 p.13)

Follow the 「送り仮名の付け方」 rules taught in school. Official documents may drop the okurigana of 186 compound nouns (「手続」「売場」「取扱」); a manual should not. Write 「手続き」「売り場」「雇い主」「期限付き」.

## Loanwords (解説 p.14)

- Use the spellings that are widely used in Japanese (「ウイルス」「ウエディング」「ウオーター」 by the 外来語の表記 table 1). Use the second table's spellings (「ウィルス」) only when needed, and not both in one manual.
- Avoid 「ヴ」 unless it is a name. Write long vowels with 「ー」, including endings like 〜er, 〜or, 〜ar and 〜y: 「コンピューター」「カテゴリー」「コミュニティー」.
- Don't use spellings outside the two tables.

## Numbers (解説 pp.15-16)

- Horizontal text uses Arabic numerals: 「令和2年11月26日」「72%」. Put a comma every three digits from four digits up: 「5,000」「62,250円」. Use 万・億・兆 in kanji: 「30万円」「100億」.
- Use one width (full or half) throughout. Use half-width for data and amounts.
- Rough counts and fixed expressions use kanji: 「二十余人」「数十人」「二者択一」「七五三」. In a manual, 「1つ」「2人」「3日」 in Arabic numerals are widely used and acceptable when you are counting.
- Write 「3か所」「7か月」 (hiragana 「か」), never 「3ヶ所」「7カ月」. With kanji numbers it is 「三箇所」「七箇月」.
- 「以上・以下・以前・以後」 include the number; 「超える・未満・満たない」 exclude it. Say 「100人以上」「100人未満」 exactly.

## Punctuation and symbols (解説 pp.17-18)

- Use 「。」 and 「、」. Use () and 「」, nested as they are. Use 「・」 to separate items, loanwords and names. Use 【】 to mark an item or a point to notice: 【取扱注意】.
- When a sentence ends inside a bracket, put 「。」 before the closing bracket: 「決める。」と発言した。 No 「。」 when the bracket holds a name, a single word or a quotation inside a sentence.
- 「?」「!」 are fine in 解説・広報等 when the meaning needs them. In a manual, keep them to quoted messages and questions.
- Use other marks (「:」「〜」「…」「※」「/」, arrows, bullets, unit signs such as % and ¥) the same way throughout, and don't overuse them.

## Other notation (解説 pp.19-20)

- The only repeat mark is 「々」 (「人々」「年々」). Two-character repeats are spelled out (「ますます」). 「民主主義」 is not 「民主々義」.
- Heading levels run 第1 → 1 → (1) → ア → (ア). Roman letters: one width throughout, half-width for foreign text. A Japanese person's name in Roman letters is surname first.
- For an abbreviation, write the full term first: 「クオリティー・オブ・ライフ(以下「QOL」という。)」. A manual for beginners must not use only the abbreviation.
- Give a figure or table a title or caption in a clear place. Don't rely on colour alone; it must still read in black and white.

## Terms (解説 pp.21-29)

- **Law words**: 「及び」「並びに」 → 「と」「、」; 「又は」「若しくは」 → 「か」.
- **Specialist terms**: say it in everyday words, or keep the term and explain it in a parenthesis, or (for a term the reader will meet again) use it with an explanation.
- **Loanwords**: keep ones that are settled (「ストレス」「ボランティア」「リサイクル」); replace ones the reader won't know (「アジェンダ」→「議題」, 「サプライヤー」→「仕入先」); explain ones that can't be replaced.
- **Explaining**: go in steps (a rough sentence first, details after). Make clear what a half-known word means. Warn when a word means something else in daily life.
- **Easy to mix up**: write homophones with the right kanji, and reword them if a listener couldn't tell them apart. When unsure which of two kanji with the same reading to use (張る/貼る), hiragana is fine. 「から」 is for starting points and 「より」 for comparison: 「東京から京都まで」「東京より京都の方が寒い」.
- **Vague amounts and times**: replace 「幾つか」「少人数」「早めに」 with a number or a date: 「3点」「1週間以内」. Use 「等」「など」 with care and name the typical items before them.
- **Wordiness**: cut repeated meaning (「各都道府県ごとに」→「各都道府県で」) and roundabout forms (「利用することができる」→「利用できる」, 「調査を実施した」→「調査した」).
- **Hard to hear**: replace Sino-Japanese words that are hard to catch by ear (「橋梁」→「橋」, 「眼瞼」→「まぶた」). Don't pile up one-kanji-plus-する verbs (「模する」→「似せる」, 「賭する」→「賭ける」). A native-reading verb at the end of a sentence feels friendlier (「作業が進捗する」→「作業がはかどる」).
- **Fixed phrases** (挨拶、型どおりの言い回し): only when they help the reader.

### Tone (解説 pp.7, 27-28)

- Sentence endings are 「です・ます」. Don't use 「ございます」. Use 「申します」「参ります」 only in special cases, and don't overuse 「おります」「いたします」. Don't pile up honorifics: 「利用される際には」, not 「御利用たまわる際には」.
- For readers whose first language isn't Japanese, use plain Japanese (やさしい日本語).
- Don't write things that suggest a type of person (age, sex, job, region, nationality, health) is less able: 「年配の方でも簡単に」 carries that. Don't stop at avoiding listed words; ask how the reader would feel. Don't ban words by reflex either.

## Sentences (解説 pp.30-34)

- Pick 「です・ます」 or 「である」 and use it throughout one document. Within a bulleted list or a quotation, a different ending is fine.
- Drop old-style phrases: 「〜のごとく」→「〜のように」, 「進まんとする」→「進もうとする」, 「大いなる」→「大きな」. 「べき」: 「すべき」, not 「するべき」.
- Keep one sentence short; look again once it passes about 50 to 60 characters. One point per sentence.
- Three or more parallel items go in a bulleted list.
- Order: when, where, who, what, did what. Make the subject and the predicate easy to match.
- Don't chain clauses with 「が」 or by stopping the verb in its connecting form. Don't repeat the same particle (「本年の当課の取組の中心は」).
- Put the longest modifier first, or split the sentence. Keep words that belong together close. Check that a comma doesn't change the meaning.
- Don't overuse the passive. Avoid double negatives (「〜しないわけではない」→「〜することもある」).

## Headings and structure (解説 pp.31, 34)

- A title says the subject and the kind of document. For explanations, avoid 「〜について」 and say what the page does.
- Use headings so that reading only the headings gives the flow; match the headings to the title.
- Put the conclusion first, then reasons and details. In a how-to, follow the order of the reader's task, and say when a step is not needed (「上記に該当しない場合、手続は不要です」).
- Choices must not overlap, so the reader doesn't hesitate. Decide the length before writing.

## Not in this file

The list of 186 compound nouns whose okurigana may be dropped (解説 p.13), the conversion tables for non-listed kanji (解説 pp.9-10), the second loanword table and the rules for 公用文 in 法令 are only in the original.
