# 分析: knowledge-db-web

- 更新日: 2026-12-27
- 対象: `8018e24`
- 結論: 良い点は、直近 30 件の CI がすべて成功していること。弱点は、再検索の失敗時に誤った表示が出て、画面本体のテストが無いこと。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。読んだのは `app/`、Vitest の設定、git の履歴、GitHub の Issue・PR・実行の記録です。README、`CLAUDE.md`、`AGENTS.md`、`.github/workflows/`、`package.json`、`next.config.ts` の中身は未確認です。コードは動かさず、公開中の画面と検索 API も見ていません。

## 指針

- 画面の状態を直すときは `app/page.tsx` で行う。`results`・`searchData`・`error`・`loading` の 4 つの組み合わせで表示が決まるので、成功・0 件・失敗・再検索の失敗をそれぞれ確かめる。
- テストは `app/components/__tests__/` の書き方(Vitest と Testing Library)に合わせる。`fetch` は差し替え、実際の API には触れない。
- 改修の前に open の PR #17・#18・#19 を確かめ、同じ変更を重ねて作らない。#18 の本文には `deploy.yml` に Node 20 の指定が残るとあるので(ファイルは未確認)、#18 を取り込むときに合わせて見る。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 進み方 | 注意 | 最後のコミットは 2026-11-23。open の PR は #17(11-23)・#18(11-29)・#19(12-26)の 3 本で、どれも `MERGEABLE`。open の Issue は無い(#1・#2 は closed) |
| 品質とテスト | 注意 | テストのファイルは `SearchForm` と `SearchResults` の 2 つだけで、通信と表示の切り替えを持つ `app/page.tsx` のテストは無い(R1) |
| CI と配信 | 良い | `gh run list` の直近 30 件はすべて成功。`8018e24` への push では Quality・gitleaks・Deploy to GitHub Pages が成功。公開中の画面が動くかは未確認 |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: 配信の実行は 2026-11-23 に成功している。画面のコードは `app/` の 4 つの `.tsx` と小さく、手入れの量は少ないと見られる。
- まとめる材料: このリポは画面だけで、検索と集計は別の API(`/search`・`/stats`)に頼る。API 側の置き場所と、まとめる手間は未確認。
- archive の材料: 2026-11-23 より後のマージが無い。
- 決めるのに要る事実: 画面が今も使われているか、API が動き続けるか。どちらも未確認。

## 改善点

### R1 再検索が失敗したときに「結果がありません」を出さない

- 優先: 中
- 観点: 品質とテスト
- 状態: 未着手
- 根拠: `app/page.tsx` の `handleSearch` は、開始時に `results` を空にするが(55 行)、`searchData` は消さない。一度成功した後の検索が失敗すると、`searchData` は前の値、`results` は空、`loading` は false になる。このため 135 行の条件が成り立ち、エラーと一緒に、前の検索語で「検索結果がありません」と出る。コードを読んだ判断で、実行はしていない
- 直し方: `app/page.tsx`(TypeScript)で、検索の開始時に `searchData` も `null` に戻すか、135 行の条件に `!error` を足す。開始時に戻す場合は、検索中に 145 行の初期表示が出ないようにする。`app/components/__tests__/page.test.tsx` を足し、`fetch` を差し替えて「成功の後に失敗」を確かめる
- 完了条件: 追加したテストが、直す前は失敗し、直した後は成功する。失敗時はエラーだけが出て、「検索結果がありません」が無い
- Issue: なし

### R2 画面の言語の指定と、テスト名の食い違いを直す

- 優先: 低
- 観点: 品質とテスト
- 状態: 未着手
- 根拠: 画面の文言は日本語だが、`app/layout.tsx` 27 行は `lang="en"`。`SearchForm.test.tsx` 13 行のテスト名は「trimmed query」だが、入力に前後の空白が無く(19 行)、`SearchForm.tsx` 16 行は `query` を切り詰めずに渡す
- 直し方: `app/layout.tsx`(TypeScript)を `lang="ja"` にする。`SearchForm.tsx` は `onSearch(query.trim())` にし、テストの入力に前後の空白を足す
- 完了条件: `grep -n 'lang="ja"' app/layout.tsx` が 1 行出る。前後に空白のある入力で、`onSearch` が空白なしの値を受けるテストが成功する
- Issue: なし
