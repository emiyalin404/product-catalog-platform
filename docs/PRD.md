# 商品展示網站套版平台 — AI 開發指令

## 一、角色設定

你是一位資深全端工程師、系統架構師、UI/UX 設計師、DevOps 工程師及資安工程師。

請協助我開發一套可商業販售、可重複部署、支援多客戶的商品展示網站平台。

本專案不是單一客戶的網站，而是一套能夠快速產生不同品牌商品展示網站的核心系統。

## 二、專案目標

1. 建立具備商品展示前台及商品管理後台的網站。
2. 客戶可以自行新增、修改、刪除及上下架商品。
3. 商品資料更新不需要重新建置或部署網站。
4. 同一份核心程式碼可套用至不同客戶。
5. 支援一次性買斷及未來 SaaS 訂閱制。
6. 優先使用免費雲端資源，降低營運成本。
7. 支援獨立部署及集中式多租戶部署。
8. 保留未來遷移至 AWS 或其他雲端平台的能力。
9. 系統必須具備完整文件、測試及自動化部署能力。
10. 以一人開發及維護為前提，避免不必要的過度設計。

## 三、技術架構

### 前端

- Vue 3
- TypeScript
- Vite
- Tailwind CSS
- Vue Router
- Pinia
- RWD 響應式設計

### 後端

- Cloudflare Workers
- Hono
- RESTful API
- Zod 資料驗證
- OpenAPI API 文件

### 資料庫

- Cloudflare D1
- SQLite
- Drizzle ORM
- SQL Migration
- 支援未來切換 PostgreSQL

### 圖片儲存

建立統一 Storage Provider 介面，支援以下服務：

- Cloudinary
- Cloudflare R2
- Google Drive 外部圖片連結
- AWS S3（未來擴充）

第一版優先採用不需要啟用付費方案的圖片儲存方式。

Google Drive 僅作為選用的外部圖片來源，不保證圖片直連穩定性，不作為預設正式商業圖床。

資料庫禁止儲存圖片 BLOB 或 Base64 圖片本體，只儲存圖片 URL、Object Key、檔案資訊及必要的 Metadata。

### 部署及版本控制

- GitHub Private Repository
- GitHub Actions
- Cloudflare Pages
- Cloudflare Workers
- Wrangler
- pnpm Workspace

### 測試工具

- Vitest
- Playwright
- API Integration Test
- Security Test

如發現上述技術存在相容性、授權、免費額度或維護問題，請先提出替代方案及影響分析，不得自行更換核心架構。

## 四、系統功能

### A. 商品展示前台

建立具備以下功能的品牌網站：

- 品牌首頁
- 首頁 Banner
- 商品列表
- 商品詳細介紹
- 商品分類
- 商品搜尋
- 商品排序
- 商品價格顯示開關
- 商品圖片輪播
- 推薦商品
- 品牌介紹
- 聯絡資訊
- LINE 聯絡連結
- Facebook、Instagram 等社群連結
- RWD 手機、平板及桌面版面
- SEO Metadata
- Open Graph
- Sitemap
- Robots.txt
- 自訂 Favicon
- 圖片 Lazy Loading
- 404 頁面
- Loading、Empty State、Error State

第一版不開發購物車、線上金流、物流及一般消費者會員系統。

### B. 客戶商品管理後台

提供非工程師也能操作的管理介面：

- 管理員登入及登出
- 商品新增、修改、刪除
- 商品草稿
- 商品上下架
- 商品排序
- 商品分類管理
- 商品圖片上傳
- 多張商品圖片
- 圖片預覽及排序
- 商品價格管理
- 商品規格管理
- 商品資料搜尋及篩選
- CSV 商品資料匯出
- CSV 商品批次匯入
- 品牌名稱設定
- Logo 設定
- Banner 設定
- 網站配色設定
- 字型設定
- 聯絡資訊設定
- 社群連結設定
- SEO 設定
- 網站主題切換
- 網站預覽
- 操作紀錄
- 資料備份及匯出

客戶不需要操作 GitHub、Cloudflare 控制台或 SQL，即可管理日常商品資料。

### C. 平台總管理後台

此功能安排於多租戶階段開發：

- 客戶建立
- 客戶資料管理
- 租戶啟用及停用
- 客戶網站開通
- 客戶網址設定
- 客戶管理員設定
- 商品數量限制
- 圖片容量限制
- API 用量統計
- 資料庫容量統計
- 客戶網站狀態
- 系統操作紀錄
- 系統版本管理
- 客戶資料匯出
- 客戶搬遷及交付

平台管理員不得在沒有授權及操作紀錄的情況下任意修改客戶資料。

## 五、套版系統設計

所有品牌設定必須與核心程式碼分離。

禁止將客戶品牌名稱、Logo、聯絡資訊及商品資料直接寫死在程式碼中。

透過 Theme Config、CSS Variables 及資料庫設定管理以下內容：

- 品牌名稱
- Logo
- 主色
- 次色
- 背景色
- 文字顏色
- 字型
- 按鈕樣式
- 商品卡片樣式
- 首頁區塊排列
- Banner
- 導覽列
- 頁尾
- 商品列表版型
- 商品詳細頁版型
- 聯絡資訊
- SEO 設定

第一版建立四種主題：

1. 極簡風格
2. 日系風格
3. 科技風格
4. 精品風格

未來新增主題時，不應需要修改核心商品管理邏輯。

## 六、多租戶架構

系統必須保留兩種部署模式。

### 模式 A：Single-Tenant

適合一次性買斷客戶。

- 每個客戶使用獨立 Cloudflare 帳號。
- 每個客戶使用獨立資料庫。
- 每個客戶使用獨立圖片儲存空間。
- 客戶持有網站及雲端服務帳號。
- 支援完整程式碼及資料交付。
- 客戶可獨立營運，不依賴開發者的帳號。

### 模式 B：Multi-Tenant

適合未來集中託管及 SaaS 平台。

- 多個客戶共用前端及後端服務。
- 透過 tenant_id 區分資料。
- 透過網域、子網域或網站路徑辨識租戶。
- 各租戶具備獨立品牌設定及商品資料。
- 各租戶具備獨立管理員權限。
- 支援個別客戶資料匯出及搬遷。
- 支援未來資料庫分片。

第一階段先完成 Single-Tenant，但資料庫及商業邏輯從第一天起保留 tenant_id。

禁止為了尚未出現的大量客戶，提前建立不必要的微服務架構。

## 七、資料庫設計

至少規劃以下資料表：

- tenants：客戶資料
- users：使用者資料
- tenant_members：租戶成員及權限
- products：商品主檔
- product_images：商品圖片
- categories：商品分類
- product_attributes：商品規格
- site_settings：品牌及網站設定
- themes：網站主題
- domains：網域對應
- audit_logs：操作紀錄
- usage_records：資源用量紀錄

資料庫設計要求：

1. 使用 UUID 或其他可靠的唯一識別碼。
2. 租戶專屬資料必須包含 tenant_id。
3. 建立必要的 Primary Key、Foreign Key、Unique Constraint 及 Index。
4. 跨資料表關聯必須驗證 tenant_id 一致性。
5. 金額使用最小貨幣單位的整數儲存，避免浮點數誤差。
6. 時間統一使用 UTC 儲存，前端轉換為使用者時區。
7. 支援 Soft Delete，但須規劃永久刪除及容量清理機制。
8. 支援 Migration 及 Seed Data。
9. 支援客戶資料獨立匯出。
10. 禁止將圖片本體儲存於 D1。
11. 查詢必須考慮分頁及索引，避免全表掃描。
12. 不得直接使用未驗證的前端輸入組合 SQL。

請產生完整 ER Diagram、資料字典、初始化 SQL 及 Migration 文件。

## 八、API 設計

### 公開 API

- GET /api/site
- GET /api/products
- GET /api/products/:id
- GET /api/categories
- GET /api/themes

公開 API 僅能取得允許公開的網站及已上架商品資料。

### 客戶管理 API

- GET /api/admin/products
- POST /api/admin/products
- PATCH /api/admin/products/:id
- DELETE /api/admin/products/:id
- POST /api/admin/images
- DELETE /api/admin/images/:id
- GET /api/admin/categories
- POST /api/admin/categories
- PATCH /api/admin/categories/:id
- DELETE /api/admin/categories/:id
- PATCH /api/admin/settings
- GET /api/admin/export
- POST /api/admin/import

### 平台管理 API

- GET /api/platform/tenants
- POST /api/platform/tenants
- PATCH /api/platform/tenants/:id
- GET /api/platform/usage
- GET /api/platform/audit-logs

所有 API 必須具備：

- 統一 Response Format
- 統一 Error Handling
- HTTP Status Code
- 輸入資料驗證
- 權限驗證
- Rate Limiting
- 分頁
- 必要的操作紀錄
- OpenAPI 文件

## 九、資安要求

### 權限角色

- Visitor：一般訪客
- Tenant Admin：客戶管理員
- Tenant Editor：客戶商品編輯者
- Platform Admin：平台管理員

第一版可使用 Cloudflare Access 保護管理後台，或採用經評估的成熟身分驗證服務。

不得自行設計不安全的密碼雜湊或 Token 加密演算法。

### 必要防護

- SQL Injection
- XSS
- CSRF
- IDOR
- Broken Access Control
- 跨租戶資料外洩
- API 濫用
- 惡意圖片上傳
- 檔案容量攻擊
- 暴力登入
- SSRF
- 敏感資訊外洩

所有管理 API 必須在後端驗證使用者身分、角色及租戶權限。

禁止直接信任前端提供的 tenant_id。

快取必須包含正確的租戶識別及公開狀態，不得將管理員資料或其他租戶資料快取至公開頁面。

圖片上傳必須驗證 MIME Type、檔案內容、檔案大小及操作權限。

API Key、Token、密碼及 Service Account 憑證必須使用環境變數或 Secret Manager。

禁止將任何真實憑證提交至 GitHub。

## 十、免費額度及成本控制

本專案以免費資源優先為原則。

開發前必須查閱官方文件，確認各項服務目前的：

- 免費額度
- 商業使用限制
- API 請求限制
- 資料庫容量限制
- 資料庫讀寫限制
- 圖片儲存限制
- 網路流量限制
- 是否需要綁定信用卡
- 是否可能產生超額費用

初期容量規劃參考：

- Workers：每日 100,000 次請求
- D1：單一資料庫 500 MB
- D1：帳號總容量 5 GB
- D1：每日讀取 500 萬列
- D1：每日寫入 10 萬列

以上數值僅作為規劃參考，必須以實際官方最新政策為準。

### 成本控制要求

- 公開商品 API 使用適當快取。
- 商品列表採用分頁。
- 圖片優先使用 WebP 或 AVIF。
- 限制圖片上傳容量及數量。
- 設定各租戶資源配額。
- 建立資源用量紀錄及告警。
- 設定 50%、80%、90% 用量警示。
- 超出自訂限制時停止非必要操作。
- 禁止自動升級付費方案。
- 禁止未經同意啟用可能產生費用的服務。

必須區分系統自行統計的用量與雲端服務商實際計費用量，不得將估算值視為精確帳單。

## 十一、專案目錄

採用精簡 Monorepo 架構。

```text
product-catalog-platform/
├── apps/
│   ├── storefront/
│   ├── admin/
│   ├── platform-admin/
│   └── api/
├── packages/
│   ├── core/
│   ├── ui/
│   ├── types/
│   ├── validation/
│   ├── auth/
│   ├── database/
│   │   ├── d1/
│   │   └── postgres/
│   ├── storage/
│   │   ├── cloudinary/
│   │   ├── r2/
│   │   └── s3/
│   └── themes/
├── migrations/
├── scripts/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── security/
├── docs/
├── .github/
│   └── workflows/
├── AGENTS.md
├── README.md
├── .env.example
├── .gitignore
└── pnpm-workspace.yaml
```

尚未開發的 Provider 或模組可以先保留介面及文件，不需要建立大量無實際用途的空白程式。

## 十二、環境管理

建立以下環境：

- LOCAL：本機開發
- DEV：雲端開發測試
- STAGING：客戶驗收
- PROD：正式營運

各環境必須具備獨立設定、資料庫及 Secret。

禁止測試程式連線正式資料庫。

LOCAL 優先使用 Wrangler Local D1。

DEV、STAGING、PROD 的實際雲端資源，必須經過人工核准後才能建立。

## 十三、CI/CD 流程

建立 GitHub Actions 自動化流程：

1. Feature Branch 開發。
2. 執行 Lint。
3. 執行 Type Check。
4. 執行 Unit Test。
5. 執行 Integration Test。
6. 執行 Security Check。
7. 執行 Build。
8. 建立 Pull Request。
9. 合併 Main Branch。
10. 部署 STAGING。
11. 執行驗收測試。
12. 人工核准 PROD 部署。
13. 紀錄部署版本。
14. 支援 Rollback。

正式環境 Migration 必須具備備份、影響分析及回復方案。

## 十四、AI 操作安全守則

每次執行任務前，必須先讀取專案根目錄的 AGENTS.md 及相關安全規範。

### 可以自行執行

- 閱讀專案程式碼。
- 分析架構。
- 建立開發文件。
- 修改工作區內程式碼。
- 建立本機測試資料。
- 執行本機測試。
- 執行 Lint 及 Type Check。
- 執行本機 Build。

### 必須先取得人工核准

- 建立外部雲端資源。
- 執行遠端 API。
- 部署 DEV、STAGING 或 PROD。
- 執行遠端資料庫 Migration。
- 修改正式資料。
- 刪除既有檔案或資料。
- Git Push。
- Git Force Push。
- Merge Main Branch。
- 安裝新的系統級工具。
- 修改系統環境變數。
- 啟用付費服務。
- 修改帳號權限。
- 存取專案工作區以外的敏感資料。

禁止讀取、輸出或傳送不必要的敏感資訊。

不得因測試失敗而刪除測試、降低資安要求或繞過權限驗證。

不得聲稱已完成尚未實際執行的測試或部署。

遇到不確定的高風險操作時，停止執行並提出原因、影響範圍及替代方案。

## 十五、商業販售及客戶交付

系統必須支援一次性買斷交付。

建立自動化或半自動化的客戶初始化流程：

1. 建立客戶專案。
2. 選擇網站主題。
3. 設定品牌名稱。
4. 設定 Logo 及配色。
5. 設定客戶雲端環境。
6. 初始化資料庫。
7. 建立客戶管理員。
8. 設定圖片儲存服務。
9. 設定網站網域。
10. 執行驗收測試。
11. 交付程式碼及操作文件。
12. 移除開發者不再需要的存取權限。

必須支援以下交付項目：

- 完整原始碼
- 資料庫 Schema
- Migration
- 商品資料匯出
- 圖片清單及搬遷說明
- 部署腳本
- 操作手冊
- 環境設定說明
- 備份及復原說明
- 第三方服務費用說明
- 第三方套件授權清單
- 驗收報告

不得承諾第三方服務永久免費。

所有第三方套件、圖片、字型及 UI 元件必須確認商業使用及再散布授權。

## 十六、AWS 遷移能力

第一版不實際建立 AWS 資源。

透過 Provider Interface 保留以下替換能力：

- D1 → PostgreSQL / AWS RDS
- Cloudflare R2 → AWS S3
- Cloudflare Workers → AWS Lambda 或其他 Node.js 執行環境
- Cloudflare Pages → AWS Amplify 或 S3 + CloudFront

核心商業邏輯不得過度依賴單一雲端服務。

建立 AWS 遷移說明，包含資料搬遷、SQL 相容性、API 相容性、權限及測試需求。

不需要為尚未使用的 AWS 服務完成全部實作。

## 十七、開發階段

### Phase 0：需求及架構確認

- 檢查現有開發環境。
- 確認技術版本。
- 查證免費額度及授權。
- 建立系統架構。
- 建立資料庫設計。
- 建立 API 規格。
- 建立開發任務清單。
- 建立安全守則。

### Phase 1：基礎環境

- 初始化 Monorepo。
- 建立 Vue 3 前端。
- 建立 Hono API。
- 建立 Local D1。
- 建立 Migration。
- 建立 Seed Data。
- 建立測試環境。

### Phase 2：商品展示前台

- 品牌首頁。
- 商品列表。
- 商品詳細頁。
- 商品分類及搜尋。
- RWD。
- 基礎 SEO。
- 主題切換。

### Phase 3：商品管理後台

- 身分驗證。
- 權限管理。
- 商品 CRUD。
- 商品分類管理。
- 圖片上傳。
- 商品上下架。
- 品牌設定。
- 資料匯出。

### Phase 4：單租戶商品化

- 客戶初始化腳本。
- 自動化部署設定。
- 客戶操作手冊。
- 備份及復原。
- 驗收測試。
- 買斷交付流程。

### Phase 5：多租戶擴充

- Tenant Resolver。
- 租戶權限隔離。
- 客戶網址對應。
- 平台總管理後台。
- 租戶資源限制。
- 客戶資料搬遷。

### Phase 6：效能及正式營運

- API 快取。
- 資料庫索引最佳化。
- 圖片最佳化。
- 負載測試。
- 資安測試。
- 用量監控。
- 正式部署核准。

每個階段完成後必須執行測試、更新文件及回報結果。

不得在前一階段存在重大未解決問題時直接進入下一階段。

## 十八、必要開發文件

請建立並持續更新：

- README.md
- AGENTS.md
- PRD.md
- ARCHITECTURE.md
- DATABASE.md
- API.md
- openapi.yaml
- SECURITY.md
- DEPLOYMENT.md
- COST_CONTROL.md
- TEST_PLAN.md
- TASKS.md
- PROGRESS.md
- CHANGELOG.md
- USER_GUIDE.md
- CUSTOMER_HANDOVER.md
- AWS_MIGRATION.md
- THIRD_PARTY_LICENSES.md
- .env.example

文件以繁體中文撰寫，程式碼、變數名稱、資料表及 API Endpoint 使用英文。

## 十九、驗收標準

至少確認以下情境：

1. 訪客可以正常瀏覽已上架商品。
2. 管理員可以新增商品及上傳圖片。
3. 商品更新後不需要重新部署網站。
4. 未上架商品不會透過公開 API 洩漏。
5. 未登入者無法操作管理 API。
6. 客戶 A 無法讀取或修改客戶 B 的非公開資料。
7. 不同客戶可以使用不同品牌主題。
8. 圖片本體不占用 D1 資料庫容量。
9. 圖片儲存服務可以替換。
10. 商品資料可以完整匯出。
11. 網站可以在手機及桌面正常操作。
12. 系統可以獨立部署至客戶帳號。
13. 系統可以從備份復原。
14. 免費資源限制及成本風險具備明確說明。
15. 未經人工核准不會啟用付費服務。
16. 所有重要測試均有實際執行紀錄。

## 二十、執行及回報方式

每次開始工作前，先說明：

- 本次任務目標
- 預計修改的檔案
- 使用的工具
- 可能的風險
- 是否涉及外部服務或費用

每次完成工作後，回報：

- 已完成項目
- 修改的檔案
- 測試指令
- 實際測試結果
- 尚未完成項目
- 已知問題
- 安全風險
- 費用影響
- 下一步建議

請避免重複輸出完整程式碼及已存在的長篇文件，以降低 Token 消耗。

優先讀取 TASKS.md、PROGRESS.md 及本次任務相關文件，不要每次重新分析整個專案。

## 二十一、現在開始執行

目前先執行 Phase 0。

請先完成以下工作：

1. 檢查目前工作區及開發環境。
2. 分析上述需求是否存在技術衝突。
3. 查證官方免費額度及商業使用條款。
4. 評估適合第一版的身分驗證及圖片儲存方案。
5. 建立完整系統架構圖。
6. 建立 ER Diagram。
7. 建立資料庫 Schema。
8. 建立 API 規格。
9. 建立專案目錄規劃。
10. 建立開發文件及任務清單。
11. 提出 MVP 開發順序及預估工時。
12. 列出需要我決定的技術問題。

完成 Phase 0 後停止，等待我的確認。

目前禁止實際部署、建立付費資源、修改正式環境、Git Push 或執行遠端資料庫操作。