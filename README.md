# Gua Project 総合案内

Gua、Gua Playtest、Gua QA、Gua Cloud の役割と、Godot・Unity のサンプルを紹介する英語・日本語のサイトです。製品ごとの手順や仕様は各プロジェクトのドキュメントへ案内します。

## 編集と確認

本文とリンクは英語版が `docs/index.html`、日本語版が `docs/ja/index.html`、配色とレイアウトは `docs/style.css` にあります。ビルドは不要です。リポジトリ直下で `python -m http.server 8000 --directory docs` を実行して [ローカルサイト](http://localhost:8000/) を確認できます。ルートの `/` は英語版、`/ja/` は日本語版です。GitHub Pages のプロジェクト URL でも、公開パスを基準に同じ構成で表示します。

## GitHub Pages

初回は main ブランチにファイルを push し、リポジトリの Settings → Pages → Build and deployment で **Deploy from a branch**、**main**、**/docs** を選択して保存します。その後は main の更新が反映されます。公開先は [GitHub Pages](https://gua-project.github.io/gua-group-docs/) です。

## お問い合わせ

英語版は `docs/contact/index.html`、日本語版は `docs/ja/contact/index.html` です。共通の `docs/style.css` に加えて `docs/contact.css` を読み込みます。フォームは Formspree に直接 POST します。動作確認の際は実際の問い合わせが届かないよう、送信先へのリクエストをブラウザで遮断してください。
