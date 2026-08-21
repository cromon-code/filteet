# 画面遷移図 ＆ UIワイヤーフレーム設計書：Filteet（フィルティート）

**〜 感情AIバッファ ＆ 完全ローカル日記・マルチSNSセーフガード〜**

| 項目 | 内容 |
| --- | --- |
| **文書名** | Filteet 画面設計・画面遷移図・UIワイヤーフレーム仕様書 |
| **作成日** | 2026年8月20日 |
| **対象バージョン** | 2.8.0 (手動共有5分ガード・未対応監督者除外による動的合議判定・SVG完全反映版) |
| **上位ドキュメント** | [`requirements.md`](./requirements.md)（要件定義書 v1.2.0）, [`architecture.md`](./architecture.md)（アーキテクチャ設計書 v2.0.0） |

---

## 1. 画面一覧表 (Screen Catalog)

| 画面ID | 画面名称 | 対象ロール | 主な機能・役割 | プラン | 端末別挙動 |
| --- | --- | --- | --- | --- | --- |
| **SCR-001** | **メインタイムライン / 日記投稿** | 一般/投稿者 | コマンド付き高速検索、日記入力フォーム、文字数制御、センシティブトグル、投稿ログ表示、手動共有ボタンの5分クーリングオフ制限（カウントダウン表示）。 | 全プラン | 全端末共通（起動時メイン画面） |
| **SCR-002** | **送信スタック / キュー管理** | 投稿者 | 5分遅延タイマー、AIスコア表示、合議進捗メーター、手動キャンセル、SNS個別送信ステータス・再試行、合議タイムアウト時動的判定結果通知。 | Pro / Business | 全端末共通 |
| **SCR-003** | **感情カレンダー / 分析** | 一般/投稿者 | 月間感情ヒートマップ、ネガティブ/怒り比率グラフ、日付指定ログフィルタリング。 | 全プラン | 全端末共通 |
| **SCR-004** | **監督者レビュー画面** | 監督者 | 改ざん不可の個別の投稿本文・メディア閲覧、残り時間カウントダウン、ワンタップ承認/非承認。 | Pro / Business | 全端末共通 |
| **SCR-005** | **監督者ダッシュボード** | 監督者/管理者 | 所属タレント/社員の進行中合議リクエスト一括一覧、タイムアウト接近アラート、一括承認/非承認。 | Business | PC / タブレット推奨 |
| **SCR-006** | **設定 / 組織・権限管理** | 全ロール | アカウント設定、合議・タイマーパラメータ設定、ペアリング管理、メンバー招待、生体認証設定、手動共有ガードON/OFF設定、監査ログ出力。 | 全プラン (組織はBusiness) | 全端末共通 |
| **MOD-001** | **OS標準生体認証モーダル** | 全ロール | スマホ/タブレットにて、起動・復帰時にOS標準の Face ID / Touch ID / 指紋認証ダイアログを呼び出し。 | 全プラン | **モバイル/タブレットのみ** (任意設定) |

> [!NOTE]
> **PC版・モバイル版のロック仕様について**
> - **デスクトップPC（Windows / macOS / Linux）**: アプリ独自のロック画面は設外とし、OSのログイン・スクリーンロック機能に委ねることで即座に書き始められるUXを確保。
> - **スマホ / タブレット（iOS / Android）**: アプリ独自のPINコード画面は作らず、設定でONの場合のみ**OS標準の生体認証（Face ID / Touch ID）システムダイアログ**を直接コールする。

---

## 2. 画面遷移図 (Screen Transition Diagram)

![全画面遷移フロー図](./wireframes/scr_000_transition_flow.svg)

```mermaid
stateDiagram-v2
    [*] --> AppLaunch : アプリ起動 / バックグラウンド復帰

    state AppLaunch {
        state "プラットフォーム判定" as PlatformCheck <<choice>>
        PlatformCheck --> DesktopLaunch : PC版 (Desktop)
        PlatformCheck --> MobileLaunch : スマホ / タブレット版

        state MobileLaunch {
            state "生体認証設定" as BioSetting <<choice>>
            BioSetting --> DirectOpen : 設定 OFF
            BioSetting --> OS_Biometric_Modal : 設定 ON
            OS_Biometric_Modal --> DirectOpen : OS標準認証 成功
            OS_Biometric_Modal --> AuthFailed : 認証キャンセル/失敗
            AuthFailed --> OS_Biometric_Modal : 再試行
        }
    }

    DesktopLaunch --> SCR001_MainTimeline : 即時表示
    DirectOpen --> SCR001_MainTimeline : 暗号化DBアクセス許可

    state SCR001_MainTimeline {
        [*] --> FeedView
        FeedView --> PostEditing : 入力エリアフォーカス
        PostEditing --> SubmitLocal : ローカル保存 (SNS OFF)
        PostEditing --> SubmitStack : スタック投入 (SNS ON)
    }

    SCR001_MainTimeline --> SCR002_StackManager : 送信スタックタブ選択 / スタック投入時
    SCR001_MainTimeline --> SCR003_Analytics : 感情分析タブ選択
    SCR001_MainTimeline --> SCR006_Settings : 設定アイコンクリック

    state SCR002_StackManager {
        [*] --> QueueList
        QueueList --> CancelPost : 5分タイマー中「手動キャンセル」
        CancelPost --> SCR001_MainTimeline : ローカル下書き退避
        QueueList --> TimeoutDynamicResolution : 制限時間到達 (未回答除外・動的判定)
        TimeoutDynamicResolution --> PostPublished : 可決 (SNS並行送信)
        TimeoutDynamicResolution --> SCR001_MainTimeline : 否決/母数0 (下書き退避 & トースト表示)
        QueueList --> RetryFailedSNS : SNS失敗時「個別再試行」
    }

    state SCR003_Analytics {
        [*] --> HeatmapView
        HeatmapView --> SCR001_MainTimeline : カレンダー日付選択 (該当日のログ抽出)
    }

    -- 監督者 / 管理者フロー --

    [*] --> SCR004_Reviewer : 承認依頼プッシュ通知 / レビューURL
    SCR004_Reviewer --> SCR005_Dashboard : 一覧へ戻る

    state SCR005_Dashboard {
        [*] --> PendingRequestList
        PendingRequestList --> SingleReview : リクエスト行クリック
        SingleReview --> SCR004_Reviewer
        PendingRequestList --> BulkAction : 一括承認 / 一括非承認
    }

    SCR006_Settings --> SCR005_Dashboard : 組織管理メニュー選択 (Businessのみ)
```

---

## 3. UI ワイヤーフレーム仕様 (UI Wireframe Specs)

Filteetは、Discordライクな左サイドバー枠組み（プライベートなワークスペース感）に、𝕏 ライクな投稿フォーム ＆ カード表現を組み合わせた **ハイブリッド・ダークGlassmorphic UI** を採用します。

### 3.1 [SCR-001] メインタイムライン / 日記投稿画面 (Main Timeline)

![SCR-001 メインタイムライン / 日記投稿画面](./wireframes/scr_001_main_timeline.svg)

- **検索バー**: FTS5トリグラム対応コマンド検索 (`tag:`, `is:`, `risk:`)。
- **投稿フォーム**: 文字数制限なしローカル日記保存 ＋ 各SNS（𝕏 / Bluesky / Threads）文字数カウント動的制御・送信トグル。
- **手動共有ボタンのクーリングオフ制御**:
  - **保存直後（0〜5分未満）**: ボタン非活性（Disabled）、`⏳ 手動共有ガード中 (03:42)` のように残り時間をリアルタイム表示。
  - **5分経過後**: ボタン活性（Primary/Secondary）、`🔗 外部へ手動共有` の押下でOS標準共有シート起動 ＆ DBの `is_manual_shared` フラグを更新。
- **タイムラインログ**: 感情スコアバッジ、ローカル暗号化バッジ、AIリスクスコア判定タグ。各カード右上サブメニュー（`⋮` ケバブアイコン）内に「✏️ 本文の編集」「🗑️ 投稿の削除」を格納。

---

### 3.2 [SCR-002] 送信スタック ＆ クーリングオフ管理画面 (Stack Manager)

![SCR-002 送信スタック ＆ クーリングオフ管理画面](./wireframes/scr_002_stack_manager.svg)

- **カウントダウンタイマー**: 5分遅延プログレスバー表示。
- **AI判定 ＆ 合議状態**: リスクスコア ＋ 監督者判定状況（2/2名 完了）。
- **SNS個別パブリッシュステータス**: マルチSNS並行送信の個別状態（𝕏: 待機中 / Bluesky: 待機中 / Threads: 429 Error）および**個別単独リトライボタン**。
- **手動キャンセル**: 5分タイマー満了前の「ローカル下書き退避」処理。
- **合議タイムアウト動的判定ハンドリング**:
  - 制限時間満了時、未対応の監督者を母数から除外（`未回答 (除外)` 表示）。
  - 有効回答者のみで判定を実行：
    - **可決時**: 自動的にSNSパブリッシュへ移行し、`ℹ️ 未対応監督者を除外して合議可決されました` の通知を表示。
    - **否決 / 回答者ゼロ時**: カードが警告（Amber）スタイルに変化し、`⚠️ タイムアウト（否決または未回答）のため下書きへ退避しました` のバナーおよびトーストを表示。

---

### 3.3 [SCR-003] 感情カレンダー ＆ 分析画面 (Emotional Analytics)

月間の感情起伏を可視化し、メンタルヘルス管理と自己客観化を促す画面です。

![SCR-003 感情カレンダー ＆ 分析画面](./wireframes/scr_003_analytics.svg)

- **月間感情ヒートマップ**: カレンダーグリッドによる日別の感情状態（安定ポジティブ・軽度警戒・高感情）の視覚的トラッキング。
- **感情比率ブレイクダウン**: ポジティブ / ニュートラル / 怒り・愚痴の構成比プログレスバー ＆ 解析エンジン状態表示。
- **選択日ログ抽出**: カレンダーで選択した日付の感情ログ・タグ・テキスト一覧表示。

---

### 3.4 [SCR-004] 監督者レビュー画面 (Reviewer View)

![SCR-004 監督者レビュー画面](./wireframes/scr_004_reviewer_view.svg)

- **改ざん防止本文エリア**: 監督者によるテキスト編集・差し替え不可のロック枠表示。
- **タイマー ＆ AI補助**: 30分合議制限時間カウントダウン、AI判定スコア補助表示。
- **ワンタップ判定**: 「❌ 非承認 (却下)」 / 「✅ 承認する (Approve)」の二者択一ボタン。

---

### 3.5 [SCR-005] 監督者ダッシュボード (Business Manager Dashboard)

![SCR-005 監督者ダッシュボード](./wireframes/scr_005_dashboard.svg)

- **進行中キュー一覧**: 所属タレント/社員の審査リクエスト一括表示。
- **タイムアウト警戒**: 期限直前（4分前）のアラートバッジ表示。
- **一括操作**: 選択項目の一括承認 ＆ 一括非承認。

---

## 4. UI/UX デザインシステム仕様

### 4.1 カラーパレット (Tailwind / CSS Variables)
* **Background**: `hsl(224, 71%, 4%)` (Deep Midnight Blue - 静寂とプライバシーを表現)
* **Card Container**: `hsl(224, 71%, 8%)` (Dark Glassmorphic Surface)
* **Primary / Accent**: `hsl(217, 91%, 60%)` (Trust Royal Blue)
* **Success (承認/安全)**: `hsl(142, 71%, 45%)` (Emerald Green)
* **Warning (タイマー/注意/タイムアウト)**: `hsl(38, 92%, 50%)` (Amber Yellow)
* **Destructive (炎上危険/非承認)**: `hsl(0, 84%, 60%)` (Rose Red)

### 4.2 タイポグラフィ ＆ インタラクション
* **フォントファミリー**: `Inter`, `Noto Sans JP`, sans-serif (視認性と数字の等幅性を重視)。
* **マイクロアニメーション**:
  - 5分カウントダウンプログレスバーのスムーズイージング。
  - 手動共有カウントダウンの秒単位リアルタイム更新と活性化フェードイン。
  - ワンタップ承認ボタンのスケールフィードバック (Active state: `scale-95`)。
  - AIリスクスコアメーターの動的カラーグラデーション変化（0点: 翡翠色 → 100点: 警告赤色）。
  - タイムアウト判定後のスタック状態遷移アニメーション（可決送信への切り替え、または下書き退避トーストポップアップ）。