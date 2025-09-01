# Project Style Guide

---
created: 2025-09-01T03:38:04Z
last_updated: 2025-09-01T03:38:04Z
version: 1.0
author: Claude Code PM System
---

## コーディング規約

### 命名規則

#### 変数・関数名：snake_case
```typescript
// ✅ 正しい例
const survey_response_id = generateId();
const calculate_weekly_score = (responses: SurveyResponse[]) => {
  return process_score_calculation(responses);
};

// ❌ 間違った例
const surveyResponseId = generateId(); // camelCase
const CalculateWeeklyScore = () => {}; // PascalCase
```

#### クラス・コンポーネント名：PascalCase
```typescript
// ✅ 正しい例
class WeeklySurveyScore {
  private role_clarity_score: number;
}

const SurveyFormComponent: React.FC = () => {
  return <div>Survey Form</div>;
};

// ❌ 間違った例  
class weeklySurveyScore {} // camelCase
const survey_form_component = () => {}; // snake_case
```

#### 定数：UPPER_SNAKE_CASE
```typescript
// ✅ 正しい例
const MAX_SCORE_VALUE = 100;
const DEFAULT_SURVEY_DURATION = 7; // days
const ALERT_THRESHOLD_RED = 40;

// ❌ 間違った例
const maxScoreValue = 100; // camelCase
const default_survey_duration = 7; // snake_case
```

#### ファイル名：kebab-case
```
// ✅ 正しい例
survey-form.tsx
weekly-score-calculator.ts  
user-survey-repository.ts

// ❌ 間違った例
SurveyForm.tsx // PascalCase
survey_form.tsx // snake_case
surveyform.tsx // 単語区切りなし
```

#### データベース：snake_case
```sql
-- ✅ 正しい例（テーブル名）
weekly_survey_responses
survey_judgments
user_survey_mappings

-- ✅ 正しい例（カラム名）
role_clarity_score
submitted_at
is_completed
```

### TypeScript型定義

#### インターフェース設計
```typescript
// ✅ 基本的なインターフェース
interface SurveyResponse {
  id: string;
  user_id: string;
  survey_id: string;
  week_number: number;
  q1a: string;
  q1b: string;
  q1c: string;
  // ... 他の回答フィールド
  submitted_at: Date;
  created_at: Date;
}

// ✅ ネストしたオブジェクト
interface WeeklySurveyScores {
  id: string;
  survey_response_id: string;
  role_clarity: {
    score: number;
    breakdown: {
      q1_score: number;
      q2_score: number;
      q3_score: number;
    };
  };
  self_efficacy: {
    score: number;
    breakdown: {
      q4_score: number;
      q5_score: number;
    };
  };
  social_acceptance: {
    score: number;
    breakdown: {
      q6_score: number;
      q7_score: number;
    };
  };
  trend_score?: number;
  calculated_at: Date;
}
```

#### Union Types とEnums
```typescript
// ✅ 判定結果の型定義
type JudgmentLevel = 'excellent' | 'normal' | 'attention' | 'intervention';
type AlertLevel = 'none' | 'soft' | 'yellow' | 'red';

// ✅ Enum使用（定数的な値）
enum SurveyQuestionType {
  SINGLE_SELECT = 'single_select',
  MULTI_SELECT = 'multi_select',
  TEXT = 'text',
  RATING_SCALE = 'rating_scale'
}

// ✅ サーベイ状態の型
type SurveyStatus = 'pending' | 'in_progress' | 'completed' | 'expired';
```

#### API レスポンス型
```typescript
// ✅ 統一されたAPIレスポンス型
interface ApiResponse<T> {
  success: boolean;
  data?: T;
  error?: {
    code: string;
    message: string;
    details?: Record<string, unknown>;
  };
  meta: {
    timestamp: string;
    version: string;
    request_id?: string;
  };
}

// ✅ Result型パターン
type Result<T, E = Error> = 
  | { success: true; data: T }
  | { success: false; error: E };
```

### React コンポーネント規約

#### 関数コンポーネントの基本構造
```tsx
// ✅ 正しいコンポーネント構造
interface SurveyFormProps {
  initial_responses?: Partial<SurveyResponse>;
  on_submit: (responses: SurveyResponse) => Promise<void>;
  on_progress?: (progress: number) => void;
  is_loading?: boolean;
}

const SurveyForm: React.FC<SurveyFormProps> = ({
  initial_responses,
  on_submit,
  on_progress,
  is_loading = false
}) => {
  // ✅ State管理（snake_case）
  const [current_slide, set_current_slide] = useState(0);
  const [survey_responses, set_survey_responses] = useState<Partial<SurveyResponse>>(
    initial_responses || {}
  );

  // ✅ Effect hooks
  useEffect(() => {
    on_progress?.(current_slide / TOTAL_SLIDES);
  }, [current_slide, on_progress]);

  // ✅ Event handlers（snake_case）
  const handle_next_slide = useCallback(() => {
    if (current_slide < TOTAL_SLIDES - 1) {
      set_current_slide(prev => prev + 1);
    }
  }, [current_slide]);

  const handle_submit = useCallback(async () => {
    try {
      await on_submit(survey_responses as SurveyResponse);
    } catch (error) {
      console.error('Survey submission failed:', error);
    }
  }, [survey_responses, on_submit]);

  // ✅ JSX return
  return (
    <div className="survey-form">
      {/* コンポーネント内容 */}
    </div>
  );
};
```

#### Custom Hooks
```typescript
// ✅ カスタムフック（use + snake_case）
const use_survey_form = (initial_data?: Partial<SurveyResponse>) => {
  const [responses, set_responses] = useState(initial_data || {});
  const [is_valid, set_is_valid] = useState(false);
  
  const update_response = useCallback((field: string, value: string) => {
    set_responses(prev => ({
      ...prev,
      [field]: value
    }));
  }, []);

  const validate_responses = useCallback(() => {
    const validation_result = validate_survey_data(responses);
    set_is_valid(validation_result.is_valid);
    return validation_result;
  }, [responses]);

  return {
    responses,
    is_valid,
    update_response,
    validate_responses
  };
};
```

### API設計規約

#### RESTful API エンドポイント
```typescript
// ✅ RESTful設計
const API_ENDPOINTS = {
  // サーベイ関連
  SURVEYS: {
    WEEKLY: {
      LIST: '/api/surveys/weekly',
      DETAIL: (id: string) => `/api/surveys/weekly/${id}`,
      RESPONSES: '/api/surveys/weekly/responses',
      RESPONSE_DETAIL: (id: string) => `/api/surveys/weekly/responses/${id}`
    }
  },
  
  // スコア関連
  SCORES: {
    WEEKLY: {
      BY_USER: (user_id: string) => `/api/scores/weekly/users/${user_id}`,
      BY_RESPONSE: (response_id: string) => `/api/scores/weekly/responses/${response_id}`,
      TRENDS: (user_id: string) => `/api/scores/weekly/users/${user_id}/trends`
    }
  },
  
  // 通知関連
  NOTIFICATIONS: {
    SEND: '/api/notifications/send',
    HISTORY: (user_id: string) => `/api/notifications/users/${user_id}/history`
  }
} as const;
```

#### API Route実装
```typescript
// ✅ Next.js API Route（snake_case）
// pages/api/surveys/weekly/responses.ts
import type { NextApiRequest, NextApiResponse } from 'next';

interface CreateSurveyResponseRequest {
  user_id: string;
  survey_id: string;
  week_number: number;
  responses: Record<string, string | string[]>;
}

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse<ApiResponse<SurveyResponse>>
) {
  if (req.method === 'POST') {
    try {
      const request_data: CreateSurveyResponseRequest = req.body;
      
      // ✅ バリデーション
      const validation_result = validate_survey_request(request_data);
      if (!validation_result.is_valid) {
        return res.status(400).json({
          success: false,
          error: {
            code: 'VALIDATION_ERROR',
            message: 'Invalid request data',
            details: validation_result.errors
          },
          meta: {
            timestamp: new Date().toISOString(),
            version: '1.0'
          }
        });
      }

      // ✅ ビジネスロジック実行
      const survey_response = await create_survey_response(request_data);
      
      return res.status(201).json({
        success: true,
        data: survey_response,
        meta: {
          timestamp: new Date().toISOString(),
          version: '1.0'
        }
      });
    } catch (error) {
      return handle_api_error(res, error);
    }
  }

  res.setHeader('Allow', ['POST']);
  res.status(405).json({
    success: false,
    error: {
      code: 'METHOD_NOT_ALLOWED',
      message: 'Method not allowed'
    },
    meta: {
      timestamp: new Date().toISOString(),
      version: '1.0'
    }
  });
}
```

### データベース設計規約

#### テーブル設計
```sql
-- ✅ 週次サーベイ回答テーブル
CREATE TABLE weekly_survey_responses (
    id uuid PRIMARY KEY DEFAULT uuid_generate_v7(),
    tenant_id uuid NOT NULL,
    user_id uuid NOT NULL,
    survey_id uuid NOT NULL,
    week_number integer NOT NULL,
    
    -- 回答データ（snake_case）
    q1a varchar(50),
    q1b varchar(50), 
    q1c varchar(50),
    q2a varchar(50),
    q2b varchar(50),
    q2c varchar(50),
    q3a varchar(50),
    q3b varchar(50),
    q3c varchar(50),
    q4a varchar(50),
    q4b varchar(50),
    q4c varchar(50),
    q5a varchar(50),
    q5b varchar(50),
    q5c varchar(50),
    q6a text[], -- PostgreSQL array
    q6b text[],
    q6c text[],
    q7 text[],
    q8 text, -- 自由記述
    
    -- メタデータ
    is_completed boolean DEFAULT false,
    submitted_at timestamp with time zone,
    created_at timestamp with time zone NOT NULL DEFAULT now(),
    updated_at timestamp with time zone NOT NULL DEFAULT now(),
    
    -- 制約
    CONSTRAINT weekly_survey_responses_tenant_fkey 
        FOREIGN KEY (tenant_id) REFERENCES tenants(id),
    CONSTRAINT weekly_survey_responses_user_fkey 
        FOREIGN KEY (user_id) REFERENCES users(id),
    CONSTRAINT weekly_survey_responses_survey_fkey 
        FOREIGN KEY (survey_id) REFERENCES surveys(id),
    
    -- ユニーク制約（同一週の重複回答防止）
    CONSTRAINT weekly_survey_responses_user_week_unique 
        UNIQUE (tenant_id, user_id, week_number)
);

-- ✅ インデックス作成
CREATE INDEX idx_weekly_survey_responses_user_created 
    ON weekly_survey_responses (user_id, created_at);
CREATE INDEX idx_weekly_survey_responses_tenant_week 
    ON weekly_survey_responses (tenant_id, week_number);
```

### エラーハンドリング規約

#### エラー型定義
```typescript
// ✅ カスタムエラー型
class SurveyValidationError extends Error {
  constructor(
    message: string,
    public field: string,
    public value: unknown
  ) {
    super(message);
    this.name = 'SurveyValidationError';
  }
}

class DatabaseConnectionError extends Error {
  constructor(message: string, public original_error?: Error) {
    super(message);
    this.name = 'DatabaseConnectionError';
  }
}

// ✅ エラーハンドリング関数
const handle_api_error = (
  res: NextApiResponse,
  error: Error
): void => {
  console.error('API Error:', error);

  if (error instanceof SurveyValidationError) {
    res.status(400).json({
      success: false,
      error: {
        code: 'VALIDATION_ERROR',
        message: error.message,
        details: { field: error.field, value: error.value }
      },
      meta: {
        timestamp: new Date().toISOString(),
        version: '1.0'
      }
    });
    return;
  }

  if (error instanceof DatabaseConnectionError) {
    res.status(503).json({
      success: false,
      error: {
        code: 'SERVICE_UNAVAILABLE',
        message: 'Database temporarily unavailable'
      },
      meta: {
        timestamp: new Date().toISOString(),
        version: '1.0'
      }
    });
    return;
  }

  // デフォルトエラー
  res.status(500).json({
    success: false,
    error: {
      code: 'INTERNAL_SERVER_ERROR',
      message: 'An unexpected error occurred'
    },
    meta: {
      timestamp: new Date().toISOString(),
      version: '1.0'
    }
  });
};
```

### テスト規約

#### 単体テスト
```typescript
// ✅ テストファイル命名：[filename].test.ts
// weekly-score-calculator.test.ts
describe('calculate_weekly_scores', () => {
  it('should_calculate_role_clarity_score_correctly', () => {
    // ✅ テストケース名（snake_case + should形式）
    const mock_responses: SurveyResponse = {
      // テストデータ
    };

    const result = calculate_weekly_scores(mock_responses);
    
    expect(result.role_clarity.score).toBe(75);
    expect(result.role_clarity.breakdown.q1_score).toBe(25);
  });

  it('should_throw_error_for_invalid_responses', () => {
    const invalid_responses = {};
    
    expect(() => calculate_weekly_scores(invalid_responses))
      .toThrow(SurveyValidationError);
  });
});
```

### ログ・監視規約

#### 構造化ログ
```typescript
// ✅ ログ出力規約
interface LogEntry {
  level: 'debug' | 'info' | 'warn' | 'error';
  message: string;
  context: Record<string, unknown>;
  timestamp: string;
  service: string;
  correlation_id?: string;
}

const create_logger = (service_name: string) => {
  return {
    info: (message: string, context: Record<string, unknown> = {}) => {
      const log_entry: LogEntry = {
        level: 'info',
        message,
        context,
        timestamp: new Date().toISOString(),
        service: service_name,
        correlation_id: get_correlation_id()
      };
      console.log(JSON.stringify(log_entry));
    },
    
    error: (message: string, error: Error, context: Record<string, unknown> = {}) => {
      const log_entry: LogEntry = {
        level: 'error',
        message,
        context: {
          ...context,
          error_name: error.name,
          error_message: error.message,
          error_stack: error.stack
        },
        timestamp: new Date().toISOString(),
        service: service_name,
        correlation_id: get_correlation_id()
      };
      console.error(JSON.stringify(log_entry));
    }
  };
};
```

これらの規約に従い、一貫性とメンテナンス性を重視したコード開発を進めていきます。