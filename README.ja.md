# VyManager Japanese Edition

VyManagerの非公式日本語化プロジェクトです。
HCによってメンテナンスされています。

An unofficial Japanese localization of VyManager,
maintained by HC.

## 対応バージョン

| 項目 | 内容 |
|---|---|
| 日本語版 | R4.8.1 |
| VyManager | 1.0.0-beta.5 |
| 翻訳カタログ | 138 |
| 翻訳処理対象 | 15,897 |
| 日本語翻訳済み | 15,460 |
| 原文維持 | 437 |
| 実機検証 | VyOS / Linux AMD64 |

## 特徴

- 日本語ロケールの追加
- 既存の英語・中国語ロケールを維持
- ネットワーク関連の専門用語に配慮
- Docker起動スクリプトの権限修正
- VyOS実機での起動確認

## 配布イメージ・導入

Linux AMD64 向けのビルド済みイメージを配布しています。

```bash
docker pull ghcr.io/kakuni-hmjn/vymanager-ja-frontend@sha256:c2b1247f705728523ce5a10c1ef24221a6761ff32e8e23e1adea68382f4c7a76
```

- [既存環境への導入](docs/ja/installation.md)
- [復旧手順](docs/ja/rollback.md)
- [トラブルシューティング](docs/ja/troubleshooting.md)
- [検証結果・制限](docs/ja/validation.md)
- [配布イメージ対応ソース](https://github.com/kakuni-hmjn/VyManager-JA/tree/b062dc59dc902df2a09278a2bb49c8092e8b91cc)
- [Releases](https://github.com/kakuni-hmjn/VyManager-JA/releases)

## ソースコードからのビルド

    docker buildx build --platform linux/amd64 \
      --build-arg VYMANAGER_VERSION=1.0.0-beta.5 \
      --build-arg VYMANAGER_ENV=production \
      -f Dockerfile.frontend \
      -t vymanager-frontend:ja-r4.8.1 \
      --load .

## 既知の制限

ハードコードされた文字列やバックエンド由来の
メッセージには英語が残る場合があります。

すべての画面の翻訳品質を保証するものではありません。
翻訳改善や不具合の報告を歓迎します。

既存環境への導入前には、バージョン互換性を確認し、
設定およびデータベースをバックアップしてください。

## Upstream

https://github.com/Community-VyProjects/VyManager

Base commit:

18a143782dd98d1e35639e92f1c481cf3bafccf5

## License

GNU General Public License v3.

See LICENSE.txt.

This is an unofficial community localization.
