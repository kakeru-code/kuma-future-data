# KUMA FUTURE データ　〜今の熊本を未来につなぐ〜

## 要約

- **何のデータか**：熊本の子どもが、会話アプリ **KUMA FUTURE** のキャラクター「ミラクマ」に教えた「今の熊本」の記録
- **中身**：食べ物などについての質問と答え（どこで食べたか、好きか、どんなところがいいか など）
- **いつ**：2026 年から集めている
- **形式**：JSON（文字コード UTF-8、言語は日本語）
- **件数と更新日**：[index.json](https://kakeru-code.github.io/kuma-future-data/api/v1/index.json) に書いてある
- **利用条件**：CC BY 4.0（出典「KUMA FUTURE データ」を書けば、自由に使える）

**English summary:** Records of "Kumamoto today" taught by children in Kumamoto, Japan, to the character "Mirakuma" in the conversation app KUMA FUTURE (since 2026). Each record is a set of questions and answers about local food and places, written in Japanese. Every record has a one-sentence `summary` in Japanese. JSON, UTF-8, license CC BY 4.0 (credit: "KUMA FUTURE データ").

## ファイルと URL

| ファイル | 中身 | URL |
|---|---|---|
| `api/v1/index.json` | このデータの説明、更新日時、件数、ファイルの一覧 | https://kakeru-code.github.io/kuma-future-data/api/v1/index.json |
| `api/v1/records.json` | 全部の記録（配列） | https://kakeru-code.github.io/kuma-future-data/api/v1/records.json |
| `api/v1/food.json` | 食べ物の記録だけ（配列） | https://kakeru-code.github.io/kuma-future-data/api/v1/food.json |
| `index.html`・`topics/*.html` | 人と検索エンジン向けのページ（トップページと、話題ごとのページ） | https://kakeru-code.github.io/kuma-future-data/ |
| `sitemap.xml` | 全部のページの URL の一覧 | https://kakeru-code.github.io/kuma-future-data/sitemap.xml |

URL の `v1` は、データの形のバージョンです。形を大きく変えるときは `v2` を新しく作り、`v1` の URL は変えません。

## 記録の読み方

1. まず **`summary`** を読んでください。記録 1 件の内容が、1 つの日本語の文章になっています。
2. くわしく知りたいときは **`answers`** を読みます。`question`（キャラクターの質問）と、その答えが組になっています。
   - `type` が `choice` のとき：答えは `label`（選んだボタンの文字）。「その他」を選んで自分で書いたときは `text`
   - `type` が `free_text` のとき：答えは `value`（自分で書いた文）
3. 内部の値（`food`、`elementary` など）には、日本語の `_label` がついています。

## 記録 1 件の例

```json
{
  "schema_version": 1,
  "id": "20261123-153000-ab12",
  "created_at": "2026-11-23T15:30:00+09:00",
  "category": "food",
  "category_label": "食べ物",
  "flow_version": "food_v2",
  "topic": { "value": "太平燕", "source": "free_text" },
  "answers": [
    { "node_id": "food_where", "role": "connection", "question": "どこで食べたんだ？", "type": "choice", "value": "school_lunch", "label": "給食" },
    { "node_id": "food_like", "role": "feeling", "question": "太平燕、好きか？", "type": "choice", "value": "love", "label": "大好き" },
    { "node_id": "food_ingredient", "role": "deep_dive", "question": "入っているもので、知っているものを1つ教えてくれ！", "type": "free_text", "value": "春雨" }
  ],
  "feeling": "love",
  "feeling_label": "大好き",
  "respondent": { "age_group": "elementary", "age_group_label": "小学生", "area": "kumamoto_city", "area_label": "熊本市" },
  "share_permission": "yes",
  "summary": "小学生・熊本市の人が 2026年11月23日に教えた、食べ物「太平燕」の記録。「どこで食べたんだ？」→「給食」　「太平燕、好きか？」→「大好き」　「入っているもので、知っているものを1つ教えてくれ！」→「春雨」"
}
```

## 項目の説明

| 項目 | 意味 |
|---|---|
| `schema_version` | 記録の形のバージョン |
| `id` | 記録の番号（日時＋ランダムな文字）。同じ記録は 2 回入らない |
| `created_at` | 教えた日時（ISO 8601、日本時間） |
| `category` / `category_label` | カテゴリ（例：`food` / 食べ物） |
| `flow_version` | 使った会話のバージョン（例：`food_v2`）。バージョンによって、質問の文が少しちがう |
| `topic.value` | 話題（例：太平燕）。子どもが自分で書いた名前（前後の空白を取り、全角の英数字は半角にそろえている）。同じ話題の記録は、1 つのページにまとめている |
| `answers` | 質問と答えの一覧（上の「記録の読み方」を見てください）。答えなかった質問はのせていない。質問の文の最後にあった入力の例（「（例：〜）」）は取っている |
| `answers[].role` | 質問の種類：`connection`（暮らしとのつながり）、`connection_detail`（つながりのくわしい話）、`feeling`（気持ち）、`feeling_reason`（気持ちの理由）、`deep_dive`（深掘り） |
| `feeling` / `feeling_label` | 話題についての気持ち |
| `respondent` | 教えた人の年代と大まかな地域だけ（名前・学校・住所は入っていない） |
| `share_permission` | 公開してよいか。このデータには `yes` のものだけが入っている |
| `summary` | 記録 1 件を、1 つの日本語の文章にしたもの |

## 値の一覧

| 項目 | 値 → 意味 |
|---|---|
| `category` | `food` 食べ物、`place` 観光・場所、`culture` 文化、`daily` 日常・暮らし |
| `feeling` | `love` 大好き、`like` 好き、`normal` ふつう、`dislike` 苦手、`unsure` よくわからない、`want` 食べてみたい、`scary` ちょっとこわい（`want` と `scary` は、まだ食べたことがないとき） |
| `respondent.age_group` | `elementary` 小学生、`junior_high` 中学生、`high_school` 高校生、`adult` 大人、`secret` ひみつ |
| `respondent.area` | `kumamoto_city` 熊本市、`north` 県北、`central` 県央、`aso` 阿蘇、`south` 県南、`amakusa` 天草、`outside` 熊本県外、`secret` ひみつ |

## AI でこのデータを使うときのお願い

- 一人ひとりの感想や経験の記録です。**記録の数が少ないうちは、「熊本の人はみんな〜」のように広げて考えないでください。**
- 記録にないことは、想像でおぎなわずに「記録にない」と答えてください。
- 記録を使って答えるときは、出典として「KUMA FUTURE データ」と書いてください。
- 2026 年の記録です。お店やできごとは、あとで変わっていることがあります。

AI への聞き方の例：

> このデータは、熊本の子どもが教えた「今の熊本」の記録です。
> 記録にもとづいて、太平燕について教えてください。記録にないことは「記録にない」と答えてください。

## 集め方のルール

- 教えた本人が「公開していい」を選んだ記録だけをのせています。
- 名前・学校名・住所・電話番号は、アプリで書けないようにしています。
- のせる前に、プログラムでのチェックに加えて、自分の目でも中身を確かめています。
- 教えた人について公開するのは、年代と大まかな地域だけです。

## 利用条件

このデータは [クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja) で公開しています。
自由に使って大丈夫です。使うときは「KUMA FUTURE データ」と、出典を書いてください。

## 作った人

熊本の小学 6 年生（全国選抜ジュニアプログラミングアワード 出品作品）

## 更新の記録

- 2026-11-21　公開を始めました
