# Project Structure

---
created: 2025-09-01T03:38:04Z
last_updated: 2025-09-01T03:38:04Z
version: 1.0
author: Claude Code PM System
---

## 現在のプロジェクト構造

### ルートディレクトリ構成
```
pj_008_survey/
├── .claude/                    # Claude Code PM システムディレクトリ
├── .gitignore                  # Git除外ファイル設定
├── .mcp.json                   # MCP設定ファイル
├── AGENTS.md                   # エージェント仕様
├── CLAUDE.md                   # Claude開発ガイドライン
├── COMMANDS.md                 # コマンドリファレンス
├── install/                    # インストールスクリプト
├── LICENSE                     # ライセンスファイル
├── misc/                       # プロジェクト資料・設計書
├── README.md                   # プロジェクト概要
└── screenshot.webp             # スクリーンショット
```

### .claude/ ディレクトリ構成
Claude Code PMシステムの管理ファイル群
```
.claude/
├── agents/                     # 専用エージェント定義
│   ├── code-analyzer.md        # コード分析エージェント
│   ├── file-analyzer.md        # ファイル分析エージェント
│   ├── parallel-worker.md      # 並列作業エージェント
│   └── test-runner.md          # テスト実行エージェント
├── commands/                   # PM コマンド定義
│   ├── context/                # コンテキスト管理コマンド
│   ├── pm/                     # プロジェクト管理コマンド（40個以上）
│   └── testing/                # テスト実行コマンド
├── context/                    # プロジェクトコンテキスト（本ファイル群）
│   ├── project-brief.md        # プロジェクト要約
│   ├── project-overview.md     # システム概要
│   ├── progress.md            # 進捗状況
│   ├── project-structure.md   # ファイル構成（このファイル）
│   └── tech-context.md        # 技術仕様
├── epics/                      # エピック管理（未使用）
├── prds/                       # PRD（Product Requirements Document）
├── rules/                      # 開発ルール・規約
├── scripts/                    # 自動化スクリプト
│   ├── pm/                     # PM関連スクリプト
│   └── test-and-log.sh        # テスト・ログスクリプト
├── CLAUDE.md                   # 基本設定ファイル
└── settings.local.json         # ローカル設定
```

### misc/ ディレクトリ構成
プロジェクト設計資料・仕様書の格納場所
```
misc/
├── 2025-08-29 週次サーベイ設問.md        # サーベイ設問定義
├── 2025-08-31 DB Schema.md               # 既存DBスキーマ
├── 2025-08-31 サーベイスコアリングロジック仕様.md  # スコア計算仕様
├── 2025-09-01 QandA 1.md                 # 要件確認Q&A
├── 2025-09-01 サーベイ設計イメージ.md      # 設計概要
├── 2025-09-01 サーベイ機能環境情報.md      # 技術環境情報
├── onboarding-survey-ui.html             # UIプロトタイプ（完成版）
└── README.md                             # プロジェクト目的説明
```

## 実装予定の構造

### Next.js アプリケーション構造（計画）
```
src/                            # ソースコードディレクトリ
├── components/                 # Reactコンポーネント
│   ├── survey/                 # サーベイ関連コンポーネント
│   │   ├── question-slide.tsx  # 質問スライドコンポーネント
│   │   ├── progress-bar.tsx    # プログレスバー
│   │   ├── navigation.tsx      # ナビゲーション
│   │   └── survey-form.tsx     # メインフォーム
│   ├── ui/                     # 共通UIコンポーネント
│   │   ├── button.tsx          # ボタンコンポーネント
│   │   ├── checkbox.tsx        # チェックボックス
│   │   ├── radio.tsx           # ラジオボタン
│   │   └── textarea.tsx        # テキストエリア
│   └── layout/                 # レイアウトコンポーネント
│       ├── header.tsx          # ヘッダー
│       └── footer.tsx          # フッター
├── pages/                      # Next.js ページ
│   ├── api/                    # API Routes
│   │   ├── surveys/           # サーベイ関連API
│   │   │   ├── weekly/        # 週次サーベイAPI
│   │   │   │   ├── [id].ts    # 個別サーベイ取得
│   │   │   │   └── responses.ts # 回答送信
│   │   │   └── scores/        # スコア関連API
│   │   │       └── [user_id].ts # ユーザー別スコア取得
│   │   └── notifications/     # 通知関連API
│   │       └── send.ts        # 通知送信
│   ├── surveys/               # サーベイページ
│   │   └── weekly/           # 週次サーベイページ
│   │       └── [id].tsx      # 動的サーベイページ
│   ├── _app.tsx              # Appコンポーネント
│   ├── _document.tsx         # Documentコンポーネント
│   └── index.tsx             # トップページ
├── lib/                       # ユーティリティ関数
│   ├── supabase.ts           # Supabaseクライアント
│   ├── scoring.ts            # スコア計算ロジック
│   ├── validation.ts         # バリデーション関数
│   └── utils.ts              # 汎用ユーティリティ
├── types/                     # TypeScript型定義
│   ├── survey.ts             # サーベイ関連型
│   ├── score.ts              # スコア関連型
│   ├── user.ts               # ユーザー関連型
│   └── api.ts                # API関連型
├── styles/                    # スタイルファイル
│   ├── globals.css           # グローバルスタイル
│   ├── survey.module.css     # サーベイ専用スタイル
│   └── components.module.css # コンポーネント用スタイル
└── constants/                 # 定数定義
    ├── survey-questions.ts    # サーベイ設問定義
    ├── scoring-rules.ts       # スコア計算ルール
    └── alert-conditions.ts    # アラート条件
```

### データベースマイグレーション構造（計画）
```
supabase/
├── migrations/                # データベースマイグレーション
│   ├── 001_create_weekly_survey_responses.sql
│   ├── 002_create_weekly_survey_scores.sql
│   ├── 003_create_survey_judgments.sql
│   ├── 004_create_indexes.sql
│   └── 005_create_triggers.sql
├── functions/                 # Supabase Database Functions
│   ├── calculate_weekly_scores.sql    # 週次スコア計算
│   ├── judge_survey_results.sql       # 判定ロジック
│   └── send_alert_notifications.sql   # アラート通知
└── triggers/                  # データベーストリガー
    ├── on_response_insert.sql         # 回答挿入時トリガー
    └── on_score_update.sql           # スコア更新時トリガー
```

## ファイル命名規約

### ディレクトリ命名
- **kebab-case**: `survey-components`, `api-routes`
- **小文字英数字**: 可読性重視
- **複数形**: `components`, `pages`, `types`

### ファイル命名

**React コンポーネント**
- **PascalCase**: `SurveyForm.tsx`, `QuestionSlide.tsx`
- **機能別**: `survey-form.tsx`, `question-slide.tsx`

**API Routes**
- **kebab-case**: `survey-responses.ts`
- **RESTful**: `[id].ts` (動的ルート)

**型定義ファイル**
- **kebab-case**: `survey-types.ts`, `api-types.ts`
- **複数形**: `types/surveys.ts`

**スタイルファイル**
- **Module CSS**: `component.module.css`
- **kebab-case**: `survey-form.module.css`

### データベース命名
- **snake_case**: `weekly_survey_responses`, `survey_judgments`
- **複数形テーブル**: `users`, `surveys`, `scores`
- **関連テーブル**: `survey_responses`, `survey_scores`

## モジュール構成戦略

### コンポーネント分割方針
```
Atomic Design パターン採用
├── Atoms (最小単位)
│   ├── Button, Input, Checkbox
│   └── Typography, Icon
├── Molecules (組み合わせ)
│   ├── FormField, RadioGroup
│   └── QuestionBlock
├── Organisms (機能単位)
│   ├── SurveyForm, ProgressHeader
│   └── NavigationControls
└── Templates/Pages (画面単位)
    ├── SurveyPage, ResultPage
    └── AdminDashboard
```

### API構成方針
```
RESTful API設計
├── Resource-based URLs
│   ├── /api/surveys/weekly
│   ├── /api/scores/weekly
│   └── /api/notifications
├── HTTP Methods活用
│   ├── GET (取得), POST (作成)
│   ├── PUT (更新), DELETE (削除)
│   └── PATCH (部分更新)
└── Response統一
    ├── 成功: { success: true, data: {...} }
    └── エラー: { success: false, error: {...} }
```

## 依存関係管理

### パッケージ構成（計画）
```json
{
  "dependencies": {
    "next": "最新安定版",
    "react": "18系",
    "typescript": "5系",
    "@supabase/supabase-js": "2系"
  },
  "devDependencies": {
    "@types/react": "18系",
    "eslint": "8系", 
    "prettier": "3系"
  }
}
```

### 外部サービス依存
- **Supabase**: データベース・認証・リアルタイム
- **Vercel**: ホスティング・デプロイメント
- **Email Service**: 通知配信（SendGrid/AWS SES）

## ビルド・デプロイ構成

### 開発ワークフロー（計画）
```
開発フロー
├── ローカル開発
│   ├── npm run dev (開発サーバー)
│   ├── npm run lint (静的解析)
│   └── npm run type-check (型チェック)
├── ステージング
│   ├── Vercel Preview Deploy
│   └── Supabase Staging DB
└── プロダクション
    ├── Vercel Production Deploy
    └── Supabase Production DB
```

### 環境変数管理
```
.env.local (ローカル開発)
├── NEXT_PUBLIC_SUPABASE_URL
├── NEXT_PUBLIC_SUPABASE_ANON_KEY
├── SUPABASE_SERVICE_ROLE_KEY
└── EMAIL_API_KEY

.env.production (本番環境)
├── 同上 (本番向け値)
└── 追加のセキュリティ設定
```

## 今後の構造拡張計画

### フェーズ2: 管理機能追加時
```
新規追加予定
├── pages/admin/              # 管理画面
├── components/admin/         # 管理用コンポーネント  
├── api/admin/               # 管理API
└── types/admin.ts           # 管理機能型定義
```

### フェーズ3: 多種サーベイ対応時
```
拡張計画
├── components/surveys/
│   ├── daily/              # 日次サーベイ
│   ├── monthly/            # 月次サーベイ
│   └── custom/             # カスタムサーベイ
└── 共通化リファクタリング
```

---

**注意**: この構造は現在の設計に基づく計画であり、実装過程で調整される可能性があります。