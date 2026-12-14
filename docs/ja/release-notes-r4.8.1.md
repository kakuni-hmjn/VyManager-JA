# VyManager Japanese Edition R4.8.1

HC による VyManager の非公式日本語化版です。An unofficial Japanese localization maintained by HC.

- VyManager 1.0.0-beta.5 ベース / Linux AMD64
- 138 カタログ、15,897 翻訳処理対象、15,460 日本語翻訳済み、437 原文維持
- 起動スクリプトの権限修正、非 root 実行を維持
- GHCR 匿名取得、独立 DB への39件のマイグレーション、ja/en/zh-CN の HTTP 200・HTML lang を検証済み

## Download

```bash
docker pull ghcr.io/kakuni-hmjn/vymanager-ja-frontend@sha256:c2b1247f705728523ce5a10c1ef24221a6761ff32e8e23e1adea68382f4c7a76
```

Tag: `ghcr.io/kakuni-hmjn/vymanager-ja-frontend:ja-r4.8.1`

## Documentation

- [導入 / Installation](https://github.com/kakuni-hmjn/VyManager-JA/blob/ja-r4.8.1/docs/ja/installation.md)
- [復旧 / Rollback](https://github.com/kakuni-hmjn/VyManager-JA/blob/ja-r4.8.1/docs/ja/rollback.md)
- [検証結果 / Validation](https://github.com/kakuni-hmjn/VyManager-JA/blob/ja-r4.8.1/docs/ja/validation.md)
- [Corresponding build source](https://github.com/kakuni-hmjn/VyManager-JA/tree/b062dc59dc902df2a09278a2bb49c8092e8b91cc)

Pre-release: full backend integration, authenticated router operations, all-screen translation review, ARM64 and general installation testing remain unverified. Back up your existing configuration and database before changing images.

Original project: [Community-VyProjects/VyManager](https://github.com/Community-VyProjects/VyManager). GPL v3; see LICENSE.txt. This is not an official upstream release.
