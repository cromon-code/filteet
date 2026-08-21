# システムアーキテクチャ設計書：Filteet（フィルティート）

**〜 感情AIバッファ ＆ 完全ローカル日記・マルチSNSセーフガード〜**

| 項目 | 内容 |
| --- | --- |
| **文書名** | Filteet 基本設計・システムアーキテクチャ設計書 |
| **作成日** | 2026年8月20日 |
| **対象バージョン** | 2.0.0 (完全版：apalis / R2-TTL / モバイル生体認証・PIN / マルチSNS抽象化対応) |
| **上位ドキュメント** | `proposal.md`（企画書 v2.0）, `requirements.md`（要件定義書 v1.1.0） |

---

## 1. 全体システムアーキテクチャ概要

Filteetは、「完全ローカル・ゼロ知識保護領域（Client-Side）」**と、**「SNS送信・合議・AI診断領域（Cloud-Side）」の2つの独立したセキュリティ境界によって構成されています。

Free機能（日記保存・FTS5インクリメンタル検索・ローカル簡易感情解析）は端末内のローカル環境のみで完結し、Pro/Business機能（AIリスク診断・5分遅延キュー・監督者合議・マルチSNS自動送信）を実行する際のみ、型安全かつ超軽量なRust（Axum）バックエンドサーバーとTLS 1.3/WSS経由で通信します。

```mermaid
graph TB
    subgraph ClientDevice["クライアント環境 (Desktop / Mobile)"]
        direction TB
        UI["React 18 + TS UI<br>(shadcn/ui / Tailwind)"]
        Lock["モバイル/タブレット生体認証<br>(OS標準 Face ID / Touch ID)"]
        Core["Tauri 2.0 Core (Rust)"]
        LocalDB[("SQLCipher DB<br>(SQLite AES-256)")]
        FTS["FTS5 全文検索エンジン"]
        Keyring["OS セキュア領域<br>(Keychain / Keystore / DPAPI)"]
        
        UI <--> Core
        UI -.->|Mobile/Tablet時のみ| Lock
        Core <-->|rusqlite| LocalDB
        LocalDB --- FTS
        Core <-->|keyring-rs| Keyring
    end

    subgraph CloudBackend["Cloud Backend Services (Axum / Rust)"]
        direction TB
        Gateway["Axum API Gateway<br>(REST / WebSocket)"]
        AuthModule["認証・認可・ペアリング管理"]
        QueueEngine["apalis Task Engine<br>(Redis / Delayed Jobs)"]
        PubStrategy["Publisher Strategy Layer"]
        MainDB[("PostgreSQL<br>(OAuthトークン / 組織情報 / 監査ログ)")]

        Gateway <--> AuthModule
        Gateway <--> QueueEngine
        QueueEngine <--> PubStrategy
        AuthModule <--> MainDB
    end

    subgraph ExternalServices["外部サービス連携"]
        direction TB
        LLM["AI診断エンジン<br>(Gemini 1.5 Flash / GPT-4o-mini)"]
        R2["一時メディアストレージ<br>(Cloudflare R2 / 24h自動消去TTL)"]
        X_API["X (Twitter) API v2"]
        BSKY_API["Bluesky (AT Protocol)"]
        THREADS_API["Threads Graph API"]
    end

    ClientDevice == "Pro/Business 通信 (TLS 1.3 / WSS)" ==> CloudBackend
    CloudBackend <-->|Structured Outputs| LLM
    CloudBackend <-->|審査時一次保存 (完了時即時物理削除)| R2
    PubStrategy -->|OAuth 2.0 PKCE| X_API
    PubStrategy -->|XRPC| BSKY_API
    PubStrategy -->|Graph API| THREADS_API

    style ClientDevice fill:#f0f5ff,stroke:#2f54eb,stroke-width:2px
    style CloudBackend fill:#f6ffed,stroke:#52c41a,stroke-width:2px
    style ExternalServices fill:#fff7e6,stroke:#fa8c16,stroke-width:2px

```

---

## 2. クライアント内部アーキテクチャ (Tauri 2.0 + React 18)

クライアントは、単一コードベースでデスクトップ（Windows, macOS, Linux）およびモバイル（iOS, Android）に対応する **Tauri 2.0** を採用しています。

### 2.1 レイヤー構造とデータフロー

```mermaid
graph TD
    subgraph Frontend["フロントエンド層 (WebView / React 18)"]
        Components["UIコンポーネント<br>(PostInputCard, Timeline, StackViewer, LockScreen)"]
        State["状態管理<br>(Zustand / TanStack Query)"]
        Hooks["Custom Hooks<br>(useFtsSearch, useStackTimer, useBiometrics)"]
    end

    subgraph TauriBridge["Tauri IPC Bridge"]
        Invoke["tauri::invoke (Command Handler)"]
        Events["tauri::emit (Event Stream)"]
    end

    subgraph RustCore["バックエンドコア層 (Rust)"]
        CmdHandlers["Commands (save_post, search_fts, toggle_sensitive, unlock_db)"]
        AuthLock["Lock Controller (tauri-plugin-biometric / Argon2id)"]
        CryptoService["Crypto Service (SQLCipher Key Gen / keyring-rs)"]
        LocalNLP["ローカル極性辞書アナライザー (Free版 形態素解析)"]
        StorageEngine["Storage Engine (rusqlite / FTS5)"]
    end

    Components --> State
    State --> Hooks
    Hooks --> Invoke
    Invoke --> CmdHandlers
    CmdHandlers --> AuthLock
    AuthLock --> CryptoService
    CryptoService --> StorageEngine
    CmdHandlers --> StorageEngine
    CmdHandlers --> LocalNLP
    Events <.. CmdHandlers

```

### 2.2 セキュリティ・認証およびデータアクセステクノロジー

* **モバイル覗き見防止（生体認証 ＋ 4〜6桁PIN）**:
* アプリ起動およびバックグラウンドからの復帰時、`tauri-plugin-biometric` を用いて生体認証（Face ID / Touch ID / 指紋認証）を要求。
* 生体認証失敗時または非対応端末では、PINコード入力画面を表示。入力値から `Argon2id` によりストレッチングを行い、DB復号鍵を解放。
* 未認証状態ではUIおよびローカルDBへのアクセスを完全に遮断。設定により「即時 / 1分 / 5分」の自動ロック猶予タイマーを提供。


* **暗号化ストレージ**:
* SQLite に `SQLCipher` モジュールを統合し、全テーブルを AES-256-CBC で暗号化保管。


* **暗号鍵の保護**:
* 暗号鍵はOS標準セキュリティ（Keychain, DPAPI, Keystore）または `tauri-plugin-stronghold` のセキュア領域に格納し、メモリ上以外に平文で露出させない。


* **FTS5インクリメンタル検索**:
* `trigram` トークナイザーを使用した SQLite FTS5 仮想テーブルを構築。フロントエンドのキー入力から **150msデバウンス ＋ 30ms以内** に検索結果を返却。



---

## 3. クラウドサーバーアーキテクチャ (Axum + apalis + Redis + PostgreSQL)

ProおよびBusiness機能を提供するバックエンドは、高並列・超軽量な **Rust (Axum)** で構築されています。

### 3.1 コンポーネント構成図

```mermaid
graph LR
    subgraph WebSockets["リアルタイム通信層"]
        WS_Manager["Axum WebSocket Manager"]
        Notifier["合議・スタック状態プッシュ通知"]
    end

    subgraph API_Services["コアサービス層"]
        StackService["Stack Queue Manager"]
        ConsensusEngine["合議判定エンジン (全員一致/多数決/タイムアウト)"]
        AIService["AI Risk Assessment Service"]
    end

    subgraph Apalis_Workers["apalis 非同期タスクキュー (Redis)"]
        TimerWorker["5分遅延クーリングオフ Worker<br>(Delayed Job)"]
        TimeoutWorker["合議制限時間監視 Worker"]
        RetryWorker["マルチSNS個別リトライ Worker<br>(指数バックオフ)"]
    end

    WS_Manager <--> StackService
    StackService --> AIService
    StackService --> ConsensusEngine
    StackService --> Apalis_Workers
    Apalis_Workers --> TimerWorker
    Apalis_Workers --> TimeoutWorker
    Apalis_Workers --> RetryWorker

```

### 3.2 キュー・タイムアウトおよびストレージ自滅仕様

1. **5分遅延クーリングオフ (`TimerWorker`)**:
* `StackService` に投稿が投入された瞬間、`apalis` を介して Redis 上に 5分間の遅延ジョブを発行。
* 満了前にユーザーからキャンセル要求を受信した場合、ジョブを破棄しローカルへ退避。


2. **合議タイマー ＆ フェイルセーフ (`TimeoutWorker`)**:
* 合議制限時間（15分〜24時間）経過時に `TimeoutWorker` が作動。
* 規定の承認数に達していない場合、自動的に `Status: TimedOut`（非承認扱い）へ遷移させ、送信を安全に中断。


3. **一時メディアの自滅・二重保護（Cloudflare R2）**:
* **即時物理削除**: 合議完了（送信完了・却下・キャンセル・タイムアウト）の瞬間に、Axumサーバーから R2 API 経由で対象メディアを即時物理削除。
* **24時間TTLライフサイクル**: サーバー障害による削除漏れを防ぐため、**Cloudflare R2 バケット側に「作成後24時間で自動完全削除」のライフサイクルルールを設定**。



---

## 4. マルチSNS抽象化アーキテクチャ (Publisher Strategy Pattern)

特定SNSの仕様変更や新規プラットフォーム追加（Bluesky, Threads等）に耐性を保つため、Rustの `async_trait` を用いた **Publisher Strategy Pattern** を採用しています。

```mermaid
classDiagram
    class SocialPublisher {
        <<interface>>
        +publish(payload: PostPayload, token: &AuthToken) async Result~PublishResult, SocialError~
        +validate_limits(content: &PostContent) ValidationResult
        +refresh_token(token: &AuthToken) async Result~AuthToken, SocialError~
    }

    class XPublisher {
        -client: ReqwestClient
        +publish(payload, token)
        +upload_media(media, token)
    }

    class BlueskyPublisher {
        -atp_client: AtpAgent
        +publish(payload, token)
        +upload_blob(bytes, token)
    }

    class ThreadsPublisher {
        -graph_client: GraphApiClient
        +publish(payload, token)
        +create_container(media, token)
    }

    SocialPublisher <|.. XPublisher
    SocialPublisher <|.. BlueskyPublisher
    SocialPublisher <|.. ThreadsPublisher

    class PublisherFactory {
        +get_publisher(platform: PlatformType) Box~dyn SocialPublisher~
    }

    PublisherFactory ..> SocialPublisher : Creates

```

### 4.1 部分障害ハンドリングと個別リトライ

* プラットフォームごとに独立したジョブとして実行。
* 例：Xへの投稿が成功し、Blueskyが Rate Limit (429) で失敗した場合、**Blueskyのみをリトライ対象として `apalis` のリトライワーカーへ再投入**（Xへの二重投稿を原理的に防止）。

---

## 5. データフロー ＆ セキュリティ境界シーケンス図

```mermaid
sequenceDiagram
    autonumber
    actor User as 投稿者 (Tauri Client)
    participant Core as Client Core (Rust)
    participant LocalDB as Local SQLCipher
    participant Server as Axum Server
    participant Apalis as apalis / Redis
    participant Reviewer as 監督者 (Dashboard)
    participant AI as Gemini / GPT-4o
    participant SNS as Multi-SNS (X/Bluesky/Threads)

    User->>Core: 日記投稿 & SNS送信ON (合議ON)
    Core->>LocalDB: INSERT (Status: 'pending', Local Encrypted)
    Core->>Server: POST /api/v1/stack/submit (TLS 1.3)
    
    par AI診断 & 5分クーリングオフ開始
        Server->>AI: Structured Output (炎上リスク・感情診断)
        AI-->>Server: Risk Score: 18 (Low)
        Server->>Apalis: 5分遅延ジョブ登録
    and 合議リクエスト通知
        Server-->>Reviewer: WS: STACK_CREATED (制限時間タイマー開始)
    end

    Note over Reviewer: 本文改ざん不可<br>「承認 / 非承認」のみ選択
    Reviewer->>Server: POST /api/v1/stack/vote {'approved'}
    
    Note over Server,Apalis: 5分タイマー満了 & 合議承認完了

    par マルチSNS並行パブリッシュ
        Server->>SNS: XPublisher.publish() -> 200 OK
        Server->>SNS: BlueskyPublisher.publish() -> 429 RateLimit
    end

    Server->>Apalis: Blueskyのみリトライキューへ登録 (1分後再試行)
    Server-->>Core: WS: STACK_PARTIAL_SUCCESS (X: 送信済, Bluesky: リトライ中)
    Core->>LocalDB: UPDATE (Status: 'partial_posted')
    
    Server->>Server: 一時メディア (R2) 即時物理削除

```

---

## 6. 技術スタック・インフラ構成一覧

| レイヤー | コンポーネント | 採用技術 | 選定理由・役割 |
| --- | --- | --- | --- |
| **クライアント** | UI Framework | React 18 + TypeScript | コンポーネント再利用性、型安全性。 |
|  | Design System | shadcn/ui + TailwindCSS | 高速レンダリング、アクセシビリティ対応。 |
|  | Runtime | **Tauri 2.0 (Rust)** | 常駐メモリ数十MBの超軽量動作、単一コードベース。 |
|  | ローカルDB | **SQLite (SQLCipher + FTS5)** | 完全AES-256暗号化、30ms以内の高速FTS5検索。 |
|  | アプリロック | **Biometric / PIN (Argon2id)** | モバイル覗き見防止、セキュア鍵解放。 |
|  | 鍵管理 | `tauri-plugin-stronghold` / `keyring-rs` | OS標準セキュア領域連携。 |
| **サーバー** | API Framework | **Rust (Axum) + Tokio** | 高並列処理、メモリ安全、低遅延WebSocket。 |
|  | データベース | **PostgreSQL (SQLx)** | ACID特性、OAuthトークン暗号化保管、組織・監査ログ。 |
|  | タスクキュー | **`apalis` (Redisバックエンド)** | Rustネイティブ、5分遅延ジョブ、指数バックオフリトライ。 |
| **外部連携** | AI Engine | Gemini 1.5 Flash / GPT-4o-mini | Structured Outputs による高速・低コストリスク診断。 |
|  | 一時ストレージ | Cloudflare R2 (**24h TTL設定**) | 審査中の一時メディア同期＆自動自滅。 |
|  | SNS連携 | Strategy Pattern (X, Bluesky, Threads) | プラットフォーム依存を排除した拡張性設計。 |