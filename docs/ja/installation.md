# 日本語版の導入 — R4.8.1

既存の VyManager 1.0.0-beta.5 のフロントエンドを置き換える非公式 pre-release です。新規インストールや異なるバージョンからのアップグレードを目的としたものではありません。Linux AMD64 を対象とします。

- [対応ソース（ビルド元コミット）](https://github.com/kakuni-hmjn/VyManager-JA/tree/b062dc59dc902df2a09278a2bb49c8092e8b91cc)
- [Upstream](https://github.com/Community-VyProjects/VyManager/tree/18a143782dd98d1e35639e92f1c481cf3bafccf5)
- [検証結果・制限](validation.md)

既存の backend が当該ベースと互換であることを確認してください。可変の `beta` タグやバージョン文字列だけでは互換性を保証できません。管理経路の予備、メンテナンス時間、復元可能な DB・設定バックアップを用意し、未コミット・未保存変更がない状態から開始してください。

検証済みイメージ（ダイジェスト固定）:

```text
ghcr.io/kakuni-hmjn/vymanager-ja-frontend@sha256:c2b1247f705728523ce5a10c1ef24221a6761ff32e8e23e1adea68382f4c7a76
```

## A. VyOS on-box

公式インストーラーの標準コンテナ名を使用する既存環境向けです。導入手順全体はまだ一般環境での実機検証を完了していません。事前検査は通常の操作モードで行います。

### バックアップと事前検査

```bash
bash <<'BASH'
set -Eeuo pipefail
umask 077
FE=vymanager-frontend
DB=vymanager-postgres
REF='ghcr.io/kakuni-hmjn/vymanager-ja-frontend@sha256:c2b1247f705728523ce5a10c1ef24221a6761ff32e8e23e1adea68382f4c7a76'
test "$(uname -m)" = x86_64
sudo podman exec "$FE" node -e 'if(require("/app/package.json").version!=="1.0.0-beta.5")process.exit(1)'
sudo podman pull "$REF"
sudo podman exec "$FE" /app/node_modules/.bin/prisma migrate status
OLD=$(sudo podman exec "$FE" sh -ec 'cd /app; find prisma/migrations -type f -name migration.sql -exec sha256sum {} + | LC_ALL=C sort')
NEW=$(sudo podman run --rm --pull=never --network=none --entrypoint sh "$REF" -ec 'cd /app; find prisma/migrations -type f -name migration.sql -exec sha256sum {} + | LC_ALL=C sort')
test -n "$OLD" && test "$OLD" = "$NEW" || exit 1
STAMP=$(date +%Y%m%d-%H%M%S)
ROLLBACK="localhost/vymanager-frontend:pre-ja-$STAMP"
LOCAL="localhost/vymanager-frontend:ja-r4.8.1"
BACKUP="$HOME/vymanager-ja-backup-$STAMP"
mkdir -m 700 "$BACKUP"
sudo cat /config/config.boot > "$BACKUP/config.boot"
sudo podman exec "$DB" sh -ec 'exec pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > "$BACKUP/database.dump"
test -s "$BACKUP/database.dump"
sudo podman exec -i "$DB" pg_restore -l < "$BACKUP/database.dump" > /dev/null
sudo podman tag "$(sudo podman inspect --format '{{.Image}}' "$FE")" "$ROLLBACK"
sudo podman tag "$REF" "$LOCAL"
printf '%s\n' "$ROLLBACK" > "$BACKUP/rollback-image"
printf 'BACKUP=%s\nROLLBACK=%s\nPRECHECK=PASS\n' "$BACKUP" "$ROLLBACK"
BASH
```

エラーや migration の差異があれば中止してください。ダンプ一覧検査は完全な復元試験ではありません。バックアップには秘密情報が含まれるので別の安全な場所にも保存し、復元方法を確認してください。

### 切り替え

VyOS CLI で一行ずつ実行します。

```text
configure
set container name vymanager-frontend image 'localhost/vymanager-frontend:ja-r4.8.1'
compare
```

差分が frontend の image のみである場合に限り `commit` → `exit`。短時間 UI が停止します。まだ `save` しないでください。

```bash
sudo podman ps -a
sudo podman inspect --format 'IMAGE={{.Config.Image}} STATUS={{.State.Status}}' vymanager-frontend
sudo podman logs --tail 50 vymanager-frontend
```

既存 UI URL でログイン、言語選択、読み取り専用のルーター情報表示を確認します。問題がなく他に未保存変更がない場合に限り `configure` → `save` → `exit`。異常時は [復旧](rollback.md) へ。

## B. Docker Compose

公式インストーラーが生成した既存プロジェクトを対象とした参考手順です。Compose の切り替え自体は未実機検証です。元のプロジェクト名、環境変数、Compose ファイル指定を維持してください。

元のプロジェクトディレクトリで設定、`.env`、DB をバックアップしてください。DB ダンプ例（標準の postgres サービス）:

```bash
umask 077
docker compose exec -T postgres sh -ec 'exec pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > "vymanager-pre-ja-$(date +%Y%m%d-%H%M%S).dump"
```

復元可能性、旧 frontend のバージョン、現在のマイグレーション状態、対応する backend を確認します。次の事前検査で新旧 migration SQL が一致しなければ中止してください。

```bash
bash <<'BASH'
set -Eeuo pipefail
REF='ghcr.io/kakuni-hmjn/vymanager-ja-frontend@sha256:c2b1247f705728523ce5a10c1ef24221a6761ff32e8e23e1adea68382f4c7a76'
test "$(uname -m)" = x86_64
docker compose exec -T frontend node -e 'if(require("/app/package.json").version!=="1.0.0-beta.5")process.exit(1)'
docker compose exec -T frontend /app/node_modules/.bin/prisma migrate status
docker pull "$REF"
OLD=$(docker compose exec -T frontend sh -ec 'cd /app; find prisma/migrations -type f -name migration.sql -exec sha256sum {} + | LC_ALL=C sort')
NEW=$(docker run --rm --network none --entrypoint sh "$REF" -ec 'cd /app; find prisma/migrations -type f -name migration.sql -exec sha256sum {} + | LC_ALL=C sort')
test -n "$OLD" && test "$OLD" = "$NEW" || exit 1
ROLLBACK="vymanager-frontend:pre-ja-$(date +%Y%m%d-%H%M%S)"
docker tag "$(docker inspect --format '{{.Image}}' "$(docker compose ps -q frontend)")" "$ROLLBACK"
printf 'ROLLBACK=%s\nPRECHECK=PASS\n' "$ROLLBACK"
BASH
```

`compose.ja.yml` を新規作成（既存ファイルは上書きしない）:

```yaml
services:
  frontend:
    image: ghcr.io/kakuni-hmjn/vymanager-ja-frontend@sha256:c2b1247f705728523ce5a10c1ef24221a6761ff32e8e23e1adea68382f4c7a76
```

元ファイルが `docker-compose.yml` で他の override がない場合の例:

```bash
docker compose -f docker-compose.yml -f compose.ja.yml up -d --no-deps frontend
docker compose -f docker-compose.yml -f compose.ja.yml ps
docker compose -f docker-compose.yml -f compose.ja.yml logs --tail 50 frontend
```

以後も同じ Compose ファイル指定を使用します。backend、postgres、migrate は再生成しません。既存 UI、ログイン、読み取り操作を確認してください。失敗時は [復旧](rollback.md) へ。

## 日本語を選択する

言語セレクターで「日本語」を選択します。必要に応じブラウザーを再読み込みしてください。既存の英語・簡体中国語も維持しています。
