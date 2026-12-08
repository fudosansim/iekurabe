# イエくらべ（仮）

マイホーム購入 vs 賃貸（＋NISA運用）の35年シミュレーター。`index.html` 1枚で動く静的サイトです。

## GitHub Pagesで公開する手順

1. GitHubで新しいリポジトリを作成（例：`iekurabe`）。購入者限定にしたい場合も、Pagesを使うにはPublicリポジトリ（無料プラン）が必要です。
2. `index.html` をリポジトリの直下にアップロード（「Add file」→「Upload files」→「Commit changes」）。
3. リポジトリの「Settings」→「Pages」を開く。
4. 「Build and deployment」の Source を「Deploy from a branch」、Branch を `main` ／ `/(root)` にして「Save」。
5. 1〜2分後、`https://<ユーザー名>.github.io/iekurabe/` で公開されます。このURLをnote記事の有料部分に貼ってください。

## 仕様メモ

- 外部読み込みはグラフ用の Chart.js（jsDelivr CDN）のみ。読み込めない場合も数値の計算・表示は動きます。
- 入力値はブラウザの localStorage（キー：`iekurabe_v1`）に自動保存。サーバー送信はありません。
- `<meta name="robots" content="noindex, nofollow">` で検索エンジンに載りにくくしています（URLを知っている人は誰でも開けます）。
- デフォルト値を変えたいときは、`index.html` 内の `const DEFAULTS = { ... }` を編集してください。
