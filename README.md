# Service Booking API

用 TypeScript、Koa 與 SQLite 示範會員登入、服務管理與預約付款流程。可以從 [Swagger 路由](src/routes/swagger-routes.ts) 查看 API，或沿著 [預約控制器](src/controllers/booking-controller.ts) 追蹤服務查詢、模擬付款與回應。

> **示範範圍**　會員和服務資料使用 SQLite。預約成功時會產生示範編號，尚未把預約寫入資料庫。付款與退款使用獨立的本機模擬服務。請使用虛構資料。

## 📖 目錄

- [專案簡介](#-專案簡介)
- [快速開始](#-快速開始)
- [系統架構](#系統架構)
- [API 文檔](#-api-文檔)
- [開發指南](#-開發指南)
- [測試策略](#-測試策略)
- [CI/CD 流程](#-cicd-流程)
- [Docker 容器化](#-docker-容器化)
- [監控與維運](#-監控與維運)
- [學習路線圖](#-學習路線圖)
- [常見問題](#-常見問題)
- [貢獻指南](#-貢獻指南)

---

## 🌟 專案簡介

### 核心功能

```mermaid
graph TD
    A[Service Booking API] --> B[會員系統]
    A --> C[服務管理]
    A --> D[資料管理]
    A --> E[系統功能]

    B --> B1[註冊功能]
    B --> B2[登入驗證]
    B --> B3[JWT Token]
    B --> B4[密碼加密]

    C --> C1[服務列表]
    C --> C2[服務詳情]
    C --> C3[新增服務]
    C --> C4[更新服務]
    C --> C5[刪除服務]

    D --> D1[SQLite 資料庫]
    D --> D2[Sequelize ORM]
    D --> D3[資料遷移]
    D --> D4[種子資料]

    E --> E1[輸入驗證]
    E --> E2[錯誤處理]
    E --> E3[日誌記錄]
    E --> E4[健康檢查]
```

### 技術特色

- 🎯 **TypeScript** - 完整的型別安全保護
- 🚀 **Koa 框架** - 輕量且高效的 Web 框架
- 🗄️ **SQLite + Sequelize** - 嵌入式資料庫與 ORM
- 🔐 **JWT + bcrypt** - 登入驗證與密碼雜湊
- ✅ **Joi 驗證** - 請求參數與 body 驗證
- 🛡️ **速率限制 + reCAPTCHA** - 登入與註冊端點保護
- 🖥️ **管理後台 + Swagger UI** - 內建 `/admin` 與 `/api-docs`
- 🧪 **Jest 測試** - 單元測試與整合測試
- 📝 **ESLint + Prettier** - 統一的程式碼風格
- 📊 **OpenTelemetry + Jaeger** - 分散式追蹤與效能觀察

---

## 🚀 快速開始

需要 Git、Node.js 20.10.0 以上及 npm 10 以上。使用 nvm 時可在專案目錄執行 `nvm install` 與 `nvm use`，版本見 [`.nvmrc`](.nvmrc)。

### 1. 安裝與設定

```bash
git clone https://github.com/tboydar/service-booking-api.git
cd service-booking-api
npm ci
[ -f .env ] || cp .env.example .env
```

在 `.env` 填入獨立的 `JWT_SECRET` 後再啟動。可用密碼管理器產生隨機字串，請勿把金鑰貼進 issue 或提交到 Git。

| 設定 | 本機用途 |
|---|---|
| `PORT=3000` | API 和示範頁面共用的連接埠 |
| `DATABASE_STORAGE=./database.sqlite` | Sequelize 使用的 SQLite 檔案 |
| `RECAPTCHA_ENABLED=false` | 本機範本關閉 reCAPTCHA。內建的 [Google 測試金鑰](https://developers.google.com/recaptcha/docs/faq) 只供測試 |

其他設定見 [環境範本](.env.example)。在公開環境啟用 reCAPTCHA 前，請同時更新伺服器設定與示範頁面使用的 site key。Secret key 只保存在伺服器端。

**原生套件與鎖檔**　請保留 `package-lock.json`。[套件設定](package.json) 將仍要求 `tar` 6.x 的相依套件固定使用 7.5.24。這些安裝工具仍使用 Node.js 串流介面。更新 `sqlite3` 或 `bcrypt` 時，請重新檢查覆寫需求和原生模組安裝流程。

### 2. 初始化資料庫並啟動

```bash
npm run migrate
# 選用，只在本機測試資料庫載入示範帳號和服務
npm run seed
npm run dev
```

在另一個終端機執行 `curl -fsS http://localhost:3000/health`。正常時回應的 `data.status` 為 `healthy`。再開啟 [Swagger UI](http://localhost:3000/api-docs)、[管理後台](http://localhost:3000/admin/login) 或 [示範頁面](http://localhost:3000/demo/)。

### 3. 選用的付款示範

保留 API 程序，在專案根目錄的另一個終端機執行 `node payment-service.js`。預約控制器會連線至 `localhost:3001` 的 [模擬付款服務](payment-service.js)。單獨測試會員與服務列表時可略過這一步。

---

## 追蹤預約和付款的兩種狀態

在本機啟動上面的模擬付款服務並成功建立預約後，保留 `POST /booking/create` 回傳的 `data.bookingId` 和 `data.transactionId`。用同一筆示範資料，對照[狀態查詢路由](src/routes/booking-routes.ts)的兩種呼叫。

| 請求 | [控制器](src/controllers/booking-controller.ts)的處理 | 回應中要看的欄位 |
| --- | --- | --- |
| `GET /booking/status/{bookingId}` | 直接回傳簡化的預約狀態 | `data.status` 為 `confirmed` |
| `GET /booking/status/{bookingId}?transactionId={transactionId}` | 另向模擬付款服務查詢 | `data.paymentStatus`、`data.amount` |

[付款服務](payment-service.js)的狀態端點固定回傳 `completed` 和金額 1000。若已設定追蹤匯出，可檢查第二次請求才會建立的 `external.payment_status_check` span。依 [OpenTelemetry 的追蹤模型](https://opentelemetry.io/docs/concepts/signals/traces/)，Trace ID 用來串起同一條追蹤中的操作。跨請求對照業務資料時仍需保留預約與交易編號。模擬回應不能作為實際扣款憑證。

---

## 系統架構

### 整體架構圖

```mermaid
flowchart TB
    subgraph "客戶端"
        Browser["瀏覽器 / Admin / Demo 頁面"]
        API_Client["API Client"]
    end

    subgraph "應用程式"
        API["Koa API Server"]
        Middleware["驗證 / CORS / Rate Limit / Tracing"]
        Auth["JWT 認證"]
        Services["服務管理"]
        Booking["預約與支付示範流程"]
        Admin["管理後台"]
    end

    subgraph "資料層"
        SQLite[(SQLite database.sqlite)]
        RateLimitDB[(SQLite ratelimit.sqlite)]
    end

    subgraph "外部 / 觀測"
        Payment["Mock Payment Service<br/>payment-service.js"]
        Jaeger["Jaeger 追蹤"]
        Logs["Winston 日誌"]
        Health["GET /health"]
    end

    Browser --> API
    API_Client --> API
    API --> Middleware
    Middleware --> Auth
    Middleware --> Services
    Middleware --> Booking
    API --> Admin

    Auth --> SQLite
    Services --> SQLite
    Middleware --> RateLimitDB
    Booking --> Payment

    API --> Jaeger
    API --> Logs
    API --> Health
```

### 分層架構設計

```mermaid
flowchart LR
    subgraph "表現層 (Presentation)"
        Routes["路由<br/>Routes"]
        Middlewares["中介軟體<br/>Middlewares"]
        Validators["驗證器<br/>Validators"]
    end

    subgraph "業務層 (Business)"
        Controllers["控制器<br/>Controllers"]
        Services["服務<br/>Services"]
    end

    subgraph "資料層 (Data)"
        Repositories["儲存庫<br/>Repositories"]
        Models["模型<br/>Models"]
        Migrations["遷移<br/>Migrations"]
    end

    subgraph "基礎設施層 (Infrastructure)"
        Database[(資料庫)]
        Config["設定"]
        Utils["工具"]
    end

    Routes --> Controllers
    Middlewares --> Controllers
    Validators --> Controllers
    Controllers --> Services
    Services --> Repositories
    Repositories --> Models
    Models --> Database

    style Routes fill:#e1f5fe
    style Controllers fill:#fff9c4
    style Services fill:#f3e5f5
    style Database fill:#ffebee
```

### 資料庫架構 (ER Diagram)

目前 migration 會建立 `Users`、`AppointmentServices` 與 `rate_limits` 三張表；三者沒有外鍵關聯。`rate_limits` 由速率限制 middleware 使用。

```mermaid
erDiagram
    Users {
        uuid id PK "主鍵"
        string email UK "電子郵件（唯一）"
        string password "bcrypt 雜湊密碼"
        string name "使用者名稱"
        datetime createdAt "建立時間"
        datetime updatedAt "更新時間"
    }

    AppointmentServices {
        uuid id PK "主鍵"
        string name "服務名稱"
        text description "服務描述"
        integer price "價格（分）"
        integer showTime "服務時間（分鐘）"
        integer order "排序值"
        boolean isRemove "是否軟刪除"
        boolean isPublic "是否公開"
        datetime createdAt "建立時間"
        datetime updatedAt "更新時間"
    }

    rate_limits {
        string key PK "限流鍵值"
        integer points "已使用配額"
        bigint expire "過期時間戳"
        datetime createdAt "建立時間"
        datetime updatedAt "更新時間"
    }
```

### 專案結構

```text
service-booking-api/
├── src/                         # TypeScript 原始碼
│   ├── config/                  # 環境、資料庫與 Swagger 設定
│   ├── controllers/             # 控制器層
│   ├── database/                # 連線、migration、seed 與維護工具
│   │   ├── migrations/          # Sequelize migrations
│   │   └── seeders/             # 開發/測試種子資料
│   ├── middlewares/             # JWT、CORS、錯誤處理、rate limit、reCAPTCHA
│   ├── models/                  # Sequelize models
│   ├── repositories/            # 資料存取層
│   ├── routes/                  # API、admin、booking 與 Swagger routes
│   ├── services/                # 業務邏輯、log、scheduler、reCAPTCHA
│   ├── types/                   # TypeScript 型別定義
│   ├── utils/                   # JWT、密碼等工具
│   ├── validation/              # Joi schemas 與驗證工具
│   ├── __tests__/               # 應用程式整合測試
│   ├── index.ts                 # Koa app 與主要進入點
│   ├── server.ts                # 另一個伺服器啟動進入點（npm run serve）
│   └── tracing.ts               # OpenTelemetry 初始化
├── admin/                       # 管理後台 HTML/CSS/JS
├── public/demo/                 # API demo 頁面
├── docs/                        # API、測試與部署文件
├── jaeger/                      # Jaeger Docker Compose 與整合範例
├── k6/scenarios/                # k6 壓力測試情境
├── payment-service.js           # mock payment service（port 3001）
├── postman.http                 # VS Code REST Client 範例
├── postman.http.collection.json # Postman collection
├── .env.example                 # 環境變數範本
├── jest.config.js               # Jest 設定
├── tsconfig.json                # TypeScript 設定
└── package.json                 # scripts 與依賴設定
```

---

## 📡 API 文檔

### API 端點總覽

```mermaid
flowchart TD
    Root["Service Booking API"]

    Root --> Auth["/auth"]
    Root --> Services["/services"]
    Root --> Booking["/booking"]
    Root --> Admin["/admin"]
    Root --> Docs["/api-docs"]
    Root --> Health["/health"]

    Auth --> Register["POST /register<br/>會員註冊"]
    Auth --> Login["POST /login<br/>會員登入"]

    Services --> List["GET /<br/>公開服務列表"]
    Services --> Detail["GET /:id<br/>公開服務詳情"]
    Services --> Create["POST /<br/>新增服務 🔒"]
    Services --> Update["PUT /:id<br/>更新服務 🔒"]
    Services --> Delete["DELETE /:id<br/>軟刪除服務 🔒"]
    Services --> Restore["PUT /:id/restore<br/>還原服務 🔒"]

    Booking --> BookingCreate["POST /create<br/>建立預約並呼叫支付服務"]
    Booking --> BookingStatus["GET /status/:bookingId<br/>查詢預約狀態"]
    Booking --> BookingCancel["POST /cancel/:bookingId<br/>取消預約並退款"]

    Admin --> AdminLogin["GET/POST /login<br/>管理員登入"]
    Admin --> AdminDashboard["GET /dashboard<br/>管理儀表板 🔒"]
    Admin --> AdminApi["/api/*<br/>系統、日誌、排程、k6 API 🔒"]

    Docs --> SwaggerUI["GET /api-docs<br/>Swagger UI"]
    Docs --> SwaggerJSON["GET /api-docs/json<br/>OpenAPI JSON"]

    Health --> Status["GET /health<br/>健康狀態"]

    style Register fill:#e8f5e9
    style Login fill:#e8f5e9
    style Create fill:#fff3e0
    style Update fill:#fff3e0
    style Delete fill:#ffebee
    style Restore fill:#fff3e0
```

🔒 表示需要 `Authorization: Bearer <JWT>`。`/booking/*` 目前是串接 mock payment service 的示範流程，未套用 JWT 保護。

### JWT 認證流程

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Server
    participant Auth as Auth Service
    participant DB as Database

    Note over C,DB: 註冊流程
    C->>API: POST /auth/register
    API->>API: Rate limit / reCAPTCHA（有提供 token 時）/ Joi 驗證
    API->>Auth: 傳入註冊資料
    Auth->>DB: 檢查 Email 是否存在
    DB-->>Auth: 回傳結果
    Auth->>Auth: 密碼雜湊（bcrypt）
    Auth->>DB: 儲存新用戶
    Auth->>Auth: 生成 JWT Token
    Auth-->>API: 回傳 token + user
    API-->>C: 201 {success, data, timestamp}

    Note over C,DB: 登入流程
    C->>API: POST /auth/login
    API->>API: Rate limit / reCAPTCHA（有提供 token 時）/ Joi 驗證
    API->>Auth: 驗證憑證
    Auth->>DB: 查詢用戶
    DB-->>Auth: 用戶資料
    Auth->>Auth: bcrypt 比對密碼
    Auth->>Auth: 生成 JWT Token
    Auth-->>API: token + user
    API-->>C: 200 {success, data, timestamp}

    Note over C,DB: 存取受保護資源（stateless JWT，無 Session table）
    C->>API: POST /services (Bearer Token)
    API->>API: jwt.verify(token, JWT_SECRET)
    API->>API: 執行業務邏輯
    API-->>C: 201/200 {success, data, timestamp}
```

### API 請求範例

#### 註冊新用戶

```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePass123!",
    "name": "張小明"
  }'
```

**回應範例：**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "user@example.com",
      "name": "張小明",
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

#### 登入

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePass123!"
  }'
```

#### 查詢服務列表

```bash
curl -X GET http://localhost:3000/services
```

**回應範例：**
```json
{
  "success": true,
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "name": "基礎健康檢查",
      "description": "包含基本的身體檢查項目，適合一般健康維護使用",
      "price": 150000,
      "showTime": 60,
      "order": 1,
      "isRemove": false,
      "isPublic": true,
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z"
    }
  ],
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### 錯誤處理

```mermaid
flowchart TD
    Request[HTTP 請求] --> Validation{輸入驗證}

    Validation -->|通過| Auth{認證檢查}
    Validation -->|失敗| Error400[400 Bad Request]

    Auth -->|通過| Business{業務邏輯}
    Auth -->|失敗| Error401[401 Unauthorized]

    Business -->|成功| Success[200 OK]
    Business -->|資源不存在| Error404[404 Not Found]
    Business -->|權限不足| Error403[403 Forbidden]
    Business -->|伺服器錯誤| Error500[500 Server Error]

    Error400 --> ErrorResponse[錯誤回應]
    Error401 --> ErrorResponse
    Error403 --> ErrorResponse
    Error404 --> ErrorResponse
    Error500 --> ErrorResponse

    style Success fill:#c8e6c9
    style Error400 fill:#ffecb3
    style Error401 fill:#ffccbc
    style Error403 fill:#ffccbc
    style Error404 fill:#ffe0b2
    style Error500 fill:#ffcdd2
```

### 錯誤回應格式

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "輸入資料驗證失敗",
    "details": [
      {
        "field": "email",
        "message": "請輸入有效的電子郵件"
      }
    ]
  },
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

---

## 💻 開發指南

### 開發環境設定

```mermaid
flowchart LR
    subgraph "必要工具"
        Node["Node.js 20+"]
        NPM["npm 10+"]
        Git["Git"]
    end

    subgraph "推薦工具"
        VSCode["VS Code"]
        NVM["nvm"]
        Postman["Postman"]
    end

    subgraph "VS Code 擴充套件"
        ESLint_Ext["ESLint"]
        Prettier_Ext["Prettier"]
        TS_Ext["TypeScript"]
    end

    Node --> Project[專案開發]
    NPM --> Project
    Git --> Project
    VSCode --> Project

    ESLint_Ext --> VSCode
    Prettier_Ext --> VSCode
    TS_Ext --> VSCode
```

### 開發指令

| 指令                 | 說明       | 用途                          |
| -------------------- | ---------- | ----------------------------- |
| `npm run dev`        | 開發模式   | 啟動開發伺服器（熱重載）      |
| `npm run build`      | 建置專案   | 編譯 TypeScript 為 JavaScript |
| `npm start`          | 正式環境   | 執行編譯後的程式              |
| `npm test`            | 執行測試       | 運行所有測試案例                    |
| `npm run test:watch`  | 監視測試       | 自動重新執行測試                    |
| `npm run test:coverage` | 覆蓋率報告   | 產生 Jest coverage 報告             |
| `npm run type-check`  | 型別檢查       | 執行 `tsc --noEmit`                 |
| `npm run lint`        | 程式碼檢查     | 檢查程式碼風格                      |
| `npm run lint:fix`    | 自動修正       | 自動修正程式碼問題                  |
| `npm run format`      | 格式化         | 使用 Prettier 格式化                |
| `npm run db:setup`    | 初始化資料庫   | 執行 migration 並載入 seed          |
| `npm run db:verify`   | 驗證資料庫     | 檢查資料庫連線與 schema             |
| `npm run k6:smoke`    | k6 smoke test  | 執行基本冒煙測試（需先安裝 k6）     |

### Git 工作流程

```mermaid
gitGraph
    commit id: "Initial"
    branch develop
    checkout develop
    commit id: "Feature A"
    commit id: "Feature B"
    branch feature/user-auth
    checkout feature/user-auth
    commit id: "Add login"
    commit id: "Add register"
    checkout develop
    merge feature/user-auth
    checkout main
    merge develop tag: "v1.0.0"
    checkout develop
    branch hotfix/bug-fix
    checkout hotfix/bug-fix
    commit id: "Fix bug"
    checkout main
    merge hotfix/bug-fix tag: "v1.0.1"
    checkout develop
    merge hotfix/bug-fix
```

### 程式碼風格規範

#### TypeScript 最佳實踐

```typescript
// ✅ 好的做法
interface UserData {
  id: string;
  email: string;
  name: string;
}

class UserService {
  async createUser(data: UserData): Promise<User> {
    // 實作...
  }
}

// ❌ 避免的做法
class UserService {
  async createUser(data: any): Promise<any> {
    // 沒有型別安全
  }
}
```

#### 錯誤處理

```typescript
// ✅ 好的錯誤處理
try {
  const user = await userService.createUser(data);
  return { success: true, data: user };
} catch (error) {
  logger.error('Failed to create user:', error);
  throw new AppError('USER_CREATE_FAILED', 'Unable to create user');
}

// ❌ 避免的做法
try {
  const user = await userService.createUser(data);
  return user;
} catch (e) {
  console.log(e);
  throw e;
}
```

---

## 🧪 測試策略

### 測試金字塔

```mermaid
flowchart TB
    subgraph "測試金字塔"
        E2E["E2E 測試<br/>5%<br/>端對端測試"]
        Integration["整合測試<br/>25%<br/>API 測試"]
        Unit["單元測試<br/>70%<br/>函數測試"]
    end

    Unit --> Integration
    Integration --> E2E

    style E2E fill:#ffcdd2
    style Integration fill:#fff9c4
    style Unit fill:#c8e6c9
```

### 測試執行流程

```mermaid
flowchart LR
    Start([開始]) --> Lint[程式碼檢查]
    Lint --> Unit[單元測試]
    Unit --> Integration[整合測試]
    Integration --> Coverage{覆蓋率檢查}
    Coverage -->|>80%| Pass[✅ 通過]
    Coverage -->|<80%| Fail[❌ 失敗]

    style Pass fill:#c8e6c9
    style Fail fill:#ffcdd2
```

### 測試指令

```bash
# 執行所有測試
npm test

# 執行工具函式的單元測試
npm test -- src/utils/__tests__

# 執行整合測試
npm test -- --testPathPattern=integration

# 產生覆蓋率報告
npm test -- --coverage

# 監視模式（開發時使用）
npm run test:watch
```

### 測試範例

#### 單元測試

```typescript
// user.service.test.ts
describe('UserService', () => {
  let userService: UserService;

  beforeEach(() => {
    userService = new UserService();
  });

  describe('createUser', () => {
    it('should create a new user with hashed password', async () => {
      const userData = {
        email: 'test@example.com',
        password: 'password123',
        name: 'Test User'
      };

      const user = await userService.createUser(userData);

      expect(user.email).toBe(userData.email);
      expect(user.password).not.toBe(userData.password); // 密碼已加密
    });

    it('should throw error if email already exists', async () => {
      const userData = {
        email: 'existing@example.com',
        password: 'password123',
        name: 'Test User'
      };

      await expect(userService.createUser(userData))
        .rejects.toThrow('Email already registered');
    });
  });
});
```

#### 整合測試

```typescript
// auth.integration.test.ts
describe('Auth API', () => {
  describe('POST /auth/register', () => {
    it('should register a new user', async () => {
      const response = await request(app)
        .post('/auth/register')
        .send({
          email: 'newuser@example.com',
          password: 'SecurePass123!',
          name: 'New User'
        });

      expect(response.status).toBe(201);
      expect(response.body.success).toBe(true);
      expect(response.body.data).toHaveProperty('token');
      expect(response.body.data).toHaveProperty('user');
    });
  });
});
```

---

## 🔄 CI/CD 流程

> **現況說明**：此 repository 目前沒有 `.github/workflows/` 設定；本節是導入 CI/CD 時可參考的流程與範例，不代表目前已啟用自動化 pipeline。

### CI/CD Pipeline

```mermaid
flowchart LR
    subgraph "開發階段"
        Dev[本地開發]
        Commit[Git Commit]
        Push[Git Push]
    end

    subgraph "CI Pipeline"
        Trigger[觸發 CI]
        Install[安裝依賴]
        Lint[程式碼檢查]
        Test[執行測試]
        Build[建置專案]
        Security[安全掃描]
    end

    subgraph "CD Pipeline"
        Docker[建置映像]
        Registry[推送映像]
        Deploy[部署]
        Health[健康檢查]
    end

    Dev --> Commit --> Push
    Push --> Trigger
    Trigger --> Install
    Install --> Lint
    Lint --> Test
    Test --> Build
    Build --> Security
    Security --> Docker
    Docker --> Registry
    Registry --> Deploy
    Deploy --> Health

    style Dev fill:#e3f2fd
    style Test fill:#fff9c4
    style Deploy fill:#c8e6c9
```

### GitHub Actions 設定

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test -- --coverage
        env:
          NODE_ENV: test
          DATABASE_STORAGE: ':memory:'

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage/coverage-final.json

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/service-booking-api:latest
            ${{ secrets.DOCKER_USERNAME }}/service-booking-api:${{ github.sha }}
```

### 環境管理

```mermaid
flowchart TD
    subgraph "Development"
        Dev_DB[(SQLite Dev)]
        Dev_API[API Dev]
        Dev_Test[測試環境]
    end

    subgraph "Staging"
        Stg_DB[(SQLite Staging)]
        Stg_API[API Staging]
        Stg_Test[UAT 測試]
    end

    subgraph "Production"
        Prod_DB[(SQLite Prod)]
        Prod_API[API Prod]
        Prod_Monitor[監控]
    end

    Dev_API --> Stg_API
    Stg_API --> Prod_API

    style Development fill:#e3f2fd
    style Staging fill:#fff9c4
    style Production fill:#c8e6c9
```

---

## 🐳 Docker 容器化

> **現況說明**：此 repository 目前未內建根目錄的 `Dockerfile` 或 `docker-compose.yml`；本節是容器化部署參考範例。實際隨 repo 提供的 compose 檔是 [`jaeger/docker-compose-v2.yml`](jaeger/docker-compose-v2.yml)，用於啟動 Jaeger。

### Docker 架構

```mermaid
flowchart TB
    subgraph "Docker Compose Stack"
        subgraph "應用程式容器"
            API[Node.js API<br/>Port: 3000]
            SQLite[(SQLite DB)]
        end

        subgraph "監控容器"
            Jaeger[Jaeger<br/>Port: 16686]
        end

        subgraph "網路"
            Network[app-network]
        end

        subgraph "儲存卷"
            Volume1[sqlite-data]
            Volume2[logs]
        end
    end

    API --> SQLite
    API --> Jaeger
    API --> Network
    SQLite --> Volume1
    API --> Volume2

    External[外部存取] --> API
    External --> Jaeger
```

### Dockerfile

```dockerfile
# Multi-stage build for production
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source code
COPY . .

# Build TypeScript
RUN npm run build

# Production stage
FROM node:20-alpine

WORKDIR /app

# Copy built application
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./

# Create data directory
RUN mkdir -p /app/data

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"

# Expose port
EXPOSE 3000

# Start application
CMD ["node", "dist/index.js"]
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build: .
    container_name: service-booking-api
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_STORAGE=/app/data/database.sqlite
      - RATE_LIMIT_DB_PATH=/app/data/ratelimit.sqlite
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://jaeger:4318/v1/traces
    volumes:
      - sqlite-data:/app/data
      - ./logs:/app/logs
    depends_on:
      - jaeger
    networks:
      - app-network
    restart: unless-stopped

  jaeger:
    image: jaegertracing/all-in-one:latest
    container_name: jaeger
    ports:
      - "16686:16686"
      - "14268:14268"
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  sqlite-data:
  logs:
```

### Docker 指令

```bash
# 建置映像
docker build -t service-booking-api .

# 執行容器
docker run -p 3000:3000 service-booking-api

# 使用 Docker Compose
docker compose up -d

# 查看日誌
docker compose logs -f api

# 停止服務
docker compose down
```

---

## 📊 監控與維運

### 監控架構

```mermaid
flowchart TB
    subgraph "應用程式"
        API[API Server]
        Metrics[指標收集]
        Logs[日誌輸出]
        Traces[追蹤資料]
    end

    subgraph "收集層"
        Winston[Winston Logger]
        Jaeger_Agent[Jaeger Agent]
        Health_Check[健康檢查]
    end

    subgraph "儲存層"
        LogFiles[日誌檔案]
        JaegerDB[(Jaeger Storage)]
        MetricsDB[(指標儲存)]
    end

    subgraph "視覺化"
        Jaeger_UI[Jaeger UI<br/>localhost:16686]
        LogViewer[日誌檢視器]
        Dashboard[監控儀表板]
    end

    API --> Metrics
    API --> Logs
    API --> Traces

    Logs --> Winston
    Traces --> Jaeger_Agent
    Metrics --> Health_Check

    Winston --> LogFiles
    Jaeger_Agent --> JaegerDB
    Health_Check --> MetricsDB

    LogFiles --> LogViewer
    JaegerDB --> Jaeger_UI
    MetricsDB --> Dashboard
```

### 健康檢查端點

```bash
# 健康狀態
curl -fsS http://localhost:3000/health
```

實際回應格式：

```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "timestamp": "2024-01-01T00:00:00.000Z",
    "environment": "development",
    "version": "1.0.0"
  },
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### Jaeger 分散式追蹤

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Service
    participant Repository
    participant Database
    participant Jaeger

    Client->>API: HTTP Request
    API->>Jaeger: Start Span "HTTP Request"
    API->>Service: Call Service Method
    Service->>Jaeger: Start Span "Business Logic"
    Service->>Repository: Query Data
    Repository->>Jaeger: Start Span "Database Query"
    Repository->>Database: SQL Query
    Database-->>Repository: Result
    Repository->>Jaeger: End Span
    Repository-->>Service: Data
    Service->>Jaeger: End Span
    Service-->>API: Response
    API->>Jaeger: End Span
    API-->>Client: HTTP Response
```

### 日誌管理

```typescript
// 結構化日誌範例（LoggerService 使用 Winston）
logger.info('User login successful', {
  userId: user.id,
  email: user.email,
  ip: ctx.ip,
});

logger.error('Database connection failed', {
  error: error.message,
  stack: error.stack,
  retryCount: 3,
});
```

---

## 🎓 學習路線圖

### 技術學習路徑

```mermaid
journey
    title 從初學者到專家的學習路徑

    section 基礎階段
      學習 JavaScript: 5: 初學者
      學習 Node.js: 4: 初學者
      了解 HTTP/REST: 4: 初學者

    section 進階階段
      學習 TypeScript: 3: 學習者
      掌握 Koa 框架: 3: 學習者
      理解資料庫: 3: 學習者

    section 實戰階段
      實作 CRUD API: 4: 開發者
      加入認證機制: 4: 開發者
      編寫測試: 3: 開發者

    section 專業階段
      效能優化: 3: 專家
      微服務架構: 2: 專家
      DevOps 實踐: 2: 專家
```

### 推薦學習資源

```mermaid
mindmap
  root((學習資源))
    線上課程
      Udemy
      Coursera
      YouTube
    官方文檔
      Node.js Docs
      TypeScript Handbook
      Koa Guide
    實戰專案
      GitHub
      開源貢獻
      個人專案
    社群資源
      Stack Overflow
      Reddit
      Discord
    書籍推薦
      Node.js 設計模式
      TypeScript 程式設計
      Web API 設計
```

### 技能樹

| 階段   | 技能       | 學習時間 | 重要性 |
| ------ | ---------- | -------- | ------ |
| 🌱 基礎 | JavaScript | 1-2 個月 | ⭐⭐⭐⭐⭐  |
| 🌱 基礎 | Node.js    | 2-3 週   | ⭐⭐⭐⭐⭐  |
| 🌱 基礎 | Git        | 1 週     | ⭐⭐⭐⭐⭐  |
| 🌿 進階 | TypeScript | 2-3 週   | ⭐⭐⭐⭐   |
| 🌿 進階 | SQL/SQLite | 2 週     | ⭐⭐⭐⭐   |
| 🌿 進階 | REST API   | 1-2 週   | ⭐⭐⭐⭐   |
| 🌳 專業 | 測試       | 2-3 週   | ⭐⭐⭐    |
| 🌳 專業 | Docker     | 1-2 週   | ⭐⭐⭐    |
| 🌳 專業 | CI/CD      | 1-2 週   | ⭐⭐⭐    |

---

## ❓ 常見問題

### 問題診斷流程

```mermaid
flowchart TD
    Start[遇到問題] --> CheckLogs{查看錯誤日誌}

    CheckLogs -->|資料庫錯誤| DBIssue[檢查資料庫連線]
    CheckLogs -->|認證錯誤| AuthIssue[檢查 JWT 設定]
    CheckLogs -->|依賴錯誤| DepIssue[重新安裝依賴]
    CheckLogs -->|環境錯誤| EnvIssue[檢查環境變數]

    DBIssue --> RunMigration[執行 migration]
    AuthIssue --> CheckSecret[確認 JWT_SECRET]
    DepIssue --> NpmInstall[npm install]
    EnvIssue --> CheckEnv[檢查 .env 檔案]

    RunMigration --> Solved[✅ 問題解決]
    CheckSecret --> Solved
    NpmInstall --> Solved
    CheckEnv --> Solved

    style Start fill:#ffebee
    style Solved fill:#c8e6c9
```

### 常見錯誤與解決方案

<details>
<summary>🔴 錯誤：Cannot find module</summary>

**原因：** 缺少依賴套件

**解決方案：**
```bash
# 刪除 node_modules（保留 package-lock.json）
rm -rf node_modules

# 依 lockfile 重新安裝
npm ci
```
</details>

<details>
<summary>🔴 錯誤：Database connection failed</summary>

**原因：** 資料庫未初始化

**解決方案：**
```bash
# 執行遷移
npm run migrate

# 確認資料庫檔案存在
ls -la database.sqlite
```
</details>

<details>
<summary>啟動時找不到 JWT_SECRET</summary>

確認專案根目錄有 `.env`，且 `JWT_SECRET` 已填入隨機產生的值。修改後重新啟動服務。請保留既有的本機設定檔。

</details>

<details>
<summary>🔴 錯誤：Port 3000 is already in use</summary>

**原因：** 埠號已被佔用

**解決方案：**
```bash
# 找出佔用埠號的程序
lsof -i :3000

# 另選未佔用的連接埠，保留 3001 給模擬付款服務
PORT=3002 npm run dev
```
</details>

---

## 🤝 貢獻指南

### 貢獻流程

```mermaid
flowchart LR
    Fork[Fork 專案] --> Clone[Clone 到本地]
    Clone --> Branch[建立分支]
    Branch --> Code[撰寫程式碼]
    Code --> Test[執行測試]
    Test --> Commit[提交變更]
    Commit --> Push[推送分支]
    Push --> PR[建立 Pull Request]
    PR --> Review[程式碼審查]
    Review --> Merge[合併到主分支]

    style Fork fill:#e3f2fd
    style Test fill:#fff9c4
    style Merge fill:#c8e6c9
```

### 提交規範

```bash
# 提交訊息格式
<type>(<scope>): <subject>

# 範例
feat(auth): add refresh token functionality
fix(service): resolve null pointer exception
docs(readme): update installation guide
test(user): add unit tests for user service
```

**Type 類型：**
- `feat`: 新功能
- `fix`: 修復錯誤
- `docs`: 文檔更新
- `style`: 程式碼風格調整
- `refactor`: 重構
- `test`: 測試相關
- `chore`: 其他變更

### 程式碼審查標準

```mermaid
flowchart TD
    PR[Pull Request] --> Checks{自動檢查}

    Checks --> Lint[程式碼風格]
    Checks --> Test[測試通過]
    Checks --> Coverage[覆蓋率]
    Checks --> Build[建置成功]

    Lint -->|✅| Review[人工審查]
    Test -->|✅| Review
    Coverage -->|>80%| Review
    Build -->|✅| Review

    Review --> Feedback{審查結果}
    Feedback -->|需修改| Revise[修改程式碼]
    Feedback -->|通過| Approve[批准合併]

    Revise --> Checks
    Approve --> Merge[合併到主分支]

    style Merge fill:#c8e6c9
```

---

## 📚 相關資源

### 技術文檔
- [Node.js 官方文檔](https://nodejs.org/docs)
- [TypeScript 手冊](https://www.typescriptlang.org/docs)
- [Koa 官方指南](https://koajs.com)
- [Sequelize 文檔](https://sequelize.org)
- [JWT 介紹](https://jwt.io)

### 學習資源
- [MDN Web Docs](https://developer.mozilla.org)
- [JavaScript Info](https://javascript.info)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

### 社群支援
- [Stack Overflow](https://stackoverflow.com)
- [GitHub Issues](https://github.com/tboydar/service-booking-api/issues)
- [Reddit r/node](https://reddit.com/r/node)

---

## 📄 授權

本專案在 [`package.json`](package.json) 中標示為 MIT License；目前 repository 尚未隨附 `LICENSE` 檔案

---

## 🙏 致謝

感謝所有貢獻者和開源社群的支持！

---

[回到頂部](#service-booking-api)
