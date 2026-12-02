# self_assessment
# 自己採点ツール

河合塾「模試ナビ」の自己採点画面を参考にした、ブラウザだけで動く自己採点Webアプリです。
サーバー不要の静的サイトなので、そのまま **GitHub Pages** で公開できます。

## 画面の流れ

1. **テスト一覧** … テストごとに合計点と進捗バー（採点済み大問数／全大問数）が出ます。
2. **科目・大問画面** … 大問は1つだけ表示されます。「前の設問へ／次の設問へ」で移動でき、
   「他の設問へ」から一覧で選ぶこともできます。
   各大問には、解答番号（グループ）・自己採点（○／✕／未採点は -）・得点・理解度（○△✕）・
   復習リスト（✔）の表が常時表示されます。
3. **採点画面** … セルをタップで移動、キーパッド入力で自動で次へ進みます。
   「採点する」で正誤と正答・小計・合計を表示、「採点して次の設問へ」で次の大問へ。

入力内容・採点結果・理解度・復習リストはブラウザ（localStorage）にテストごとに保存されます。
「𝕏 結果をポストする」で結果をX（Twitter）に共有できます。

## 解答データの置き方（data/ フォルダ）

正答データは `index.html` と同じ階層の `data/` フォルダから読み込みます。

```
index.html
data/
  manifest.json   ← テストの一覧
  joho1.json      ← テストごとの正答データ (JSON)
  math1.csv       ← CSVでもOK
  kaisetsu.pdf    ← 解説PDFを置く場所（任意）
```

### data/manifest.json の書き方

```json
{
  "tests": [
    { "id": "joho1", "title": "第3回 全統共通テスト模試 情報Ⅰ", "file": "joho1.json" },
    { "id": "math1", "title": "第3回 全統共通テスト模試 数学", "file": "math1.csv" }
  ]
}
```

- `id` … 半角英数字。採点結果の保存キーになるので、テストごとに変えてください。
- `title` … テスト一覧に表示される名前。
- `file` … `data/` 内の正答データファイル名。

### 正答データ（JSON）の書き方

```json
{
  "title": "模試名",
  "subjects": [
    {
      "name": "情報Ⅰ",
      "pdf": "kaisetsu.pdf",
      "sections": [
        {
          "title": "小問集合",
          "items": [
            { "label": "ア",    "cells": ["ア"],            "answer": "2",   "points": 2 },
            { "label": "イ-エ", "cells": ["イ", "ウ", "エ"], "answer": "201", "points": 2 }
          ]
        }
      ]
    }
  ]
}
```

| キー | 意味 |
|---|---|
| subjects[].name | 科目名 |
| subjects[].pdf | 解説PDFのパス（任意）。`data/` に置いたファイル名でOK |
| sections[].title | 大問のタイトル |
| items[].label | 解答番号の表示名（例: ア、イ-エ）。まとまっている場合は範囲で書く |
| items[].cells | 実際の解答番号の並び（例: ["イ","ウ","エ"]） |
| items[].answer | 正答。cells と**同じ順・同じ文字数**で（例: "201"） |
| items[].points | そのグループの配点 |

ポイント:
- 配点はグループ（items）単位です。「イ-エ」の3セルで2点なら、3セル全部合って2点になります。
- 数字の答えは `"2"` のように文字列で書いてください。英字は小文字で判定します（大文字で書いてもOK）。

### 正答データ（CSV）の書き方

ExcelやGoogleスプレッドシートで作る場合はこの形式で、`.csv` で保存してください
（`.xlsx` の読み込みは廃止し、CSVに統一しています）。

```
subject,section,section_title,label,cells,answer,points,pdf
情報Ⅰ,1,小問集合,ア,ア,2,2,kaisetsu.pdf
情報Ⅰ,1,小問集合,イ-エ,イ/ウ/エ,201,2,
情報Ⅰ,2,データの活用,ア,ア,1,3,
```

| 列 | 意味 |
|---|---|
| subject | 科目名 |
| section | 大問番号（1, 2, 3…） |
| section_title | 大問のタイトル |
| label | 解答番号の表示名（例: ア、イ-エ） |
| cells | 解答番号を `/` で区切る（例: イ/ウ/エ） |
| answer | 正答（cells と同じ順・同じ文字数） |
| points | 配点 |
| pdf | 解説PDFのパス（任意。科目の最初の行に書けばOK） |

### 解説PDF

- `data/` フォルダにPDFを置いて、データの `pdf` 欄にファイル名を書くと、
  「解説資料を見る」「科目別の資料を見る」から開けます。
- 外部URL（https://…）も指定できます。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作ります（例: `moshi-scorer`）。
2. このフォルダの中身（`index.html` と `data/` フォルダ）をアップロードしてコミットします。
3. リポジトリの **Settings → Pages** で、Source を「Deploy from a branch」、
   Branch を `main` / `(root)` にして Save。
4. 数分後に `https://<ユーザー名>.github.io/moshi-scorer/` で公開されます。

注意: `data/` の読み込みは http(s) 経由でのみ動きます。ファイルを直接開いた場合（file://）は
内蔵サンプルが表示されます。

## ファイル構成

- `index.html` … アプリ本体
- `data/manifest.json` … テスト一覧
- `data/sample.json` … サンプル正答データ
- `answers-sample.csv` / `answers-sample.json` … 形式の見本（アプリからは読みません）
