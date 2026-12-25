# webpro_06

Webプログラミングの授業で作成したプログラムです．

- 情報変革科学部 情報工学科　26G1118　三部楓侑

## スプラトゥーン3 データ参照システム（レポート課題）

ゲーム『スプラトゥーン3』のデータを参照する3つのWebアプリケーションです．
3つとも1つのサーバプログラム `splatoon.js` で動き，同じ操作（REST）で一覧・詳細・追加・編集・削除ができます．

| システム | URL | できること |
|---|---|---|
| ブキ参照システム | `/weapon` | 武器種・サブ・スペシャルで並べ替え，武器種で絞り込み |
| ギア参照システム | `/gear` | ブランド・ギアの効果で並べ替え，部位で絞り込み |
| ステージ参照システム | `/stage` | 初登場作品で並べ替え・絞り込み |

### 起動方法

```
$ git clone https://github.com/kaede32340519-art/webpro_06.git
$ cd webpro_06
$ npm install
$ node splatoon.js      （または npm start）
```

起動したら，ブラウザで http://localhost:8080/ を開きます．停止は Ctrl+C です．

### 仕様書

- 仕様書（利用者向け・管理者向け・開発者向け）：[PDF](docs/report.pdf)（TeXのソース：[docs/report.tex](docs/report.tex)，Markdown版：[docs/report.md](docs/report.md)）
- [開発者用仕様書（仮）](spec.md)
- [作業のタスクリスト](tasks.md)

## 授業で作成したそのほかのプログラム

| ファイル | 内容 |
|---|---|
| `app5.js` | 挨拶・おみくじ・じゃんけん・京葉線データベース（`/keiyo2`，CRUD）・焼肉メニュー |
| `app8.js` | 掲示板（BBS） |
| `wpro06.md`，`wpro08.md`，`wpro10.md` | 各回の「やってみよう」の記録とページ遷移図 |
