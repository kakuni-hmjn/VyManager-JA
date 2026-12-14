# R4.8.1 検証結果

2026-12-14、非公式 pre-release。

- [GitHub Actions](https://github.com/kakuni-hmjn/VyManager-JA/actions/runs/49201989725): success
- ビルド元: [b062dc59](https://github.com/kakuni-hmjn/VyManager-JA/tree/b062dc59dc902df2a09278a2bb49c8092e8b91cc)
- GHCR digest: `sha256:c2b1247f705728523ce5a10c1ef24221a6761ff32e8e23e1adea68382f4c7a76`
- Linux AMD64、UID/GID 1000:1000
- VyOS 上で匿名 pull と entrypoint の読み取り・実行権限を確認
- Mac 上の Docker で隔離した PostgreSQL 16 に対し39件のマイグレーションを適用、migrate status で最新状態を確認
- `/login` の HTTP 200 と HTML lang 属性を ja / en / zh-CN で確認
- Next.js 起動ログ: Ready in 181ms（当該試験の実測）
- 以前のローカル版 R4.8.1 の VyOS 実機起動も確認済み

未検証: GHCR 版の実運用 backend との結合、既存アカウントでのログイン、ルーター設定操作、全画面の翻訳品質、全構成での切替手順、ARM64。独立試験では本番 DB やルーター設定を変更していません。HTTP 200 は全機能の正常性を保証するものではありません。
