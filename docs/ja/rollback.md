# 復旧手順

事前に保存した旧イメージのローカルタグを使用します。可変の beta タグを pull するだけでは元のバージョンに戻る保証がありません。

## VyOS

導入時に表示された `ROLLBACK`（バックアップ内の `rollback-image`）の値を使います。代替管理経路から、以下の YYYYMMDD-HHMMSS を置換して実行します。

```text
configure
set container name vymanager-frontend image 'localhost/vymanager-frontend:pre-ja-YYYYMMDD-HHMMSS'
compare
commit
exit
```

正常起動・ログインを確認し、他に意図しない変更がなければ `configure` → `save` → `exit`。

## Docker Compose

元のプロジェクトで `compose.rollback.yml` を作成し、旧イメージの実際のタグを指定します。

```yaml
services:
  frontend:
    image: vymanager-frontend:pre-ja-YYYYMMDD-HHMMSS
```

```bash
docker compose -f docker-compose.yml -f compose.rollback.yml up -d --no-deps --pull never frontend
```

既存の Compose ファイル構成に合わせてください。以後も同じ override を使い、UI とログインを確認します。

## DB の異常

イメージの復旧だけでは DB 変更は元に戻りません。マイグレーション失敗・DB 不整合が疑われる場合は利用を中止し、ログ・バックアップを保全して隔離環境で復元を検証してください。`prisma migrate reset`、`db push --accept-data-loss`、`docker compose down -v` などを安易に実行しないでください。
