# 状態遷移図仕様書：Filteet（フィルティート）

| 項目 | 内容 |
| --- | --- |
| **文書名** | Filteet 状態遷移図 詳細設計仕様書 |
| **作成日** | 2026年8月22日 |
| **対象バージョン** | 2.1.0 (手動共有5分ガード・動的合議タイムアウト・マルチSNSリトライ・Rust型安全実装仕様反映版) |
| **上位ドキュメント** | `02_requirements.md`（要件定義書）, `03_architecture.md`（アーキテクチャ設計書）, `05_database_design.md`（DB論理設計書）, `06_api_specification.md`（API仕様書）, `07_class_sequence_diagram.md`（クラス/シーケンス仕様書） |

---

## 1. 状態遷移体系鳥瞰図 (State Machine Overview)

Filteetにおける主要な状態管理対象は、以下の3つのライフサイクルで構成されます。

1. **`LocalPost` 状態マシン**: 完全ローカル暗号化日記および手動共有の5分クーリングオフガード状態。
2. **`ReviewRequest` 状態マシン**: Pro/Business合議審査、タイムアウト時の未応答者除外・動的判定、および判定確定後の5分自動物理消去（Purge）。
3. **`PublishStack` 状態マシン**: 5分遅延バッファ待機、ユーザーによる手動キャンセル退避、マルチSNS並行送信および単独リトライ管理。

![Filteet 全体状態遷移体系図](./wireframes/state_transition_overview.svg)

---

## 2. ローカル投稿 ＆ 手動共有ガード 状態遷移 (`LocalPost`)

### 2.1 状態定義一覧 (Client-Side Storage)

| 状態名 | 定義・説明 | `is_manual_shared` | 手動共有ボタン挙動 |
| --- | --- | --- | --- |
| **`Draft`** | 本文入力中・未保存状態 | `FALSE` | 非活性（Disabled） |
| **`GuardedLocal`** | ローカルSQLCipher保存完了。**5分クーリングオフガード発動中**（`manual_share_unlocked_at > now()`） | `FALSE` | 非活性・カウントダウン表示 (`⏳ 03:42`) |
| **`UnlockedLocal`** | **保存から5分経過。** 手動共有機能が解錠された状態（`manual_share_unlocked_at <= now()`） | `FALSE` | 活性化 (`🔗 外部へ手動共有`) |
| **`ManualShared`** | ユーザーがOS標準共有シートを通じて外部へ手動共有を実行完了 | `TRUE` | 共有済バッジ表示 |
| **`Deleted`** | ユーザー操作によりローカルDBおよびFTS5インデックスから完全物理削除された状態 | - | - |

---

### 2.2 状態遷移マトリクス ＆ イベント定義

```mermaid
stateDiagram-v2
    [*] --> Draft : アプリ起動 / 投稿入力開始
    Draft --> GuardedLocal : save_local_post() (ローカル保存実行)

    state GuardedLocal {
        [*] --> CountingDown : manual_share_unlocked_at = now() + 5m
        CountingDown --> RejectShareAttempt : 5分未満に共有ボタン押下 (GuardError)
        RejectShareAttempt --> CountingDown : エラー表示 (トースト)
    }

    GuardedLocal --> UnlockedLocal : 5分経過 (Timer Expired / unlocked_at到達)
    UnlockedLocal --> ManualShared : trigger_manual_share() (OS共有シート選択完了)
    UnlockedLocal --> Deleted : delete_local_post() (ローカル削除)
    GuardedLocal --> Deleted : delete_local_post() (ローカル削除)
    ManualShared --> Deleted : delete_local_post() (ローカル削除)
    Deleted --> [*]

```

---

## 3. 合議審査 ＆ 動的判定 状態遷移 (`ReviewRequest`)

### 3.1 状態定義一覧 (Cloud-Side Consensus Engine)

| 状態名 | 定義・説明 | SNS送信動作 | クラウドデータ保持 |
| --- | --- | --- | --- |
| **`PendingReview`** | 審査申請直後。割り当て監督者からの回答待ち | 待機 | 保持 |
| **`ApprovedConsensus`** | 制限時間内に規定合議ルール（全員一致/多数決）を達成し【可決】された状態 | 自動SNS送信へ移行 | 5分後自動消去 |
| **`RejectedConsensus`** | 制限時間内に1名以上の監督者が【非承認】を選択し【却下】された状態 | 送信中止・下書き退避 | 5分後自動消去 |
| **`ExpiredDynamicResolved`** | **制限時間満了。** 未対応監督者を母数から除外し、有効回答者のみで【可決】判定が確定した状態 | 自動SNS送信へ移行 | 5分後自動消去 |
| **`ExpiredRejected`** | **制限時間満了。** 有効回答者ゼロまたは不成立により【否決/下書き退避】された状態 | 送信中止・下書き退避 | 5分後自動消去 |
| **`Purged`** | **判定確定から5分経過。** クラウドDB上の暗号化本文およびR2一時メディアが物理完全消去された状態 | - | **物理消去完了 (Zero-Knowledge)** |

---

### 3.2 状態遷移マトリクス ＆ タイムアウト動的解錠ロジック

```mermaid
stateDiagram-v2
    [*] --> PendingReview : POST /api/v1/reviews/requests (申請投入)

    state PendingReview {
        [*] --> VotingActive : 30分タイマー Worker 稼働
        VotingActive --> EvaluateQuorum : 監督者が承認/非承認を投票
    }

    PendingReview --> ApprovedConsensus : 規定合議ルール達成 (全員一致/多数決 可決)
    PendingReview --> RejectedConsensus : 非承認投票受領 (却下)

    note right of PendingReview
        ⏱️ 制限時間満了時 (Timeout Event):
        未応答の監督者を is_active = FALSE へ変更して母数除外
    end note

    PendingReview --> ExpiredDynamicResolved : 制限時間満了 ＋ 有効回答のみで可決成立
    PendingReview --> ExpiredRejected : 制限時間満了 ＋ 有効回答ゼロまたは不成立

    ApprovedConsensus --> Purged : 判定確定から 5分経過 (Apalis Purge Worker)
    RejectedConsensus --> Purged : 判定確定から 5分経過 (Apalis Purge Worker)
    ExpiredDynamicResolved --> Purged : 判定確定から 5分経過 (Apalis Purge Worker)
    ExpiredRejected --> Purged : 判定確定から 5分経過 (Apalis Purge Worker)

    Purged --> [*]

```

---

## 4. 送信スタック ＆ マルチSNS状態遷移 (`PublishStack` / `PublishTarget`)

### 4.1 状態定義一覧 (Delayed Publishing & SNS Adapters)

| 状態名 | 定義・説明 | ユーザーキャンセル | リトライ可能性 |
| --- | --- | --- | --- |
| **`QueuedDelay`** | 5分遅延バッファタイマー待機中 | **可能 (`POST /stacks/:id/cancel`)** | N/A |
| **`CancelledByUser`** | 5分タイマー満了前にユーザーが手動キャンセルし、ローカル下書きへ退避した状態 | 完了 | N/A |
| **`Publishing`** | 5分タイマー満了または合議可決により、マルチSNS（𝕏 / Bluesky / Threads）へ並行リクエスト実行中 | 不可 | N/A |
| **`CompletedAll`** | 指定されたすべてのSNSプラットフォームへの配信が成功した状態 | 不可 | なし |
| **`PartiallyFailed`** | 一部SNSのみ送信成功し、他のSNSがエラー（例: Threads API 429）で失敗した状態 | 不可 | **単独リトライ可能 (`POST /stacks/:id/retry`)** |
| **`FailedAll`** | 全SNSへの配信が失敗した状態 | 不可 | 全体リトライ可能 |

---

### 4.2 状態遷移マトリクス ＆ SNS個別単独リトライフロー

```mermaid
stateDiagram-v2
    [*] --> QueuedDelay : 送信スタック投入 (5分タイマー開始)
    QueuedDelay --> CancelledByUser : POST /stacks/:id/cancel (手動キャンセル・下書き退避)
    CancelledByUser --> [*]

    QueuedDelay --> Publishing : 5分遅延タイマー満了 / 即時送信フラグ
    ApprovedConsensus --> Publishing : 合議可決通知受領

    state Publishing {
        [*] --> AsyncParallelSend : 𝕏 / Bluesky / Threads 並行送信
    }

    Publishing --> CompletedAll : 全SNS送信成功 (200 OK)
    Publishing --> PartiallyFailed : 一部SNS送信失敗 (例: Threads 429 Rate Limit)
    Publishing --> FailedAll : 全SNS送信失敗

    state PartiallyFailed {
        [*] --> SingleRetryWait : UI上に「Threads再試行」ボタン表示
        SingleRetryWait --> Publishing : POST /stacks/:id/retry (単独再試行)
    }

    CompletedAll --> [*]
    FailedAll --> [*]

```

---

## 5. 実装向け型定義 ＆ ステートマシン設計 (Rust Implementation Specs)

RustバックエンドおよびTauri Coreにおいて、`sqlx`・`serde`・`ts-rs` と連携して型安全なステートマシンを実装するための構造体・enum定義です。

```rust
use serde::{Deserialize, Serialize};

/// クライアント側 ローカル日記状態 (SQLite / SQLCipher)
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum LocalPostStatus {
    Draft,
    GuardedLocal,
    UnlockedLocal,
    ManualShared,
    Deleted,
}

/// クラウド側 合議審査ステータス (PostgreSQL / Axum)
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize, sqlx::Type)]
#[sqlx(type_name = "review_status", rename_all = "snake_case")]
#[serde(rename_all = "snake_case")]
pub enum ReviewStatus {
    PendingReview,
    ApprovedConsensus,
    RejectedConsensus,
    ExpiredDynamicResolved,
    ExpiredRejected,
    Purged,
}

/// 送信スタックステータス (Redis / apalis)
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize, sqlx::Type)]
#[sqlx(type_name = "publish_stack_status", rename_all = "snake_case")]
#[serde(rename_all = "snake_case")]
pub enum PublishStackStatus {
    QueuedDelay,
    CancelledByUser,
    Publishing,
    CompletedAll,
    PartiallyFailed,
    FailedAll,
}

/// マルチSNS個別配信ターゲット状態
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize, sqlx::Type)]
#[sqlx(type_name = "publish_target_status", rename_all = "snake_case")]
#[serde(rename_all = "snake_case")]
pub enum PublishTargetStatus {
    Pending,
    Success,
    RateLimitFailed,
    AuthFailed,
    PermanentFailed,
}

```

---

## 6. トレーサビリティ ＆ クロスリファレンス

本ドキュメントの状態遷移定義は、画面仕様・DB設計・API仕様と1:1で対応しています。

| 状態遷移対象 | 関連画面 (SCR) | 関連DBテーブル | 関連APIエンドポイント |
| --- | --- | --- | --- |
| **`LocalPost` (手動共有5分ガード)** | SCR-001 | `posts` | IPC `save_local_post`, `trigger_manual_share` |
| **`ReviewRequest` (動的タイムアウト)** | SCR-004, SCR-005 | `review_requests`, `reviewers` | REST `POST /reviews/requests/:id/decisions`, WSS `TIMEOUT_DYNAMIC_RESOLVED` |
| **`PublishStack` (送信・単独リトライ)** | SCR-002 | `publish_stacks`, `publish_targets` | REST `POST /stacks/:id/cancel`, `POST /stacks/:id/retry` |

---

### 📄 関連ファイル

* [`02_requirements.md`](https://www.google.com/search?q=./02_requirements.md) （要件定義書）
* [`03_architecture.md`](https://www.google.com/search?q=./03_architecture.md) （システムアーキテクチャ設計書）
* [`04_screen_flow.md`](https://www.google.com/search?q=./04_screen_flow.md) （画面遷移図 ＆ UIワイヤーフレーム仕様書）[cite: 1]
* [`05_database_design.md`](https://www.google.com/search?q=./05_database_design.md) （データベース論理設計書）
* [`06_api_specification.md`](https://www.google.com/search?q=./06_api_specification.md) （API仕様書）
* [`07_class_sequence_diagram.md`](https://www.google.com/search?q=./07_class_sequence_diagram.md) （クラス図・シーケンス図仕様書）