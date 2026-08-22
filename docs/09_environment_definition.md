# 環境定義書：Filteet（フィルティート）

| 項目 | 内容 |
| --- | --- |
| **文書名** | Filteet 環境定義書 (Infrastructure & Environment Specifications) |
| **作成日** | 2026年8月22日 |
| **対象バージョン** | 2.2.0 (Docker Compose 定義・CI/CD 署名・公証シークレット仕様反映版) |
| **上位ドキュメント** | [`02_requirements.md`](https://www.google.com/search?q=./02_requirements.md)（要件定義書）, [`03_architecture.md`](https://www.google.com/search?q=./03_architecture.md)（アーキテクチャ設計書）, [`05_database_design.md`](https://www.google.com/search?q=./05_database_design.md)（DB論理設計書）, [`06_api_specification.md`](https://www.google.com/search?q=./06_api_specification.md)（API仕様書） |

---

## 1. インフラ ＆ 環境構成鳥瞰図 (Environment Architecture)

Filteetは、プライバシーが厳格に保護された **「クライアント端末環境（Tauri 2.0 Desktop）」** と、高信頼・高スケーラブルな **「クラウドバックエンド環境（Axum / PostgreSQL / Redis / Cloudflare R2）」** から構成されます。開発（DEV）、検証（STG）、本番（PRD）の3環境を明確に分離して運用します。

![](./wireframes/environment_architecture.svg)

---

## 2. 環境別詳細定義 (Environment Specifications)

### 2.1 開発環境 (Development / DEV)

開発者がローカルマシン上で新機能の開発・単体テスト・結合テストを行うための環境です。

* **対象OS**: macOS 14+ (Apple Silicon / Intel), Windows 11 (x64), Linux (Ubuntu 22.04 LTS / Arch Linux)
* **ランタイム ＆ ツールチェーン**:
* **Rust**: `1.78.0` 以上 (Tauri Core ＆ バックエンド開発用)
* **Node.js**: `v20.x LTS` (React UI 開発用)
* **パッケージマネージャー**: `pnpm 9.x`
* **ビルドツール**: `Vite 5.x`, `Tauri CLI 2.0`


* **ローカルデータベース ＆ 暗号化キー**:
* **Client DB**: SQLite 3 (SQLCipher AES-256-GCM 暗号化有効化)
* **Key Storage**: OS標準セキュアストレージ（macOS Keychain / Windows Credential Manager / Linux Secret Service via `keyring-rs`）


* **ローカルコンテナ環境 (Docker Compose)**:
* `PostgreSQL 16`: ポート `5432` (`postgres:16-alpine`)
* `Redis 7.2`: ポート `6379` (`redis:7.2-alpine` - `apalis` タスクキュー検証用)
* `WireMock`: ポート `8081` (𝕏 / Bluesky / Threads API 外部通信モック)



#### ローカル開発用 `docker-compose.yml` 定義

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    container_name: filteet-dev-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: filteet_user
      POSTGRES_PASSWORD: filteet_dev_password
      POSTGRES_DB: filteet_dev
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7.2-alpine
    container_name: filteet-dev-redis
    restart: unless-stopped
    command: redis-server --appendonly yes
    ports:
      - "6379:6379"
    volumes:
      - redisdata:/data

  wiremock:
    image: wiremock/wiremock:3.5.2-alpine
    container_name: filteet-dev-wiremock
    restart: unless-stopped
    ports:
      - "8081:8080"
    volumes:
      - ./wiremock/__files:/home/wiremock/__files
      - ./wiremock/mappings:/home/wiremock/mappings

volumes:
  pgdata:
  redisdata:

```

---

### 2.2 検証環境 (Staging / STG)

社内テスターおよび限定されたドッグフーディングユーザーが、本番同等のインフラでE2Eテスト・合議ロジック・SNSパブリッシュの検証を行う環境です。

* **エンドポイント**:
* **REST API**: `[https://stg-api.filteet.com/api/v1](https://stg-api.filteet.com/api/v1)`
* **WebSocket**: `wss://[stg-api.filteet.com/ws/v1/notifications](https://stg-api.filteet.com/ws/v1/notifications)`


* **クラウドインフラ**:
* **サーバーコンテナ**: Render Web Services / AWS ECS Fargate STG Cluster (Auto Scaling: 1〜2 Task)
* **データベース**: Supabase STG / AWS RDS PostgreSQL 16 (Multi-Tenant staging DB)
* **キャッシュ ＆ タスクキュー**: Upstash Redis 7.2 / ElastiCache STG (`apalis` キュー)
* **オブジェクトストレージ**: Cloudflare R2 (`stg-filteet-media` バケット - 24時間TTL自動削除ライフサイクル適用)


* **クライアントアプリ配布**:
* **macOS**: TestFlight 内部テスト版 (コード署名・公証済み)
* **Windows / Linux**: GitHub Releases (Draft/Pre-release 内部配布バイナリ)



---

### 2.3 本番環境 (Production / PRD)

一般ユーザーおよび企業組織（Pro / Businessプラン）にサービスを提供する本番運用環境です。高い可用性、セキュリティ、障害耐性を備えます。

* **エンドポイント**:
* **REST API**: `[https://api.filteet.com/api/v1](https://api.filteet.com/api/v1)`
* **WebSocket**: `wss://[api.filteet.com/ws/v1/notifications](https://api.filteet.com/ws/v1/notifications)`


* **クラウドインフラ**:
* **サーバーコンテナ**: AWS ECS Fargate PRD Cluster (Rust Axum 超高速非同期コンテナ, Auto Scaling: 2〜10 Tasks, ALBs, TLS 1.3)
* **データベース**: AWS RDS for PostgreSQL 16 (Multi-AZ 冗長構成, Primary + Read Replica, 暗号化ストレージ KMS, 自動スナップショット)
* **キャッシュ ＆ タスクキュー**: AWS ElastiCache for Redis Cluster 7.2 (apalis ワーカープール: 5分遅延 ＆ 30分合議タイムアウト動的解決)
* **オブジェクトストレージ**: Cloudflare R2 (`prd-filteet-media` バケット - **24時間物理自動消去 Lifecycle Policy**)


* **クライアントアプリ配信**:
* **配信インフラ**: Cloudflare CDN ＋ Tauri Auto-Updater (暗号化公証署名チェック)
* **対応プラットフォーム**: macOS (Apple Silicon / Intel Universal), Windows 11 (MSI / NSIS Installer), Linux (AppImage / .deb)



---

## 3. 環境変数 ＆ シークレット仕様一覧 (Environment Variables Reference)

### 3.1 クライアント側環境変数 (`.env.local` / `tauri.conf.json`)

| 変数名 | 説明 | DEV 設定例 | PRD 設定例 |
| --- | --- | --- | --- |
| `VITE_API_BASE_URL` | クラウドAPIベースURL | `http://localhost:8080/api/v1` | `[https://api.filteet.com/api/v1](https://api.filteet.com/api/v1)` |
| `VITE_WS_BASE_URL` | WebSocket接続URL | `ws://localhost:8080/ws/v1` | `wss://[api.filteet.com/ws/v1](https://api.filteet.com/ws/v1)` |
| `VITE_ENABLE_ANALYTICS` | 匿名アナリティクスフラグ | `false` | `true` |

---

### 3.2 サーバー側環境変数 (AWS Secrets Manager / `.env`)

| 変数名 | 必須 | 説明 | DEV / STG / PRD 扱い |
| --- | --- | --- | --- |
| `DATABASE_URL` | **必須** | PostgreSQL 接続文字列 | Secrets Manager 管理 |
| `REDIS_URL` | **必須** | Redis 接続文字列 (apalis ワーカー用) | Secrets Manager 管理 |
| `JWT_SECRET` | **必須** | Bearer JWT 署名鍵 (256-bit) | Secrets Manager 管理 |
| `AES_KEY_BASE64` | **必須** | OAuthトークン暗号化用 AES-256-GCM 鍵 | Secrets Manager 管理 |
| `R2_ACCOUNT_ID` | **必須** | Cloudflare R2 アカウントID | 環境変数 |
| `R2_ACCESS_KEY_ID` | **必須** | R2 Access Key ID | Secrets Manager 管理 |
| `R2_SECRET_ACCESS_KEY` | **必須** | R2 Secret Access Key | Secrets Manager 管理 |
| `TWITTER_CLIENT_ID` | 任意 | 𝕏 OAuth 2.0 PKCE Client ID | API Console 発行 |
| `TWITTER_CLIENT_SECRET` | 任意 | 𝕏 OAuth 2.0 Client Secret | Secrets Manager 管理 |
| `BLUESKY_SERVICE_URL` | 任意 | Bluesky PDS Endpoint | `[https://bsky.social](https://bsky.social)` |
| `THREADS_CLIENT_ID` | 任意 | Threads Graph API App ID | Meta for Developers 発行 |
| `THREADS_CLIENT_SECRET` | 任意 | Threads Graph API App Secret | Secrets Manager 管理 |

---

### 3.3 CI/CD クライアントビルド・コード署名 ＆ 公証シークレット (GitHub Actions Secrets)

| シークレット名 | 対象OS | 説明 | 用途 |
| --- | --- | --- | --- |
| `TAURI_SIGNING_PRIVATE_KEY` | 全OS | Tauri Auto-Updater用 Ed25519 秘密鍵 | アプリ自動更新バイナリ署名検証 |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | 全OS | Ed25519 秘密鍵パスフレーズ | キー復号 |
| `APPLE_CERTIFICATE` | macOS | Base64エンコード済み Developer ID Application 証明書 (.p12) | macOS バイナリコード署名 |
| `APPLE_CERTIFICATE_PASSWORD` | macOS | .p12 証明書保護パスワード | 証明書インポート |
| `APPLE_SIGNING_IDENTITY` | macOS | 署名アイデンティティ名 (`Developer ID Application: ...`) | codesign ターゲット識別 |
| `APPLE_ID` | macOS | Apple Developer アカウントメールアドレス | Apple Notary Service 公証申請 |
| `APPLE_PASSWORD` | macOS | App用 App-Specific Password (2要素回避用) | 公証認証 |
| `APPLE_TEAM_ID` | macOS | 10桁の Apple 開発者 Team ID | 公証プロファイル照合 |
| `WINDOWS_CERTIFICATE` | Windows | Base64エンコード済み EV/OV コード署名証明書 (.pfx) | Windows インストーラー署名 (SmartScreen対策) |
| `WINDOWS_CERTIFICATE_PASSWORD` | Windows | .pfx 証明書パスワード | signtool 実行 |

---

## 4. ハードウェア ＆ サーバーサイジング指標 (Resource Sizing)

### 4.1 クライアント端末 必要スペック

| 項目 | 最小動作要件 (Minimum) | 推奨要件 (Recommended) |
| --- | --- | --- |
| **OS** | macOS 12 (Monterey) / Windows 10 (64-bit) / Ubuntu 20.04 | macOS 14 (Sonoma) / Windows 11 / Ubuntu 24.04 |
| **CPU** | Dual-core 1.6 GHz 以上 | Quad-core 2.0 GHz 以上 (M1/M2/M3 または Core i5/Ryzen 5 以上) |
| **メモリ (RAM)** | 4 GB | 8 GB 以上 |
| **空きストレージ** | 500 MB (SQLCipher DB ＆ ログ用) | 2 GB 以上 (添付画像キャッシュ含む) |

---

### 4.2 バックエンドサーバー サイジング基準 (10,000 DAU 想定)

| コンポーネント | インフラリソース | 冗長化 ＆ スケーリング |
| --- | --- | --- |
| **Axum Web Server** | AWS ECS Fargate (vCPU: 1.0, RAM: 2 GB) × 2 Tasks | CPU使用率 70% 超過で Max 10 Tasks へ自動スケール |
| **PostgreSQL 16** | AWS RDS `db.t4g.medium` (vCPU: 2, RAM: 4 GB, Storage: 100 GB SSD) | Multi-AZ Primary + Standby 構成 |
| **Redis 7.2 (apalis)** | AWS ElastiCache `cache.t4g.small` (RAM: 1.37 GB) | 自動ノードフェイルオーバー付きプライマリ ＋ レプリカ |
| **Cloudflare R2** | Standard Object Storage (S3互換) | 24時間物理自動消去 Lifecycle Policy 適用 |

---

## 5. 環境別セキュリティ ＆ コンプライアンスポリシー

1. **ゼロ知識プライバシー (Zero-Knowledge Privacy Enforcement)**:
* Freeプランの日記本文データおよび暗号化キーはクライアント端末外へ一切送出しない。
* DEV / STG / PRD すべての環境において、ローカルSQLiteは SQLCipher (AES-256-GCM) で強制保護。


2. **クラウドデータの24時間/5分消去規則 (TTL & Auto Purge Policy)**:
* STGおよびPRDの R2 バケットには **24時間自滅バケットポリシー** を設定。
* 合議結果が確定した審査リクエストデータは、確定後 5分以内に PostgreSQL から物理削除（`apalis` ワーカーが実行）。


3. **通信の全面暗号化 (TLS 1.3 / WSS)**:
* すべての外部APIリクエストおよび WebSocket 通信は TLS 1.3 以上を強制（TLS 1.0/1.1 非無効化）。



---

### 📄 関連ファイル

* [`02_requirements.md`](https://www.google.com/search?q=./02_requirements.md) （要件定義書）
* [`03_architecture.md`](https://www.google.com/search?q=./03_architecture.md) （システムアーキテクチャ設計書）
* [`05_database_design.md`](https://www.google.com/search?q=./05_database_design.md) （データベース論理設計書）
* [`06_api_specification.md`](https://www.google.com/search?q=./06_api_specification.md) （API仕様書）