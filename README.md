# pds

招待カードの QR から開く案内ページ（GitHub Pages）。

- 公開先: https://umepon0626.github.io/pds/
- `index.html` の `{{ROOM}}`（部屋番号）と `{{FLOOR}}`（階）は、デプロイ時に埋め込まれる

## 当日、部屋番号が分かったら

1. GitHub の **Actions → Deploy → Run workflow** を開く（スマホの GitHub アプリからも可）
2. 部屋番号と階を入力して実行する
3. 1分ほどで公開ページに反映される。ページを開いて確認する

`main` に push したときもデプロイされる。そのときは、リポジトリ変数 `ROOM` / `FLOOR`
（Settings → Secrets and variables → Actions → Variables）を使い、なければ「〇〇〇〇」「〇」と表示する。
