# TripVlog ランディングページ

単一HTML（`index.html`）＋埋め込みCSSのみ。ビルド不要・どこでも即ホストできます。

## ローカルで見る
`index.html` をダブルクリックでブラウザが開きます。

## スクショを入れる
`screenshots/` に画像を入れるだけ（`screenshots/README.txt` 参照）。無くても崩れません。

## 公開（ホスティング）方法 — どれでもOK

### A. GitHub Pages（無料・おすすめ）
1. 新しい公開リポジトリを作る（例 `tripvlog-lp`）
2. `index.html` と `screenshots/` をpush
3. リポジトリ Settings → Pages → Branch を `main` / root に → 保存
4. 数分後 `https://<ユーザー名>.github.io/tripvlog-lp/` で公開

### B. Vercel / Netlify（ドラッグ&ドロップ）
- Netlify: https://app.netlify.com/drop に `landing` フォルダをドラッグするだけで即公開
- Vercel: フォルダをデプロイ（静的サイトとして自動認識）

### C. 自社ドメイン（link-ai.co.jp など）
- `index.html` と `screenshots/` をサーバーにアップロードするだけ

## 編集ポイント
- App StoreリンクURL: `https://apps.apple.com/jp/app/tripvlog/id6779697639`（`index.html` 内に3箇所）
- 文言・色（`:root` の `--accent` 等）は `index.html` 内のCSSで調整可
- 英語版が欲しい場合は `index_en.html` を作って文言を差し替え（依頼すれば作成します）
