# owasp-zap-sandbox

OWASP ZAP (DAST) の動作検証用に、OWASP Juice Shop と GitHub Actions を組み合わせたサンプルです。

## GitHub Actions での自動 ZAP スキャン

`.github/workflows/zap-test.yml` では、OWASP Juice Shop をバックグラウンド起動して、OWASP ZAP の公式 GitHub Action を使ってベースラインスキャンを実行します。

- `report_html.html`、`report_json.json`、`report_md.md` を artifact として保存します。
- GitHub Actions の Job Summary には、生成した `report_md.md` の内容をそのまま表示します。
- ZAP の locale 設定を `ja_JP` にしているため、レポートやアラート詳細は日本語で出力されます。
- GitHub Issue の自動起票・更新は行いません。

## ローカルでの手動検証

### 1. 攻撃対象サーバーを起動

```bash
docker compose up
```

ブラウザで `http://localhost:3000` を開いて、画面が表示されることを確認します。

### 2. ZAP デスクトップ版からリクエストを届かせるための基本設定と注意点

- ZAP のローカルプロキシ既定値は通常 `127.0.0.1:8080` です。
- そのため、Juice Shop 側を `http://localhost:8080` で公開するとポート競合しやすいです。ローカル検証では `3000` か `8081` など別ポートを使うのが安全です。
- ZAP デスクトップ版がローカル PC に入っている場合、スキャン対象 URL はコンテナ内部の `3000` ではなく、ホスト側から見える `http://localhost:3000` を指定します。
- ブラウザ経由で ZAP に通信を通す場合は、利用ブラウザのプロキシを `127.0.0.1` / `8080` に設定してから `http://localhost:3000` にアクセスします。
- ZAP 自体を Docker や別 VM で動かす場合は、ZAP から見た `localhost` はホスト PC を指しません。その場合は `host.docker.internal` かホスト IP を使います。

### 3. Automated Scan などで手動攻撃を始める流れ

1. Juice Shop コンテナを起動した状態で、OWASP ZAP デスクトップ版を起動します。
2. 必要ならブラウザのプロキシを ZAP に向け、`http://localhost:3000` を一度ブラウズしてサイトを ZAP に学習させます。
3. ZAP の `Quick Start` 画面から `Automated Scan` を選びます。
4. Target URL に `http://localhost:3000` を入力します。
5. 必要に応じて Spider を有効にして `Attack` を実行します。
6. スキャン後に `Alerts`、`Sites`、`History` を確認し、検出内容をレビューします。
