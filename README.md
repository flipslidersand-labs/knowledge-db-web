# Knowledge DB - Web Frontend

Release type: `site`

Next.js + Tailwind CSS で構築された Knowledge DB の検索フロントエンド。

## Status / 現状

- Updated: 2026-12-26
- Stage: The search page for papers and articles is built and published on GitHub Pages. The page code last changed on 2026-10-03; since then only dependencies, CI and docs have been updated.
- Next: Merge PR #18 (Node 20 to 22 in tests) and PR #17 (add a CHANGELOG). Nothing is planned after that.

- 更新日: 2026-12-26
- 段階: 論文と記事を検索する画面ができていて、GitHub Pages に公開している。画面のコードの変更は 2026-10-03 が最後で、その後は依存、CI、文書の更新だけ。
- 次にやること: テストで使う Node を 20 から 22 に上げる PR #18 と、CHANGELOG を足す PR #17 を取り込む。その先の決まった予定はない。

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
