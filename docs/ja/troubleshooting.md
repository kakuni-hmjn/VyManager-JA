# トラブルシューティング

| 症状 | 確認事項 |
|---|---|
| GHCR 取得失敗 | ダイジェスト、DNS、接続を確認。公開イメージの取得に個人トークンは不要です。 |
| exec format error | Linux AMD64 専用です。 |
| Permission denied | 配布ダイジェストと UID 1000:1000 を確認。root 実行や chmod 777 は不要です。 |
| DB migration エラー | DB 接続、旧版との migration 整合性を確認。リセットせず復旧手順へ。 |
| UI 起動失敗 | frontend の状態、ログを確認し、必要なら復旧。 |
| 日本語が出ない | 言語セレクター・ブラウザーの再読み込みを確認。 |
| 一部英語が残る | カタログ外文字列・原文維持項目があります。誤訳も含め Issue で報告してください。 |

[Issues](https://github.com/kakuni-hmjn/VyManager-JA/issues) に版、OS、CPU アーキテクチャ、画面、再現手順を添えてください。パスワード、API キー、内部 IP、設定全体などの機密情報は伏せてください。

[導入](installation.md) / [復旧](rollback.md)
