# Gua Project 総合案内

Gua、Gua Playtest、Gua QA、Gua Cloud の役割と、Godot・Unity のサンプルを紹介する日本語サイトです。製品ごとの手順や仕様は各プロジェクトのドキュメントへ案内します。

## 編集と確認

本文とリンクは `docs/index.html`、配色とレイアウトは `docs/style.css` にあります。ビルドは不要です。`docs/index.html` をブラウザーで開くか、リポジトリ直下で `python -m http.server 8000 --directory docs` を実行して [ローカルサイト](http://localhost:8000/) を確認できます。

## GitHub Pages

初回は main ブランチにファイルを push し、リポジトリの Settings → Pages → Build and deployment で **Deploy from a branch**、**main**、**/docs** を選択して保存します。その後は main の更新が反映されます。公開先は [GitHub Pages](https://gua-project.github.io/gua-group-docs/) です。
