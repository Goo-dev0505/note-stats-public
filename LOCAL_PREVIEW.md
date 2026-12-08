# ダッシュボードをローカルで確認する

リポジトリ一式を取得し、ルートで次のコマンドを実行します。

```bash
python3 -m http.server 8000
```

| 画面 | ローカルURL |
|---|---|
| [判断用ダッシュボード](docs/v2.html) | `http://localhost:8000/docs/v2.html` |
| [詳細ダッシュボード](docs/index.html) | `http://localhost:8000/docs/index.html` |

ダッシュボードは既定で公開済みCSVを読み込みます。手元のCSVで確認するときは、確認用のHTMLコピーで取得先を `../data/` に設定します。リポジトリのルートを配信すると、同じサーバー経由でHTMLと `data/` を開けます。
