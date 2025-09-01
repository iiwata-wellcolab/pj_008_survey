# Technical Context

---
created: 2025-09-01T03:38:04Z
last_updated: 2025-09-01T03:38:04Z
version: 1.0
author: Claude Code PM System
---

## 技術スタック

### フロントエンド技術

**主要フレームワーク**
- **Next.js**: React-based フルスタックフレームワーク（最新安定版使用予定）
- **TypeScript**: 型安全性を確保したJavaScript
- **React**: UIコンポーネントライブラリ

**スタイリング**
- **CSS-in-JS** または **Tailwind CSS**: レスポンシブデザイン対応
- **カスタムCSS**: HTMLプロトタイプからの移行

**UI/UX要件**
- プログレッシブWeb UI（ウィザード形式）
- レスポンシブデザイン（PC・スマートフォン対応）
- アクセシビリティ対応（WCAG 2.1 AA準拠）

### バックエンド技術

**API層**
- **Next.js API Routes**: RESTful API実装
- **HTTP Methods**: GET, POST, PUT, DELETE
- **認証**: Supabase Auth（将来実装予定）

**データベース**
- **Supabase PostgreSQL**: メインデータストア
- **Database Functions**: サーバーサイド処理（スコア計算）
- **Triggers**: リアルタイムデータ処理
- **Row Level Security (RLS)**: セキュリティ層

**リアルタイム処理**
- **Supabase Realtime**: WebSocket接続（将来利用予定）
- **Database Triggers**: 自動スコア計算トリガー
- **Background Jobs**: 通知処理

### インフラストラクチャ

**ホスティング**
- **Vercel**: フロントエンド・API層のホスティング
- **CDN**: 静的ファイル配信
- **サーバーレス**: 自動スケーリング対応

**データベースホスティング**
- **Supabase Cloud**: マネージドPostgreSQLサービス
- **自動バックアップ**: 日次バックアップ設定
- **接続プーリング**: pgBouncer利用

**通知インフラ**
- **Email API**: SendGrid または AWS SES（簡易実装）
- **Webhook**: 将来のSlack/Teams統合準備

## 開発環境とツール

### 開発ツール
- **Node.js**: LTS版使用
- **npm/yarn**: パッケージ管理
- **ESLint**: コード品質管理
- **Prettier**: コードフォーマット
- **Claude Code PM System**: spec駆動開発

### バージョン管理
- **Git**: ソースコード管理
- **GitHub**: リモートリポジトリ（spec駆動開発の中核）
- **GitHub Issues**: タスク管理・進捗追跡
- **GitHub Projects**: 可視化・ワークフロー管理

### 環境分離
```
開発環境 (development)
├── ローカル開発サーバー
├── Supabase Local（将来設定）
└── テストデータベース

本番環境 (production)  
├── Vercel Production
├── Supabase Production
└── 本番データベース
```

## データアーキテクチャ

### データベース設計パターン
- **マルチテナンシー**: tenant_id によるデータ分離
- **UUIDv7**: 主キー設計（時系列ソート可能）
- **監査ログ**: created_at, updated_at, created_by, updated_by
- **ソフトデリート**: 論理削除による履歴保持

### パフォーマンス最適化
- **インデックス戦略**: 
  - user_id + created_at （時系列クエリ最適化）
  - tenant_id + survey_type （マルチテナント最適化）
- **クエリ最適化**: N+1問題回避、JOIN最適化
- **キャッシュ戦略**: Supabase内蔵キャッシュ利用

### データ保護
- **暗号化**: 保存時暗号化（Supabase標準）
- **通信暗号化**: HTTPS/TLS 1.3
- **個人情報保護**: 最小限のデータ収集、匿名化オプション

## API設計

### RESTful API規約
```
GET    /api/surveys/weekly/{id}        # サーベイ情報取得
POST   /api/surveys/weekly/responses   # 回答送信
GET    /api/surveys/weekly/scores/{user_id}  # スコア履歴取得
POST   /api/notifications/send         # 通知送信
```

### レスポンス形式
```typescript
// 成功レスポンス
{
  "success": true,
  "data": { ... },
  "meta": {
    "timestamp": "2025-09-01T03:38:04Z",
    "version": "1.0"
  }
}

// エラーレスポンス  
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "必須項目が未入力です",
    "details": { ... }
  }
}
```

### パフォーマンス要件
- **API応答時間**: 500ms以内
- **同時接続**: 100ユーザー
- **レート制限**: IP別制限設定

## セキュリティ

### 認証・認可
- **Supabase Auth**: JWT-based認証（将来実装）
- **Row Level Security**: テーブル単位のアクセス制御
- **RBAC**: Role-Based Access Control

### データセキュリティ
- **入力検証**: SQL Injection防止
- **XSS防止**: Content Security Policy
- **CSRF防止**: SameSite Cookie設定

### プライバシー
- **匿名化オプション**: 個人特定情報の除外
- **データ保持ポリシー**: 最大2年間、削除ポリシー
- **GDPR準拠**: データ削除権、ポータビリティ権

## 監視・ロギング

### APM (Application Performance Monitoring)
- **Vercel Analytics**: フロントエンドメトリクス
- **Supabase Monitoring**: データベースメトリクス
- **カスタムメトリクス**: スコア計算処理時間

### ログ管理
- **構造化ログ**: JSON形式、フィールド統一
- **ログレベル**: ERROR, WARN, INFO, DEBUG
- **ログ保持**: 30日間

### エラー追跡
- **エラー通知**: クリティカルエラーのリアルタイム通知
- **エラー集計**: 種別ごとの統計情報
- **デバッグ情報**: スタックトレース、コンテキスト情報

## コーディング規約

### 命名規則
- **変数・関数名**: snake_case
- **コンポーネント名**: PascalCase
- **ファイル名**: kebab-case
- **データベース**: snake_case（テーブル・カラム）

### ファイル構成
```
src/
├── components/        # React コンポーネント
├── pages/            # Next.js ページ
├── api/              # API Routes
├── lib/              # ユーティリティ関数
├── types/            # TypeScript型定義
└── styles/           # スタイルファイル
```

### コード品質
- **ESLint**: 静的解析ルール適用
- **Prettier**: 自動フォーマット
- **TypeScript strict**: 厳密な型チェック
- **単体テスト**: Jest + Testing Library

## 依存関係管理

### 主要依存パッケージ（予定）
```json
{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0", 
    "typescript": "^5.0.0",
    "@supabase/supabase-js": "^2.0.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/react": "^18.0.0",
    "eslint": "^8.0.0",
    "prettier": "^3.0.0"
  }
}
```

### 脆弱性管理
- **npm audit**: 定期的な脆弱性チェック
- **Dependabot**: 自動更新通知
- **Security Headers**: セキュリティヘッダー設定

## パフォーマンス戦略

### フロントエンド最適化
- **Code Splitting**: ページ別コード分割
- **Image Optimization**: Next.js Image最適化
- **Bundle Analysis**: バンドルサイズ監視

### バックエンド最適化
- **Database Connection Pooling**: 接続プール管理
- **Query Optimization**: N+1問題対策
- **Caching Strategy**: レスポンスキャッシュ

### 監視指標
- **Core Web Vitals**: LCP, FID, CLS測定
- **API Latency**: P95, P99レイテンシ
- **Database Performance**: クエリ実行時間