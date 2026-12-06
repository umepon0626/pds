# pds

招待カードの QR から開く案内ページ（GitHub Pages）。

- 公開先: https://umepon0626.github.io/pds/
- `index.html` の `{{ROOM}}`（部屋番号）と `{{FLOOR}}`（階）は、デプロイ時に `room.json` の値で埋まる

## 当日、部屋番号が分かったら

1. `room.json` の `room` と `floor` を書き換えて `main` に push する
   （GitHub のブラウザやスマホアプリで `room.json` を開き、鉛筆アイコンから編集して Commit してもよい）
2. 1分ほどで公開ページに反映される。ページを開いて確認する
