# Filteet AI Coding Guidelines

## 1. プロダクト開発哲学 ＆ アーキテクチャ原則
- **ゼロ知識プライバシー**: Freeプランの日記本文は絶対に外部API（バックエンド/クラウド）へ送信しない。
- **暗号化の徹底**: SQLiteへのアクセスは常に SQLCipher (AES-256) を経由する。
- **設計書の厳守**: 実装は `docs/` 配下の要件定義・DB設計・API仕様書に完全準拠する。

## 2. コーディング規約
### Rust (Tauri Core & Axum)
- `unwrap()` や `panic!` はテストコード以外で使用禁止。エラーハンドリングは `thiserror` / `anyhow` と `?` を使用。
- 非同期タスクキューは `apalis` を使用（内製タイマーやBullMQの独自実装は行わない）。
- エラーレスポンスは RFC 7807 (Problem Details) 形式にマッピングする。

### Frontend (React 18 + TypeScript)
- UIライブラリは `shadcn/ui` + `TailwindCSS` を使用。
- サーバー状態は `TanStack Query`、UIローカル状態は `Zustand` で管理。
- Tauri IPC呼び出し時は、`docs/06_api_specification.md` で定義した型定義を厳格に使用。

## 3. コミット ＆ ドキュメント運用
- コミット規約: Conventional Commits（例: `feat(core): 5分クーリングオフガードの実装`）
- コード修正によってAPI仕様やDB構造に変更が生じる場合、必ず関連ドキュメント（`docs/`）も同時に更新する。