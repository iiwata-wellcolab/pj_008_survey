# System Patterns

---
created: 2025-09-01T03:38:04Z
last_updated: 2025-09-01T03:38:04Z
version: 1.0
author: Claude Code PM System
---

## アーキテクチャパターン

### 全体アーキテクチャ：レイヤードアーキテクチャ + JAMstack

```mermaid
graph TB
    subgraph "Presentation Layer"
        A[Next.js Frontend<br/>React Components]
    end
    
    subgraph "API Layer"
        B[Next.js API Routes<br/>RESTful APIs]
    end
    
    subgraph "Business Logic Layer" 
        C[Supabase Database Functions<br/>Scoring Logic]
        D[Trigger Handlers<br/>Auto Processing]
    end
    
    subgraph "Data Layer"
        E[Supabase PostgreSQL<br/>Persistent Storage]
    end
    
    subgraph "External Services"
        F[Email Service<br/>Notifications]
        G[Vercel<br/>Hosting & CDN]
    end
    
    A --> B
    B --> E
    E --> C
    C --> D
    D --> F
    G --> A
```

### データフローパターン：Event-Driven Architecture

**イベント駆動のデータ処理フロー**
```
User Action → API Request → DB Write → Trigger Event → 
Business Logic → Score Calculation → Judgment Logic → 
Notification Event → External Service
```

## 設計パターン

### 1. プレゼンテーション層パターン

#### Model-View-Controller (MVC) 変形
- **Model**: TypeScript型定義 + Supabaseクライアント
- **View**: Reactコンポーネント（Pure Functions重視）
- **Controller**: Next.js API Routes + カスタムHooks

#### Component Composition パターン
```typescript
// 合成可能なコンポーネント設計
interface SurveyFormProps {
  questions: Question[];
  onSubmit: (responses: SurveyResponse) => void;
  onProgress: (progress: number) => void;
}

// 高次コンポーネント（HOC）パターン
const withValidation = <T,>(Component: React.ComponentType<T>) => {
  return (props: T & ValidationProps) => {
    // バリデーションロジック
    return <Component {...props} />;
  };
};
```

### 2. データアクセス層パターン

#### Repository パターン
```typescript
// データアクセス抽象化
interface SurveyRepository {
  create(response: SurveyResponse): Promise<Result<SurveyResponse>>;
  getByUserId(userId: string): Promise<Result<SurveyResponse[]>>;
  calculateScores(responseId: string): Promise<Result<SurveyScores>>;
}

class SupabaseSurveyRepository implements SurveyRepository {
  // Supabase固有の実装
}
```

#### Unit of Work パターン
```typescript
// トランザクション管理
class SurveyUnitOfWork {
  async execute<T>(operation: () => Promise<T>): Promise<Result<T>> {
    const transaction = await this.supabase.rpc('begin_transaction');
    try {
      const result = await operation();
      await this.supabase.rpc('commit_transaction');
      return success(result);
    } catch (error) {
      await this.supabase.rpc('rollback_transaction');
      return failure(error);
    }
  }
}
```

### 3. ビジネスロジック層パターン

#### Domain Model パターン
```typescript
// ドメインモデルによるビジネスロジックのカプセル化
class WeeklySurveyScore {
  private constructor(
    private roleClarity: number,
    private selfEfficacy: number, 
    private socialAcceptance: number
  ) {}

  static calculate(responses: SurveyResponse): WeeklySurveyScore {
    // スコア計算ロジック
    const roleClarity = this.calculateRoleClarity(responses);
    const selfEfficacy = this.calculateSelfEfficacy(responses);
    const socialAcceptance = this.calculateSocialAcceptance(responses);
    
    return new WeeklySurveyScore(roleClarity, selfEfficacy, socialAcceptance);
  }

  judge(weekNumber: number, previousScores: WeeklySurveyScore[]): Judgment {
    // 判定ロジック
    return JudgmentService.evaluate(this, weekNumber, previousScores);
  }
}
```

#### Service Layer パターン
```typescript
// ビジネス操作の調整
class SurveyProcessingService {
  async processSurveyResponse(response: SurveyResponse): Promise<ProcessingResult> {
    // 1. 回答保存
    const savedResponse = await this.surveyRepository.save(response);
    
    // 2. スコア計算
    const scores = await this.scoringService.calculate(savedResponse);
    
    // 3. 判定実行
    const judgment = await this.judgmentService.evaluate(scores);
    
    // 4. 通知判定
    if (judgment.requiresAlert()) {
      await this.notificationService.send(judgment);
    }
    
    return { scores, judgment };
  }
}
```

### 4. データベースパターン

#### Aggregate Root パターン
```sql
-- 集約ルートとしてのSurveyResponseエンティティ
-- 関連するScoreとJudgmentは集約内の値オブジェクト
CREATE TABLE weekly_survey_responses (
    id uuid PRIMARY KEY,
    user_id uuid NOT NULL,
    -- 集約ルート
    CONSTRAINT weekly_survey_responses_user_fkey 
        FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE weekly_survey_scores (
    id uuid PRIMARY KEY,
    survey_response_id uuid NOT NULL,
    -- 集約内エンティティ
    CONSTRAINT scores_response_fkey 
        FOREIGN KEY (survey_response_id) REFERENCES weekly_survey_responses(id)
);
```

#### Event Sourcing パターン（簡易版）
```sql
-- イベント履歴による状態管理
CREATE TABLE survey_events (
    id uuid PRIMARY KEY,
    aggregate_id uuid NOT NULL,
    event_type varchar NOT NULL, -- 'ResponseSubmitted', 'ScoreCalculated', 'JudgmentMade'
    event_data jsonb NOT NULL,
    occurred_at timestamp with time zone DEFAULT now()
);
```

## 通信パターン

### 1. API通信パターン

#### Request-Response パターン
```typescript
// 統一されたAPIレスポンス形式
interface APIResponse<T> {
  success: boolean;
  data?: T;
  error?: {
    code: string;
    message: string;
    details?: unknown;
  };
  meta: {
    timestamp: string;
    version: string;
  };
}

// Result型による型安全なエラーハンドリング
type Result<T> = 
  | { success: true; data: T }
  | { success: false; error: APIError };
```

#### Command Query Responsibility Segregation (CQRS) 簡易版
```typescript
// コマンド（書き込み）とクエリ（読み込み）の分離
interface SurveyCommand {
  execute(): Promise<CommandResult>;
}

interface SurveyQuery<T> {
  execute(): Promise<QueryResult<T>>;
}

class SubmitSurveyResponseCommand implements SurveyCommand {
  constructor(private response: SurveyResponse) {}
  
  async execute(): Promise<CommandResult> {
    // 書き込み処理
  }
}

class GetUserScoresQuery implements SurveyQuery<SurveyScore[]> {
  constructor(private userId: string) {}
  
  async execute(): Promise<QueryResult<SurveyScore[]>> {
    // 読み込み処理
  }
}
```

### 2. イベント通信パターン

#### Publisher-Subscriber パターン
```typescript
// イベントベースの疎結合
interface EventBus {
  publish(event: DomainEvent): void;
  subscribe<T extends DomainEvent>(
    eventType: string,
    handler: (event: T) => void
  ): void;
}

class SurveyResponseSubmittedEvent implements DomainEvent {
  constructor(
    public readonly responseId: string,
    public readonly userId: string,
    public readonly submittedAt: Date
  ) {}
}

// イベントハンドラー
class ScoreCalculationHandler {
  handle(event: SurveyResponseSubmittedEvent): void {
    // スコア計算処理をトリガー
    this.scoringService.calculateForResponse(event.responseId);
  }
}
```

## エラーハンドリングパターン

### 1. Result型によるエラーハンドリング
```typescript
// Railway-oriented Programming パターン
class SurveyService {
  async submitResponse(response: SurveyResponse): Promise<Result<ProcessingResult>> {
    return this.validateResponse(response)
      .andThen(validResponse => this.saveResponse(validResponse))
      .andThen(savedResponse => this.calculateScores(savedResponse))
      .andThen(scores => this.makeJudgment(scores))
      .mapError(error => this.enrichError(error));
  }
}
```

### 2. Circuit Breaker パターン
```typescript
// 外部サービス障害対応
class NotificationCircuitBreaker {
  private failureCount = 0;
  private readonly failureThreshold = 5;
  private isOpen = false;
  
  async execute<T>(operation: () => Promise<T>): Promise<Result<T>> {
    if (this.isOpen) {
      return failure(new ServiceUnavailableError());
    }
    
    try {
      const result = await operation();
      this.reset();
      return success(result);
    } catch (error) {
      this.recordFailure();
      return failure(error);
    }
  }
}
```

## セキュリティパターン

### 1. Guard Clause パターン
```typescript
// 早期リターンによる防御的プログラミング
class SurveyValidator {
  validate(response: SurveyResponse): ValidationResult {
    if (!response) return invalid('Response is required');
    if (!response.userId) return invalid('User ID is required');
    if (!response.answers) return invalid('Answers are required');
    
    // メインバリデーションロジック
    return this.validateAnswers(response.answers);
  }
}
```

### 2. Sanitization パターン
```typescript
// 入力データのサニタイゼーション
class InputSanitizer {
  sanitizeSurveyResponse(input: unknown): SurveyResponse {
    const sanitized = {
      userId: this.sanitizeUUID(input.userId),
      answers: this.sanitizeAnswers(input.answers),
      freeText: this.sanitizeText(input.freeText)
    };
    
    return this.validateAndReturn(sanitized);
  }
}
```

## パフォーマンスパターン

### 1. Lazy Loading パターン
```typescript
// 必要時に遅延読み込み
class SurveyData {
  private _scores?: SurveyScore[];
  
  async getScores(): Promise<SurveyScore[]> {
    if (!this._scores) {
      this._scores = await this.repository.loadScores(this.id);
    }
    return this._scores;
  }
}
```

### 2. Caching パターン
```typescript
// キャッシュによるパフォーマンス最適化
class CachedSurveyService {
  private cache = new Map<string, CacheEntry>();
  
  async getUserScores(userId: string): Promise<SurveyScore[]> {
    const cacheKey = `scores:${userId}`;
    const cached = this.cache.get(cacheKey);
    
    if (cached && !this.isExpired(cached)) {
      return cached.data;
    }
    
    const scores = await this.repository.getScores(userId);
    this.cache.set(cacheKey, {
      data: scores,
      expiresAt: Date.now() + this.cacheDuration
    });
    
    return scores;
  }
}
```

## 観測性パターン

### 1. Structured Logging パターン
```typescript
// 構造化ログ出力
class Logger {
  info(message: string, context: Record<string, unknown> = {}) {
    console.log(JSON.stringify({
      level: 'info',
      message,
      context,
      timestamp: new Date().toISOString(),
      service: 'survey-service'
    }));
  }
}
```

### 2. Correlation ID パターン
```typescript
// リクエスト追跡のための相関ID
class CorrelationContext {
  private static storage = new AsyncLocalStorage<string>();
  
  static run<T>(correlationId: string, callback: () => T): T {
    return this.storage.run(correlationId, callback);
  }
  
  static getId(): string | undefined {
    return this.storage.getStore();
  }
}
```

## 今後の拡張パターン

### 1. Plugin Architecture パターン
```typescript
// 将来の機能拡張に対応
interface SurveyPlugin {
  name: string;
  version: string;
  process(context: SurveyContext): Promise<PluginResult>;
}

class SurveyPluginManager {
  private plugins: SurveyPlugin[] = [];
  
  register(plugin: SurveyPlugin): void {
    this.plugins.push(plugin);
  }
  
  async execute(context: SurveyContext): Promise<ProcessingResult> {
    // プラグインチェーンの実行
    return this.plugins.reduce(
      (result, plugin) => result.then(ctx => plugin.process(ctx)),
      Promise.resolve(context)
    );
  }
}
```

これらのパターンにより、保守性・拡張性・テスタビリティを確保しながら、週次サーベイ機能の実装を進めます。