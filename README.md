# 体重日記 (Weight Diary)

React + Vite 製の体重・食事管理アプリ。データはブラウザの localStorage に保存されます。

## 開発

```bash
npm install
npm run dev      # 開発サーバー (http://localhost:5173)
```

## 本番ビルド

```bash
npm run build    # dist/ に静的ファイルを出力
npm run preview  # ビルド結果をローカルで確認
```

## Vercel へのデプロイ

このリポジトリは Vite プロジェクトとして構成されています。Vercel は `vercel.json`
に従って自動的に以下を実行します。

- Build Command: `npm run build`
- Output Directory: `dist`

以前は CDN 版 React + Babel Standalone (`type="text/babel"`) をブラウザ上で
コンパイルしていたため、本番環境で白画面になることがありました。現在は通常の
Vite ビルドに移行し、JSX はビルド時にコンパイルされ、`type="module"` の
バンドル済み JS として配信されます。
