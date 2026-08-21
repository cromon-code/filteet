# データベース論理設計書（ER図 ＆ テーブル定義書）：Filteet（フィルティート）

**〜 感情AIバッファ ＆ 完全ローカル日記・マルチSNSセーフガード〜**

| 項目 | 内容 |
| --- | --- |
| **文書名** | Filteet データベース論理設計書 (ER図 ＆ テーブル定義仕様書) |
| **作成日** | 2026年8月20日 |
| **対象バージョン** | 2.1.0 (OAuth暗号化管理・合議ルール判定・FTS5同期トリガー確定版) |
| **上位ドキュメント** | `requirements.md`（要件定義書 v1.2.0）, `architecture.md`（アーキテクチャ設計書 v2.0.0）

 |

---

## 1. データベースアーキテクチャ概要

Filteetは、ユーザーのプライバシー保護と組織ガバナンスを両立させるため、**「クライアントローカル暗号化DB（SQLite + SQLCipher）」** と **「クラウド審査・配信管理DB（PostgreSQL）」** の二重データベース構成を採用しています。

![Filteet データベースアーキテクチャ概要](./wireframes/db_architecture.svg)

---

## 2. ER図 (Entity Relationship Diagrams)

### 2.1 クライアントローカルDB (SQLite / SQLCipher)

```mermaid
erDiagram
    posts ||--o{ post_media : "参照保持 (1:N)"
    posts ||--o{ post_tags : "タグ付与 (1:N)"
    tags ||--o{ post_tags : "所属タグ (1:N)"
    posts ||--|| fts_posts : "トリガー自動同期 (1:1)"
    user_settings ||--|| posts : "ローカル環境共有"

    posts {
        string id PK "ULID / UUID"
        text content "暗号化投稿本文"
        integer emotion_score "感情スコア (-100 〜 +100)"
        string emotion_label "感情ラベル (joy, anger, etc)"
        integer ai_risk_score "AI危険度スコア (0 〜 100)"
        boolean is_sensitive "センシティブフラグ"
        boolean is_manual_shared "手動共有済フラグ"
        datetime manual_share_unlocked_at "手動共有解錠日時 (5分タイマー)"
        string sync_status "同期状態 (local_only, queued, published)"
        datetime created_at "作成日時"
        datetime updated_at "更新日時"
    }

    post_media {
        string id PK "ULID"
        string post_id FK "投稿ID"
        string file_path "ローカル絶対パス"
        string file_hash "SHA-256ハッシュ"
        string mime_type "画像/動画MIME"
        integer file_size "バイトサイズ"
        datetime created_at "追加日時"
    }

    tags {
        string id PK "ULID"
        string name "タグ名 (ユニーク)"
        datetime created_at "作成日時"
    }

    post_tags {
        string post_id PK,FK "投稿ID"
        string tag_id PK,FK "タグID"
    }

    fts_posts {
        rowid integer PK "SQLite Internal RowID"
        text content "全文検索インデックス本文"
        text tag_names "検索用タグ文字列"
    }

    user_settings {
        integer id PK "単一レコード (id=1)"
        boolean cooling_off_guard_enabled "手動共有5分ガード機能 (初期値:true)"
        boolean biometric_lock_enabled "OS生体認証保護 (初期値:false)"
        integer default_cooling_off_minutes "送信遅延タイマー (初期値:5)"
        datetime updated_at "設定更新日時"
    }

```

---

### 2.2 クラウドサーバーDB (PostgreSQL 16)

```mermaid
erDiagram
    users ||--o{ organization_members : "所属 (1:N)"
    organizations ||--o{ organization_members : "メンバー (1:N)"
    users ||--o{ user_social_accounts : "OAuthトークン管理 (1:N)"
    users ||--o{ review_requests : "申請者 (1:N)"
    organizations ||--o{ review_requests : "管轄組織 (1:N)"
    review_requests ||--o{ reviewers : "割り当て監督者 (1:N)"
    users ||--o{ reviewers : "監督者ユーザー (1:N)"
    review_requests ||--o{ review_decisions : "合議回答 (1:N)"
    reviewers ||--o{ review_decisions : "回答者 (1:N)"
    review_requests ||--|| publish_stacks : "スタック生成 (1:1)"
    publish_stacks ||--o{ publish_targets : "SNS個別配信 (1:N)"
    organizations ||--o{ audit_logs : "組織監査ログ (1:N)"

    users {
        uuid id PK "ユーザーID"
        string email UK "メールアドレス"
        string password_hash "パスワードハッシュ (Argon2id)"
        string plan_tier "プラン (free, pro, business)"
        datetime created_at "登録日時"
    }

    user_social_accounts {
        uuid id PK "アカウント連携ID"
        uuid user_id FK "ユーザーID"
        string platform "SNS種別 (twitter, bluesky, threads)"
        string platform_user_id "外部SNSアカウントID"
        string platform_username "外部ユーザー名 (@xxxx)"
        text access_token_encrypted "AES-256-GCM暗号化アクセストークン"
        text refresh_token_encrypted "AES-256-GCM暗号化リフレッシュトークン"
        datetime token_expires_at "アクセストークン失効日時"
        datetime created_at "連携日時"
        datetime updated_at "更新日時"
    }

    organizations {
        uuid id PK "組織ID"
        string name "組織/MCN名称"
        string default_consensus_rule "デフォルト合議ルール (unanimous, majority)"
        integer default_timeout_minutes "デフォルト合議制限時間 (分)"
        datetime created_at "設立日時"
    }

    organization_members {
        uuid id PK "ID"
        uuid organization_id FK "組織ID"
        uuid user_id FK "ユーザーID"
        string role "権限 (post_author, reviewer, admin)"
        datetime joined_at "参加日時"
    }

    review_requests {
        uuid id PK "リクエストID"
        uuid organization_id FK "組織ID"
        uuid requester_id FK "申請タレントID"
        text post_content_encrypted "一時保管暗号化本文"
        integer ai_risk_score "AIリスクスコア"
        string consensus_rule "合議ルール (unanimous, majority)"
        string status "状態 (pending, approved, rejected, expired_resolved)"
        datetime cooling_off_expires_at "タイマー満了日時"
        datetime created_at "投入日時"
    }

    reviewers {
        uuid id PK "割り当てID"
        uuid review_request_id FK "リクエストID"
        uuid reviewer_user_id FK "監督者ユーザーID"
        boolean is_active "動的母数有効フラグ (未応答タイムアウト時false)"
    }

    review_decisions {
        uuid id PK "回答ID"
        uuid review_request_id FK "リクエストID"
        uuid reviewer_id FK "監督者ID"
        string decision "判定 (approve, reject)"
        text comment "任意コメント"
        datetime responded_at "回答日時"
    }

    publish_stacks {
        uuid id PK "スタックID"
        uuid review_request_id FK "合議リクエストID"
        string status "状態 (queued, publishing, completed, failed)"
        datetime scheduled_at "配信予定日時"
        datetime completed_at "配信完了日時"
    }

    publish_targets {
        uuid id PK "配信ターゲットID"
        uuid publish_stack_id FK "スタックID"
        string platform "SNS種別 (twitter, bluesky, threads)"
        string status "個別状態 (pending, success, failed)"
        string platform_post_id "外部SNS投稿ID"
        integer retry_count "リトライ回数"
        text error_message "最後のエラー理由"
    }

    audit_logs {
        uuid id PK "ログID"
        uuid organization_id FK "組織ID"
        string action "操作種別 (review_approve, review_reject, timeout_auto_publish)"
        uuid operator_user_id "操作者ID"
        jsonb metadata "詳細コンテキスト (IP, UserAgent)"
        datetime created_at "発生日時"
    }

```

---

## 3. テーブル詳細定義書

### 3.1 クライアントローカルDB (SQLite / SQLCipher)

#### (1) `posts` テーブル（ローカル日記 ＆ 投稿ログ）

| カラム名 | 型 | 制約 | 説明 |
| --- | --- | --- | --- |
| `id` | TEXT | PRIMARY KEY | ULID (時系列順ソート可能文字列) |
| `content` | TEXT | NOT NULL | 投稿・日記本文（SQLCipherによりディスク暗号化） |
| `emotion_score` | INTEGER | NOT NULL DEFAULT 0 | 感情極性スコア (-100:極度ネガティブ 〜 +100:極度ポジティブ) |
| `emotion_label` | TEXT | NOT NULL DEFAULT 'neutral' | 感情分類 (`joy`, `sadness`, `anger`, `fear`, `neutral`) |
| `ai_risk_score` | INTEGER | NOT NULL DEFAULT 0 | AI炎上リスクスコア (0:安全 〜 100:極めて危険) |
| `is_sensitive` | BOOLEAN | NOT NULL DEFAULT 0 | センシティブ表示判定フラグ (0:OFF, 1:ON) |
| `is_manual_shared` | BOOLEAN | NOT NULL DEFAULT 0 | 手動共有実行済フラグ (0:未共有, 1:共有済) |
| `manual_share_unlocked_at` | DATETIME | NOT NULL | 手動共有機能が解錠される日時（作成日時 ＋ 5分） |
| `sync_status` | TEXT | NOT NULL DEFAULT 'local_only' | 送信同期状態 (`local_only`, `queued`, `published`, `failed`) |
| `created_at` | DATETIME | NOT NULL DEFAULT CURRENT_TIMESTAMP | 投稿・作成日時 |
| `updated_at` | DATETIME | NOT NULL DEFAULT CURRENT_TIMESTAMP | 最終更新日時 |

#### (2) `post_media` テーブル（添付メディアローカル参照）

| カラム名 | 型 | 制約 | 説明 |
| --- | --- | --- | --- |
| `id` | TEXT | PRIMARY KEY | ULID |
| `post_id` | TEXT | NOT NULL FOREIGN KEY (`posts.id`) | 紐づく投稿ID（`ON DELETE CASCADE`） |
| `file_path` | TEXT | NOT NULL | 端末内メディアファイルのローカル絶対パス |
| `file_hash` | TEXT | NOT NULL | 整合性検証用 SHA-256 ハッシュ値 |
| `mime_type` | TEXT | NOT NULL | MIMEタイプ (`image/png`, `video/mp4` 等) |
| `file_size` | INTEGER | NOT NULL | ファイルサイズ（バイト） |
| `created_at` | DATETIME | NOT NULL DEFAULT CURRENT_TIMESTAMP | 登録日時 |

#### (3) `tags` テーブル（検索・分類用タグ）

| カラム名 | 型 | 制約 | 説明 |
| --- | --- | --- | --- |
| `id` | TEXT | PRIMARY KEY | ULID |
| `name` | TEXT | UNIQUE NOT NULL | タグ名（例: `#仕事`, `#愚痴`） |
| `created_at` | DATETIME | NOT NULL DEFAULT CURRENT_TIMESTAMP | 作成日時 |

#### (4) `user_settings` テーブル（ローカルアプリ設定）

| カラム名 | 型 | 制約 | 説明 |
| --- | --- | --- | --- |
| `id` | INTEGER | PRIMARY KEY CHECK (`id` = 1) | 単一設定レコード保証 |
| `cooling_off_guard_enabled` | BOOLEAN | NOT NULL DEFAULT 1 | 5分手動共有ガード機能のON/OFF |
| `biometric_lock_enabled` | BOOLEAN | NOT NULL DEFAULT 0 | スマホ/タブレット起動時生体認証のON/OFF |
| `default_cooling_off_minutes` | INTEGER | NOT NULL DEFAULT 5 | デフォルトのクーリングオフ遅延時間（分） |
| `updated_at` | DATETIME | NOT NULL DEFAULT CURRENT_TIMESTAMP | 設定最終更新日時 |

---

### 3.2 クラウドサーバーDB (PostgreSQL 16)

#### (1) `user_social_accounts` テーブル（OAuth暗号化トークン管理）

| カラム名 | 型 | 制約 | 説明 |
| --- | --- | --- | --- |
| `id` | UUID | PRIMARY KEY DEFAULT gen_random_uuid() | レコード一意ID |
| `user_id` | UUID | NOT NULL REFERENCES `users(id)` ON DELETE CASCADE | 連携ユーザーID |
| `platform` | VARCHAR(32) | NOT NULL | 対象SNS (`twitter`, `bluesky`, `threads`) |
| `platform_user_id` | VARCHAR(255) | NOT NULL | プラットフォーム側のユニークユーザー識別子 |
| `platform_username` | VARCHAR(255) | NOT NULL | 外部表示用ユーザー名（`@handle` 等） |
| `access_token_encrypted` | TEXT | NOT NULL | AES-256-GCM暗号化アクセストークン |
| `refresh_token_encrypted` | TEXT | NULL | AES-256-GCM暗号化リフレッシュトークン |
| `token_expires_at` | TIMESTAMPTZ | NULL | アクセストークンの有効期限 |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT CURRENT_TIMESTAMP | 連携登録日時 |
| `updated_at` | TIMESTAMPTZ | NOT NULL DEFAULT CURRENT_TIMESTAMP | トークン更新日時 |

*制約: `UNIQUE(user_id, platform, platform_user_id)*`

#### (2) `organizations` テーブル（組織・MCN基本設定）

| カラム名 | 型 | 制約 | 説明 |
| --- | --- | --- | --- |
| `id` | UUID | PRIMARY KEY DEFAULT gen_random_uuid() | 組織一意ID |
| `name` | VARCHAR(255) | NOT NULL | 組織名・プロダクション名 |
| `default_consensus_rule` | VARCHAR(16) | NOT NULL DEFAULT 'unanimous' | 組織規定合議ルール (`unanimous`: 全員一致, `majority`: 多数決) |
| `default_timeout_minutes` | INTEGER | NOT NULL DEFAULT 30 | デフォルト合議制限時間（分） |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT CURRENT_TIMESTAMP | 登録日時 |

#### (3) `review_requests` テーブル（合議・審査キュー）

| カラム名 | 型 | 制約 | 説明 |
| --- | --- | --- | --- |
| `id` | UUID | PRIMARY KEY DEFAULT gen_random_uuid() | リクエスト一意ID |
| `organization_id` | UUID | NOT NULL REFERENCES `organizations(id)` | 管轄組織ID |
| `requester_id` | UUID | NOT NULL REFERENCES `users(id)` | 申請タレント/社員のユーザーID |
| `post_content_encrypted` | TEXT | NOT NULL | 一時保管用暗号化本文 (R2一時メディア参照含む) |
| `ai_risk_score` | INTEGER | NOT NULL DEFAULT 0 | クラウドAIリスクスコア |
| `consensus_rule` | VARCHAR(16) | NOT NULL DEFAULT 'unanimous' | 個別投稿の合議ルール (`unanimous`, `majority`) |
| `status` | VARCHAR(32) | NOT NULL DEFAULT 'pending' | 状態 (`pending`, `approved`, `rejected`, `expired_resolved`) |
| `cooling_off_expires_at` | TIMESTAMPTZ | NOT NULL | 5分/30分タイマー満了予定日時 |
| `created_at` | TIMESTAMPTZ | NOT NULL DEFAULT CURRENT_TIMESTAMP | リクエスト投入日時 |

#### (4) `reviewers` テーブル（割り当て監督者 ＆ 動的母数管理）

| カラム名 | 型 | 制約 | 説明 |
| --- | --- | --- | --- |
| `id` | UUID | PRIMARY KEY DEFAULT gen_random_uuid() | 割り当てレコードID |
| `review_request_id` | UUID | NOT NULL REFERENCES `review_requests(id)` ON DELETE CASCADE | 合議リクエストID |
| `reviewer_user_id` | UUID | NOT NULL REFERENCES `users(id)` | 監督者のユーザーID |
| `is_active` | BOOLEAN | NOT NULL DEFAULT TRUE | **動的母数フラグ**（タイムアウト未回答時に`FALSE`へ変更され母数から除外） |

#### (5) `review_decisions` テーブル（監督者個別回答）

| カラム名 | 型 | 制約 | 説明 |
| --- | --- | --- | --- |
| `id` | UUID | PRIMARY KEY DEFAULT gen_random_uuid() | 回答ID |
| `review_request_id` | UUID | NOT NULL REFERENCES `review_requests(id)` ON DELETE CASCADE | 合議リクエストID |
| `reviewer_id` | UUID | NOT NULL REFERENCES `reviewers(id)` | 監督者割り当てID |
| `decision` | VARCHAR(16) | NOT NULL | 判定 (`approve`: 承認, `reject`: 非承認) |
| `comment` | TEXT | NULL | 任意審査コメント |
| `responded_at` | TIMESTAMPTZ | NOT NULL DEFAULT CURRENT_TIMESTAMP | 回答日時 |

#### (6) `publish_targets` テーブル（マルチSNS個別パブリッシュ状態）

| カラム名 | 型 | 制約 | 説明 |
| --- | --- | --- | --- |
| `id` | UUID | PRIMARY KEY DEFAULT gen_random_uuid() | ターゲットID |
| `publish_stack_id` | UUID | NOT NULL REFERENCES `publish_stacks(id)` ON DELETE CASCADE | 送信スタックID |
| `platform` | VARCHAR(32) | NOT NULL | 対象SNS (`twitter`, `bluesky`, `threads`) |
| `status` | VARCHAR(32) | NOT NULL DEFAULT 'pending' | 個別状態 (`pending`, `success`, `failed`) |
| `platform_post_id` | VARCHAR(255) | NULL | SNS側から返却された投稿ID/URI |
| `retry_count` | INTEGER | NOT NULL DEFAULT 0 | 送信リトライ回数 |
| `error_message` | TEXT | NULL | エラー詳細（APIレートリミット等） |

---

## 4. インデックス ＆ クライアントFTS5同期SQL仕様

### 4.1 FTS5 トリグラム仮想テーブル ＆ 自動同期トリガー定義 (Client DB)

クライアント側のSQLiteでは、投稿の追加・変更・削除時にFTS5検索インデックスがリアルタイムに同期されるよう、以下のトリガーDDLをマイグレーション時に適用します。

```sql
-- 1. FTS5 仮想テーブル作成（日本語対応 trigram トークナイザー）
CREATE VIRTUAL TABLE IF NOT EXISTS fts_posts USING fts5(
    content,
    tag_names,
    content='posts',
    content_rowid='rowid',
    tokenize='trigram'
);

-- 2. INSERT 同期トリガー
CREATE TRIGGER IF NOT EXISTS trg_posts_fts_insert AFTER INSERT ON posts
BEGIN
    INSERT INTO fts_posts(rowid, content, tag_names)
    VALUES (
        new.rowid,
        new.content,
        (SELECT COALESCE(GROUP_CONCAT(t.name, ' '), '') 
         FROM post_tags pt 
         JOIN tags t ON pt.tag_id = t.id 
         WHERE pt.post_id = new.id)
    );
END;

-- 3. UPDATE 同期トリガー
CREATE TRIGGER IF NOT EXISTS trg_posts_fts_update AFTER UPDATE ON posts
BEGIN
    INSERT INTO fts_posts(fts_posts, rowid, content, tag_names) VALUES('delete', old.rowid, old.content, '');
    INSERT INTO fts_posts(rowid, content, tag_names)
    VALUES (
        new.rowid,
        new.content,
        (SELECT COALESCE(GROUP_CONCAT(t.name, ' '), '') 
         FROM post_tags pt 
         JOIN tags t ON pt.tag_id = t.id 
         WHERE pt.post_id = new.id)
    );
END;

-- 4. DELETE 同期トリガー
CREATE TRIGGER IF NOT EXISTS trg_posts_fts_delete AFTER DELETE ON posts
BEGIN
    INSERT INTO fts_posts(fts_posts, rowid, content, tag_names) VALUES('delete', old.rowid, old.content, '');
END;

```

---

## 5. データのTTL ＆ 完全削除ポリシー (Privacy Policy)

1. **クラウド一時メディア (Cloudflare R2)**:
* レビュー中の添付画像/動画は `TTL = 24時間` のバケットポリシーで自動完全消去。


2. **送信完了スタックのローカル退避とDB消去**:
* SNSへの配信が完了（または却下）した `review_requests` および `publish_stacks` は、**判定確定後 5分以内**にクラウドDBから物理削除（`DELETE`）され、サーバー上にログ本文を残さないゼロ知識ガバナンスを徹底。


3. **監査ログ (`audit_logs`) の非個人情報化**:
* `audit_logs` には「誰が・いつ・どの結果を出答したか（承認/非承認）」のハッシュ化メタデータのみを保持し、**投稿の本文テキストや画像コンテンツは一切残さない**。



---

### 📄 関連ファイル

* [`docs/requirements.md`](https://www.google.com/search?q=./requirements.md) （要件定義書）
* [`docs/architecture.md`](https://www.google.com/search?q=./architecture.md) （システムアーキテクチャ設計書）
* [`docs/screen_flow.md`](https://www.google.com/search?q=./screen_flow.md) （画面遷移図 ＆ UIワイヤーフレーム仕様書）