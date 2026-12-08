# Custom Audio Player (PWA)

静的ホスティング（GitHub Pages / Cloudflare Pages）でそのまま公開できる PWA 対応プレイヤー一式です。
検索エンジンへの登録を防ぐため、`index.html` に `noindex, nofollow, noarchive, nosnippet` を設定しています。

## 公開手順（GitHub Pages）

1. 推測されにくい名前のリポジトリを作成します（例：`audio-app-8x4k`）。
2. この ZIP を展開した中身（`index.html`, `manifest.webmanifest`, `sw.js`, `favicon.ico`, `assets/`, `icons/`）をリポジトリのルートにアップロードします。
3. **Settings → Pages → Build and deployment** で `main` / `(root)` を選択して保存します。

## 公開手順（Cloudflare Pages）

1. Cloudflare ダッシュボード → **Workers & Pages → Create → Pages → Upload assets** を開きます。
2. 展開したフォルダをそのままドラッグ＆ドロップしてデプロイします（または GitHub の Private リポジトリと連携）。

## アプリとしてインストール（PWA）

- **Android / PC（Chrome・Edge）**: 画面右上の「アプリ追加」ボタンをクリック
- **iPhone / iPad（Safari）**: 共有ボタン（□↑）→「ホーム画面に追加」をタップ
