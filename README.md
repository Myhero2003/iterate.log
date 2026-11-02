# Iterate.log

Flask + Markdown で作った個人サイトです。自己紹介をトップに置き、**作品（Works）・グラフィック（Graphics）・月ごとの振り返り（Log）** を1か所にまとめています。

記事も作品もすべて Markdown で管理していて、ファイルを置けばページが増えます。Vercel にデプロイしています。

## ページ構成

| URL | 内容 |
|---|---|
| `/` | 自己紹介。代表作3件・グラフィック3枚・成長グラフ・最近の記録の抜粋 |
| `/works` | 作品一覧。**並べ替え（おすすめ / 新しい / 古い）とタグ絞り込み**つき |
| `/works/<id>` | 作品の詳細 |
| `/graphics` | グラフィックの一覧。カードにカーソルを重ねると暗幕が降りてタイトルが出る |
| `/graphics/<id>` | グラフィックの詳細（画像＋制作メモ） |
| `/log` | 振り返りの一覧 |
| `/log/<daily\|monthly>/<filename>` | 振り返りの詳細 |
| `/profile` | 経歴・強み・スキル・GitHubリポジトリ・noteの記事 |

存在しないURLは、サイトのデザインに合わせた 404 ページを返します。

## 特徴

- **外部サービスの自動取得**
  - GitHub の公開リポジトリ（API）と、note の最新記事（RSS）を Profile ページに自動表示
  - どちらも**1時間キャッシュ・タイムアウト4秒**。取得に失敗してもページは壊れず、リンクだけが残る
- **成長グラフ**：月次の振り返りの `career_growth` を折れ線で表示（`SHOW_CONDITION` を `True` にすると `condition` も表示）
- **テーマ切り替え**：画面右下の固定ボタンで Sharp（明るい）/ Dark を切り替え。選択は localStorage に保存
- **レスポンシブ**：640px 以下ではナビがハンバーガーメニューになる。JavaScript が無効でもリンクは並んだまま
- 依存は Flask・Markdown・PyYAML のみ。外部 API の取得は標準ライブラリ（`urllib` / `xml.etree`）

## ローカルでの起動

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

<http://127.0.0.1:5000/> が開きます（`.claude/launch.json` から起動する場合はポート 5055）。

## ディレクトリ構成

```text
iterate.log/
├── api/index.py              Vercel の入口
├── app.py                    ルーティングと Markdown の読み込み
├── content/
│   ├── profile.md            プロフィール（見出し・自己紹介・経歴・スキル）
│   └── designs/*.md          グラフィック作品
├── works/*.md                作品
├── reflections/
│   ├── daily/*.md            日次の振り返り
│   └── monthly/*.md          月次の振り返り
├── static/
│   ├── img/                  作品・グラフィックの画像
│   ├── svg/                  アイコン
│   └── favicon-32.png ほか   サイトアイコン
├── templates/
│   ├── base.html             共通レイアウト（ナビ・テーマ切替）
│   ├── index.html            トップ（自己紹介）
│   ├── log.html / detail.html
│   ├── works.html / works_detail.html
│   ├── graphics.html / graphics_detail.html
│   ├── profile.html
│   ├── _github_repos.html    GitHubリポジトリ一覧の部品
│   ├── _note_articles.html   note記事一覧の部品
│   ├── 404.html
│   └── *-template.md         新規記事を書くときのひな形
└── vercel.json
```

## Markdown の書き方

### 月次の振り返り — `reflections/monthly/iterate-YYYY-MM.md`

```md
---
title: "Iterate: 2026年10月の振り返り"
date: "2026-10-31"
condition: 4        # 1-5
career_growth: 4    # 1-5
tags: ["仕事", "個人開発"]
---

## 📅 今月の総括
...
```

ひな形は `templates/monthly-template.md`。**グラフの月はファイル名の `YYYY-MM` から判定**します（「4月分を5月1日に書く」場合でも正しく並ぶため）。

### 作品 — `works/*.md`

```md
---
title: "TAIKAI PASS — 出場した大会を、首かけパスとして集める"
period: "2026年9月 — 現在"      # 先頭の「YYYY年M月」が並べ替えに使われる
tags: ["Next.js", "TypeScript"] # 絞り込みのタグになる
summary: "1〜2行の概要"
thumbnail_svg: "controller.svg" # static/svg/ のアイコン
cover: "taikai-pass-lp.jpg"     # トップに出すときの画像（static/img/ から）
featured: true                  # トップの代表作に出す
order: 8                        # 「おすすめ順」の並び
---
```

`featured: true` が1つも無い場合、トップには**新しい順に3件**が出ます。

### グラフィック — `content/designs/*.md`

```md
---
title: "note記事バナー"
role: "Graphic Design"
date: "2026-08-14"
tools: ["Affinity Designer"]
summary: "1〜2行の概要"
thumbnail: "designs/xxx-thumb.jpg"  # 一覧用（640px程度）
images: ["designs/xxx.jpg"]         # 詳細用（原寸）
---
```

ひな形は `templates/design-template.md`。日付の新しい順に並びます。

### プロフィール — `content/profile.md`

Front Matter で、トップとプロフィールページの内容をまとめて管理します。

```yaml
headline: "作って、描いて、現場に立つ。"   # トップの大見出し
tagline:  "本業はエンジニア。..."          # 見出しの下の一文
intro: |                                   # トップの自己紹介（1行＝1段落）
  1行目
  2行目
timeline: [...]   # 経歴
identity: [...]   # 強み
skills:   [...]   # スキル（static/svg/ のアイコンを指定可）
```

本文側には `<!--github-repos-->` と `<!--note-articles-->` のコメントを置いた場所に、GitHub と note の一覧が差し込まれます。

## Vercel へのデプロイ

`vercel.json` で全ルートを `api/index.py` に向けています。

- Build: `@vercel/python`
- Entry point: `api/index.py`（`app.py` の `app` を読み込む）

```bash
vercel
```

## メモ

- `date` は `YYYY-MM-DD` / `YYYY-MM` / `YYYY/MM/DD` / `YYYY.MM.DD` に対応。無い記事は一覧の末尾
- ファイル名がそのまま URL になるため、重複しない名前をつける
- 画像は、一覧用に小さいもの・詳細用に原寸、と分けると表示が軽くなる
- GitHub API は未認証だと 60リクエスト/時。頻発するようなら `Authorization` ヘッダーを足す（**トークンは環境変数から読むこと**）
