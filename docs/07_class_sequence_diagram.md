# クラス図 ＆ シーケンス図仕様書：Filteet（フィルティート）

| 項目 | 内容 |
| --- | --- |
| **文書名** | Filteet クラス図・シーケンス図 詳細設計仕様書 |
| **作成日** | 2026年8月22日 |
| **対象バージョン** | 2.1.0 (thiserror型定義・async_traitモック設計反映版) |
| **上位ドキュメント** | `02_requirements.md`（要件定義書）, `03_architecture.md`（アーキテクチャ設計書）, `05_database_design.md`（DB論理設計書）, `06_api_specification.md`（API仕様書） |

---

## 1. クラス構造鳥瞰図 (Class Architecture Overview)

Filteetのソフトウェア構造は、クライアント端末内でプライバシーを厳格に保護する **「Client Domain (Tauri 2.0 Rust Core)」** と、組織合議・AI審査・配信スタックを司る **「Cloud Service Domain (Axum Backend Engine)」** の2つの独立したモジュール群で設計されています。

![](./wireframes/class_diagram_overview.svg)
---

## 2. クラス詳細設計 (Class Specifications)

### 2.1 クライアントドメイン (Tauri Core / Rust)

#### (1) `LocalPostController` (Tauri IPC ハンドラー)

* **役割**: React UI からの `invoke` リクエストを受信し、入力バリデーションおよび各サービスクラスの呼び出しを実行。
* **主要メソッド**:
* `save_local_post(content: String, is_sensitive: Option<bool>, media_paths: Option<Vec<String>>) -> Result<PostItem, LocalError>`
* `trigger_manual_share(post_id: String) -> Result<ManualShareResult, LocalError>`
* `search_posts(query: String, filter: PostFilter) -> Result<Vec<PostItem>, LocalError>`



#### (2) `CoolingOffGuardService` (5分クーリングオフガード判定)

* **役割**: 手動共有ボタンの解錠制限（5分タイマー）および認知冷却期間のチェック。
* **主要メソッド**:
* `calc_unlock_time(created_at: DateTime<Utc>) -> DateTime<Utc>`: `created_at + 5分` を算出。
* `is_guarded(unlocked_at: DateTime<Utc>) -> bool`: 現在時刻が解錠日時未満か判定。
* `check_manual_share_permission(post: &Post, settings: &UserSettings) -> Result<(), GuardError>`: ガード有効時、5分未満の共有試行を拒否。



#### (3) `SqliteRepository` (SQLCipher データアクセス)

* **役割**: 暗号化ローカルSQLiteに対するCRUDおよびFTS5トリグラム全文検索SQLの実行。
* **主要メソッド**:
* `insert_post(post: &Post) -> Result<(), DbError>`
* `query_fts5(trigram_query: &str) -> Result<Vec<Post>, DbError>`
* `update_manual_share_flag(post_id: &str, is_shared: bool) -> Result<(), DbError>`



#### (4) `FtsTrigramSearchService` (全文検索エンジン)

* **役割**: ユーザーの自然言語検索クエリを FTS5 トークナイザーに適したトリグラム表現（`tag:`, `is:`, `risk:` コマンド抽出含む）へ変換。

---

### 2.2 クラウドサービスドメイン (Axum Backend / Rust)

#### (1) `ConsensusEngine` (合議判定 ＆ 動的母数解決)

* **役割**: 監督者からの承認/非承認投票の集計、全員一致/多数決ルールの検証、および**制限時間満了時の未対応者除外・動的判定**の実行。
* **主要メソッド**:
* `evaluate_vote(request_id: Uuid, decision: VoteDecision) -> Result<ConsensusResult, EngineError>`
* `resolve_timeout(request_id: Uuid) -> Result<ConsensusResult, EngineError>`: 未回答の監督者を `is_active = FALSE` へ変更し、残った有効回答者のみで判定を再計算。
* `exclude_unresponsive_reviewers(request_id: Uuid) -> usize`: 応答なし監督者の除外カウントを返却。



#### (2) `ApalisWorkerQueue` (5分遅延 ＆ タイムアウトタスクワーカー)

* **役割**: Redis をバックエンドとするタスクキュー。5分遅延タイマー、30分合議タイムアウト、および判定確定後5分以内の自動データ物理消去（Purge）を非同期実行。
* **主要メソッド**:
* `schedule_cooling_off_job(stack_id: Uuid, delay: Duration)`
* `schedule_timeout_check(request_id: Uuid, timeout: Duration)`
* `schedule_auto_purge_job(request_id: Uuid, delay: Duration)`



#### (3) `PublisherService` (マルチSNS並行パブリッシャー)

* **役割**: 合議可決後の投稿を `SocialPublisher` トレイトを実装した各SNSアダプター（𝕏, Bluesky, Threads）へ並行送信し、プラットフォームごとのエラー・レートリミットを個別にハンドリング。
* **主要メソッド**:
* `publish_parallel(stack: &PublishStack, content: &str) -> Vec<PublishTargetResult>`
* `retry_single_target(stack_id: Uuid, platform: SnsPlatform) -> Result<PublishTargetResult, PublishError>`



---

## 3. 型安全エラーハンドリング ＆ トレイト抽象化仕様 (Rust Implementation Details)

### 3.1 `thiserror` による型安全エラー体系と RFC 7807 マッピング

バックエンドおよびクライアントの各サービスは、`thiserror` を用いて厳格に型定義された Error enum を使用し、APIレイヤーで RFC 7807 (Problem Details) 形式へ変換します。

```rust
use thiserror::Error;
use std::time::Duration;

#[derive(Error, Debug)]
pub enum GuardError {
    #[error("Cooling-off guard active. Remaining time: {0:?}")]
    CoolingOffActive(Duration),

    #[error("Post not found: {0}")]
    PostNotFound(String),

    #[error("Database error: {0}")]
    DatabaseError(#[from] DbError),
}

#[derive(Error, Debug)]
pub enum EngineError {
    #[error("Review request already finalized: {0}")]
    AlreadyFinalized(uuid::Uuid),

    #[error("No active reviewers remaining for request: {0}")]
    ZeroActiveReviewers(uuid::Uuid),

    #[error("Internal store error: {0}")]
    StoreError(String),
}

#[derive(Error, Debug)]
pub enum PublishError {
    #[error("Rate limit reached for {platform}. Retry after: {retry_after:?}")]
    RateLimit {
        platform: String,
        retry_after: Option<Duration>,
    },

    #[error("Authentication failed for {platform}: {reason}")]
    AuthFailed {
        platform: String,
        reason: String,
    },

    #[error("Network failure: {0}")]
    Network(String),
}

```

---

### 3.2 `async_trait` によるマルチSNSアダプター抽象化

`PublisherService` と各プラットフォーム実装の間を `SocialPublisher` トレイトで疎結合化し、単体テスト時のモック注入および新プラットフォームの追加を容易にします。

```rust
use async_trait::async_trait;

#[async_trait]
pub trait SocialPublisher: Send + Sync {
    async fn publish(&self, payload: &PostPayload, token: &AuthToken) -> Result<PublishResult, PublishError>;
    fn validate_limits(&self, content: &str) -> ValidationResult;
    async fn refresh_token(&self, token: &AuthToken) -> Result<AuthToken, PublishError>;
}

// 𝕏 (Twitter) 実装
pub struct XPublisher { /* ... */ }
#[async_trait]
impl SocialPublisher for XPublisher { /* ... */ }

// Bluesky 実装
pub struct BlueskyPublisher { /* ... */ }
#[async_trait]
impl SocialPublisher for BlueskyPublisher { /* ... */ }

// Threads 実装
pub struct ThreadsPublisher { /* ... */ }
#[async_trait]
impl SocialPublisher for ThreadsPublisher { /* ... */ }

```

---

## 4. シーケンス詳細設計 (Sequence Diagrams)

### 4.1 [Sequence 1] ローカル日記保存 ＆ 5分手動共有ガードフロー

```mermaid
sequenceDiagram
    autonumber
    actor User as 👤 ユーザー (React UI)
    participant IPC as 💻 LocalPostController
    participant Guard as 🔒 CoolingOffGuardService
    participant DB as 🗄️ SqliteRepository (SQLCipher)
    actor OS as 📱 OS標準共有シート

    User->>IPC: 1. save_local_post(content, is_sensitive)
    IPC->>Guard: 2. calc_unlock_time(now) [now + 5分]
    Guard-->>IPC: 3. unlocked_at (例: 12:05:00)
    IPC->>DB: 4. INSERT INTO posts (is_manual_shared=0, unlocked_at)
    DB-->>IPC: 5. OK (Post Created)
    IPC-->>User: 6. UI更新 (「⏳ 手動共有ガード中 04:59」非活性表示)

    note over User, OS: ── 5分未満（例: 2分後）に共有ボタンを押下した場合 ──
    User->>IPC: 7. trigger_manual_share(post_id)
    IPC->>Guard: 8. check_manual_share_permission(post, settings)
    Guard-->>IPC: 9. Error: GuardError::CoolingOffActive(残り 02:45)
    IPC-->>User: 10. エラー表示 (トースト: 「手動共有ガード中です」)

    note over User, OS: ── 5分経過後（例: 6分後）に共有ボタンを押下した場合 ──
    User->>IPC: 11. trigger_manual_share(post_id)
    IPC->>Guard: 12. check_manual_share_permission(post, settings)
    Guard-->>IPC: 13. OK (Guard Passed)
    IPC->>OS: 14. 起動: Native Share Sheet
    OS-->>User: 15. 共有先ダイアログ表示
    IPC->>DB: 16. UPDATE posts SET is_manual_shared = 1

```

---

### 4.2 [Sequence 2] 合議審査 ＆ タイムアウト時未対応者除外・動的判定フロー

```mermaid
sequenceDiagram
    autonumber
    actor Talent as 👤 投稿タレント
    participant Axum as ☁️ Axum API Server
    participant Apalis as ⏱️ Apalis Worker Queue
    participant Engine as ⚙️ ConsensusEngine
    actor ReviewerA as 👨‍💼 監督者 A
    actor ReviewerB as 👨‍💼 監督者 B (未応答)
    participant Pub as 🌐 PublisherService

    Talent->>Axum: 1. POST /api/v1/reviews/requests (合議申請)
    Axum->>Apalis: 2. タイマー登録 (30分合議タイムアウト Worker)
    Axum-->>ReviewerA: 3. WSS Push (審査リクエスト通知)
    Axum-->>ReviewerB: 3. WSS Push (審査リクエスト通知)

    ReviewerA->>Axum: 4. POST /requests/:id/decisions (判定: 承認)
    Axum->>Engine: 5. evaluate_vote() [1/2名 承認]
    Engine-->>Axum: 6. Status: pending (合議継続中)

    note over ReviewerB, Apalis: ⏱️ 30分間 監督者B からの応答なし ➔ タイムアウト満了

    Apalis->>Engine: 7. resolve_timeout(request_id)
    rect rgb(30, 41, 59)
        note over Engine: 【未対応者除外 ＆ 動的母数再計算】<br/>・監督者B (未回答) ➔ is_active = FALSE (母数から除外: 2名 ➔ 1名)<br/>・有効回答者(監督者A) 1/1名 全員一致 ➔ 【合議可決 (Approved)】
        Engine->>Engine: 8. exclude_unresponsive_reviewers()
    end
    Engine-->>Axum: 9. ConsensusResult: Approved (Dynamic Resolved)

    Axum->>Pub: 10. publish_parallel() (𝕏 / Bluesky / Threads)
    Pub-->>Axum: 11. 送信完了 (All Success)
    Axum-->>Talent: 12. WSS Push: TIMEOUT_DYNAMIC_RESOLVED (可決送信完了)

    Axum->>Apalis: 13. schedule_auto_purge_job(delay: 5分)
    note over Axum, Apalis: 🔒 5分後にクラウド上の本文データおよびR2一時メディアを完全物理削除 (Purge)

```

---

### 4.3 [Sequence 3] マルチSNS並行パブリッシュ ＆ 単独リトライフロー

```mermaid
sequenceDiagram
    autonumber
    participant Pub as 🌐 PublisherService
    participant Twitter as 𝕏 Adapter (impl SocialPublisher)
    participant Bluesky as Bluesky Adapter (impl SocialPublisher)
    participant Threads as Threads Adapter (impl SocialPublisher)
    actor User as 👤 投稿者 (UI)

    Pub->>Twitter: 1. publish() [Async]
    Pub->>Bluesky: 1. publish() [Async]
    Pub->>Threads: 1. publish() [Async]

    Twitter-->>Pub: 2. Ok(PublishResult { post_id: "tw_123" })
    Bluesky-->>Pub: 2. Ok(PublishResult { uri: "at://..." })
    Threads-->>Pub: 2. Err(PublishError::RateLimit { retry_after: 60s })

    Pub-->>User: 3. WSS Push (𝕏: Success / Bluesky: Success / Threads: 429 Error)
    note over User: UI上で Threads カードに「再試行」ボタン表示

    User->>Pub: 4. POST /stacks/:id/retry (platform: "threads")
    Pub->>Threads: 5. publish() (単独再試行)
    Threads-->>Pub: 6. Ok(PublishResult { post_id: "th_9988" })
    Pub-->>User: 7. WSS Push (Threads: Success / 全SNS完了)

```

---

## 5. トレーサビリティ ＆ クロスリファレンス

本ドキュメントは、上位仕様書と完全に整合するよう設計されています。

| 機能要件ID | 要件名称 | 関連クラス | 関連シーケンス |
| --- | --- | --- | --- |
| **F-001** | 完全ローカル日記保存 | `LocalPostController`, `SqliteRepository` | Sequence 4.1 |
| **F-004** | 手動共有5分ガード制限 | `CoolingOffGuardService`, `GuardError` | Sequence 4.1 |
| **F-006** | 合議タイムアウト動的判定 | `ConsensusEngine`, `ApalisWorkerQueue`, `EngineError` | Sequence 4.2 |
| **F-007** | マルチSNS並行・個別リトライ | `PublisherService`, `SocialPublisher`, `PublishError` | Sequence 4.3 |

---

### 📄 関連ファイル

* [`02_requirements.md`](https://www.google.com/search?q=./02_requirements.md) （要件定義書）
* [`03_architecture.md`](https://www.google.com/search?q=./03_architecture.md) （システムアーキテクチャ設計書）
* [`04_screen_flow.md`](https://www.google.com/search?q=./04_screen_flow.md) （画面遷移図 ＆ UIワイヤーフレーム仕様書）[cite: 1]
* [`05_database_design.md`](https://www.google.com/search?q=./05_database_design.md) （データベース論理設計書）
* [`06_api_specification.md`](https://www.google.com/search?q=./06_api_specification.md) （API仕様書）