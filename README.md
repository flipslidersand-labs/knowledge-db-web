# Knowledge DB - Web Frontend

Release type: `site`

Next.js + Tailwind CSS で構築された Knowledge DB の検索フロントエンド。

## Status / 現状

- Updated / 更新日: 2026-12-27
- Stage / 段階: Built; last GitHub Pages deploy run succeeded on 2026-11-23, no merges since / 作成済み。GitHub Pages への配信の実行は 2026-11-23 に成功し、その後のマージは無い
- Next / 次にやること: Review the three open pull requests (#17, #18, #19) / open の PR 3 本(#17・#18・#19)を確かめる

## Analysis / 分析

- [Analysis](docs/analysis.md) (Japanese): guidelines for changes, assessment, and improvements / 改修の指針・観点別の評価・改善点
- [Metrics](docs/metrics.csv): weekly commits, pull requests, and issues / 週ごとのコミット・PR・Issue など

## 機能

- 🔍 **Full Text Search** - PostgreSQL の Full Text Search で高速検索
- 📊 **統計情報表示** - 登録文書数、データソース数など
- 📱 **レスポンシブデザイン** - モバイル対応
- ⚡ **高速検索** - 平均応答時間 < 100ms

## セットアップ

### 環境変数設定

```bash
cp .env.example .env.local
# .env.local を編集して NEXT_PUBLIC_API_URL を設定
```

開発環境:
```
NEXT_PUBLIC_API_URL=http://localhost:3000/api
```

### インストール & 実行

```bash
npm install
npm run dev
```

ブラウザで `http://localhost:3000` を開きます。

## ビルド & デプロイ

### 本番ビルド

```bash
npm run build
npm start
```

### GitHub Pages へのデプロイ

`main` ブランチへの push で `.github/workflows/deploy.yml` が自動的に静的ビルド
（`next.config.ts` の `output: "export"`）を実行し、GitHub Pages へデプロイする。

公開URL: https://flipslidersand-labs.github.io/knowledge-db-web/

手動実行する場合は Actions タブから `Deploy to GitHub Pages` workflow を
`workflow_dispatch` で起動する。

## 構成

```
app/
├── page.tsx              # メイン検索ページ
├── components/
│   ├── SearchForm.tsx    # 検索入力フォーム
│   └── SearchResults.tsx # 検索結果表示
└── globals.css           # グローバルスタイル
```
