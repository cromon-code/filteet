# API仕様書：Filteet（フィルティート）

**〜 感情AIバッファ ＆ 完全ローカル日記・マルチSNSセーフガード〜**

| 項目 | 内容 |
| --- | --- |
| **文書名** | Filteet API ＆ 通信インターフェース仕様書 |
| **作成日** | 2026年8月20日 |
| **対象バージョン** | 2.1.0 (Pre-signed URL・監督者一覧取得・設定IPCコマンド反映版) |
| **上位ドキュメント** | `requirements.md`（要件定義書 v1.2.0）, `architecture.md`（アーキテクチャ設計書 v2.0.0）, `database_design.md`（データベース論理設計書 v2.1.0） |

---

## 1. 通信アーキテクチャ概要

Filteetは、以下の2つの通信インターフェースで構成されます。

1. **クライアント内 IPC プロトコル (Tauri 2.0 Rust Commands)**:
* React UI と Tauri Core (Rust) 間の超高速ローカルプロセス間通信。
* SQLCipher 暗号化DBアクセス、FTS5 トリグラム検索、手動共有5分ガードタイマー制御、アプリ保護設定の読み書きを実行。


2. **クラウド RESTful API ＆ WebSocket プロトコル (Axum Rust Server)**:
* Pro / Business プランにおける AIリスク診断、合議承認審査キュー、5分遅延パブリッシュスタック、マルチSNS（𝕏 / Bluesky / Threads）並行パブリッシュ、一時メディアPre-signed URL発行を実行。

![Filteet API ＆ 通信アーキテクチャ体系図](./wireframes/api_architecture.svg)

---

## 2. 共通仕様 ＆ セキュリティポリシー

### 2.1 クラウドREST API 共通仕様

* **ベースURL**: `[https://api.filteet.com/api/v1](https://api.filteet.com/api/v1)`
* **通信プロトコル**: HTTPS (TLS 1.3) / WebSocket (WSS)
* **データフォーマット**: JSON (`Content-Type: application/json; charset=utf-8`)
* **認証方式**: Bearer Token (JWT `Authorization: Bearer <access_token>`)

### 2.2 エラーレスポンスフォーマット (RFC 7807 Problem Details)

エラー発生時は以下の標準JSON構造を返却します。

```json
{
  "type": "https://filteet.com/errors/cooling-off-active",
  "title": "Cooling-off Period Active",
  "status": 409,
  "detail": "Cannot perform action while 5-minute cooling-off guard timer is active. 142 seconds remaining.",
  "instance": "/api/v1/stacks/stk_01HGBX/cancel",
  "invalid_params": []
}

```

---

## 3. クライアント IPC コマンド仕様 (Tauri 2.0 Rust Core)

React UI から `import { invoke } from '@tauri-apps/api/core';` を通じて呼び出すローカルコマンド仕様です。

### 3.1 `get_timeline_posts` (タイムライン・FTS5検索)

ローカルSQLCipherから投稿ログを取得します。FTS5トリグラムインクリメンタル検索に対応。

* **Command Name**: `get_timeline_posts`
* **Request Parameters**:

```typescript
interface GetTimelinePostsParams {
  query?: string;         // FTS5検索クエリ (例: "tag:仕事 is:sensitive")
  filter?: 'all' | 'local_only' | 'published' | 'sensitive';
  limit?: number;         // デフォルト: 50
  offset?: number;        // デフォルト: 0
}

```

* **Response Body**:

```typescript
interface PostItem {
  id: string;
  content: string;
  emotion_score: number;
  emotion_label: string;
  ai_risk_score: number;
  is_sensitive: boolean;
  is_manual_shared: boolean;
  manual_share_unlocked_at: string; // ISO 8601
  manual_share_guarded: boolean;     // 5分未満の場合 true
  created_at: string;
  media: Array<{ id: string; file_path: string; mime_type: string }>;
}

```

---

### 3.2 `save_local_post` (完全ローカル日記保存)

外部通信を一切行わず、SQLCipherローカルDBへ即時暗号化保存します。**5分手動共有ガードタイマー（`manual_share_unlocked_at = now() + 5m`）を自動設定。**

* **Command Name**: `save_local_post`
* **Request Parameters**:

```typescript
interface SaveLocalPostParams {
  content: string;
  is_sensitive?: boolean;
  media_paths?: string[]; // ローカル絶対パス
}

```

* **Response Body**: `PostItem` オブジェクトを返却。

---

### 3.3 `trigger_manual_share` (OS標準手動共有シート呼び出し)

ローカル投稿をOS標準の共有ダイアログで共有します。**保存から5分未満かつガードONの場合はエラー（5分ガード拒否）が発生します。**

* **Command Name**: `trigger_manual_share`
* **Request Parameters**: `{ post_id: string }`
* **Response Body**:

```typescript
interface ManualShareResult {
  success: boolean;
  is_manual_shared: boolean;
  unlocked_at: string;
}

```

---

### 3.4 `get_user_settings` (ローカル設定取得)

ローカルDB（`user_settings` テーブル）からアプリ保護およびタイマー設定を取得します。

* **Command Name**: `get_user_settings`
* **Request Parameters**: なし
* **Response Body**:

```typescript
interface UserSettings {
  cooling_off_guard_enabled: boolean;  // 5分手動共有ガード (初期値: true)
  biometric_lock_enabled: boolean;     // OS生体認証保護 (初期値: false)
  default_cooling_off_minutes: number; // 送信遅延タイマー (初期値: 5)
  updated_at: string;
}

```

---

### 3.5 `update_user_settings` (ローカル設定更新)

ローカルDBの設定値を更新します。

* **Command Name**: `update_user_settings`
* **Request Parameters**:

```typescript
interface UpdateUserSettingsParams {
  cooling_off_guard_enabled?: boolean;
  biometric_lock_enabled?: boolean;
  default_cooling_off_minutes?: number;
}

```

* **Response Body**: `UserSettings` オブジェクトを返却。

---

## 4. クラウド RESTful API 仕様 (Axum Server)

### 4.1 メディアアップロード API

#### `POST /api/v1/uploads/presigned-url` (R2一時アップロードURL発行)

合議審査時に添付する画像・動画を Cloudflare R2 へ一時アップロードするための署名付きURLを発行します（24時間自滅TTL適用バケット）。

* **Headers**: `Authorization: Bearer <token>`
* **Request Body**:

```json
{
  "file_name": "preview_01.png",
  "mime_type": "image/png",
  "file_size": 2048576
}

```

* **Response Body (200 OK)**:

```json
{
  "upload_url": "https://r2.filteet.com/temp-review-media/uuid-key.png?X-Amz-Signature=...",
  "public_url": "https://media.filteet.com/temp-review-media/uuid-key.png",
  "expires_at": "2026-08-20T08:15:00Z"
}

```

---

### 4.2 承認 ＆ 合議キュー API

#### (1) `GET /api/v1/reviews/requests` (監督者ダッシュボード一覧取得)

監督者が自身に割り当てられている進行中の審査キュー一覧（SCR-005向け）を取得します。

* **Headers**: `Authorization: Bearer <token>`
* **Query Parameters**:
* `status`: `pending` | `all`（デフォルト: `pending`）
* `limit`: 数値（デフォルト: 20）
* `offset`: 数値（デフォルト: 0）


* **Response Body (200 OK)**:

```json
{
  "items": [
    {
      "request_id": "rev_01HJ8Z9A2B",
      "organization_id": "org_9918",
      "requester_id": "usr_7721",
      "requester_name": "@talent_A",
      "post_content_encrypted": "今日のコラボ配信、急遽中止になりました...",
      "ai_risk_score": 85,
      "consensus_rule": "unanimous",
      "status": "pending",
      "cooling_off_expires_at": "2026-08-20T08:45:00Z",
      "remaining_seconds": 740,
      "assigned_reviewers": [
        { "reviewer_id": "usr_mgr01", "decision": "approve" },
        { "reviewer_id": "usr_pr02", "decision": "pending" }
      ],
      "created_at": "2026-08-20T08:15:00Z"
    }
  ],
  "total_count": 1
}

```

---

#### (2) `POST /api/v1/reviews/requests` (合議リクエスト投入)

SNSパブリッシュ用の投稿を審査キュー ＆ 5分遅延スタックへ投入します。

* **Headers**: `Authorization: Bearer <token>`
* **Request Body**:

```json
{
  "post_content": "新プロジェクトの発表準備完了！関係者の皆様ありがとうございます",
  "target_platforms": ["twitter", "bluesky"],
  "media_r2_urls": ["https://media.filteet.com/temp-review-media/uuid-key.png"],
  "consensus_rule": "unanimous"
}

```

* **Response Body (201 Created)**:

```json
{
  "request_id": "rev_01HJ8Z9A2B",
  "stack_id": "stk_8921",
  "status": "pending",
  "ai_risk_score": 12,
  "cooling_off_expires_at": "2026-08-20T08:45:00Z",
  "assigned_reviewers_count": 2
}

```

---

#### (3) `POST /api/v1/reviews/requests/:id/decisions` (監督者ワンタップ判定)

監督者が特定のリクエストに対し【承認】または【非承認】を投票します。

* **Path Parameter**: `id` (合議リクエストID)
* **Request Body**:

```json
{
  "decision": "approve",
  "comment": "内容・画像ともに問題ありません。"
}

```

* **Response Body (200 OK)**:

```json
{
  "decision_id": "dec_991823",
  "request_id": "rev_01HJ8Z9A2B",
  "consensus_reached": true,
  "current_status": "approved",
  "votes_summary": {
    "approve": 2,
    "reject": 0,
    "total_active_reviewers": 2
  }
}

```

---

#### (4) `POST /api/v1/reviews/requests/bulk-decisions` (ダッシュボード一括判定)

監督者ダッシュボード（SCR-005）から複数リクエストを一括承認/一括非承認します。

* **Request Body**:

```json
{
  "request_ids": ["rev_01HJ8Z9A2B", "rev_01HJ8Z9A2C"],
  "decision": "approve",
  "comment": "一括確認完了"
}

```

* **Response Body (200 OK)**:

```json
{
  "processed_count": 2,
  "failed_count": 0,
  "results": [
    { "request_id": "rev_01HJ8Z9A2B", "status": "approved" },
    { "request_id": "rev_01HJ8Z9A2C", "status": "approved" }
  ]
}

```

---

### 4.3 遅延送信スタック API

#### (1) `POST /api/v1/stacks/:id/cancel` (手動キャンセル・下書き退避)

5分遅延タイマー満了前に、送信スタックを取り消してローカル下書きへ退避させます。

* **Path Parameter**: `id` (スタックID)
* **Response Body (200 OK)**:

```json
{
  "stack_id": "stk_8921",
  "status": "cancelled",
  "message": "Stack cancelled successfully. Returned to local draft."
}

```

---

#### (2) `POST /api/v1/stacks/:id/retry` (SNS単独個別リトライ)

マルチSNS配信中、特定プラットフォームのみ送信失敗（例: Threadsが429 Rate Limit）した場合に、単独で再送信を実行します。

* **Path Parameter**: `id` (スタックID)
* **Request Body**:

```json
{
  "platform": "threads"
}

```

* **Response Body (200 OK)**:

```json
{
  "stack_id": "stk_8919",
  "platform": "threads",
  "status": "success",
  "platform_post_id": "th_98129381923"
}

```

---

## 5. WebSocket リアルタイム通信仕様

### 5.1 エンドポイント ＆ 接続プロトコル

* **URL**: `wss://[api.filteet.com/ws/v1/notifications](https://api.filteet.com/ws/v1/notifications)`
* **接続時認証**: `Sec-WebSocket-Protocol` ヘッダーまたは接続クエリパラメータ (`?token=<JWT>`)

### 5.2 サーバー送信イベントフレーム (Server -> Client)

#### (1) `TIMEOUT_DYNAMIC_RESOLVED` (タイムアウト未回答除外・動的判定通知)

合議制限時間が到達した際、未回答者を除外した動的判定結果をクライアントへ通知します。

```json
{
  "event": "TIMEOUT_DYNAMIC_RESOLVED",
  "timestamp": "2026-08-20T08:50:00Z",
  "payload": {
    "request_id": "rev_01HJ8Z9A2B",
    "stack_id": "stk_8925",
    "original_reviewers_count": 2,
    "excluded_unresponsive_count": 1,
    "active_reviewers_count": 1,
    "resolution": "approved",
    "message": "未対応の監督者1名を除外して合議可決されました。"
  }
}

```

#### (2) `PUBLISH_STATUS_CHANGED` (SNSパブリッシュ状態更新)

マルチSNS個別配信のステータス変化を即時プッシュ通知します。

```json
{
  "event": "PUBLISH_STATUS_CHANGED",
  "timestamp": "2026-08-20T08:50:02Z",
  "payload": {
    "stack_id": "stk_8925",
    "platform": "twitter",
    "status": "success",
    "platform_post_id": "182390888"
  }
}

```

---

### 📄 関連ファイル

* [`docs/requirements.md`](https://www.google.com/search?q=./requirements.md) （要件定義書）
* [`docs/architecture.md`](https://www.google.com/search?q=./architecture.md) （システムアーキテクチャ設計書）
* [`docs/screen_flow.md`](https://www.google.com/search?q=./screen_flow.md) （画面遷移図 ＆ UIワイヤーフレーム仕様書）[cite: 1]
* [`docs/database_design.md`](https://www.google.com/search?q=./database_design.md) （データベース論理設計書）