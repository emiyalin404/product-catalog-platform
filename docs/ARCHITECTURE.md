# 系統架構

Phase 0 草案。標示「待決定」的項目見 [TASKS.md](TASKS.md#需要你決定的問題),費用依據見 [COST_CONTROL.md](COST_CONTROL.md)。

## 架構圖

```mermaid
flowchart LR
    V[訪客] --> W
    A[客戶管理員] --> L[登入驗證<br/>待決定] --> W
    subgraph CF[客戶的 Cloudflare 帳號]
        W[Worker<br/>Hono API] --> C[快取]
        W --> D[(D1)]
        S[靜態檔案<br/>前台與後台 Vue]
    end
    V --> S
    A --> S
    W -->|驗證後上傳| I[圖片儲存<br/>Cloudinary]
    V -->|直接讀取圖片| I
```

單租戶時,每個客戶在自己的 Cloudflare 與 Cloudinary 帳號中部署一套。多租戶共用同一套程式,差別只在租戶如何辨識。

## 請求流程

1. **辨識租戶:** 公開請求依網域與路徑查 `domains`;管理請求再以登入身分查 `tenant_members`。不接受前端傳來的 `tenant_id`。
2. **驗證權限:** 後端檢查權杖、角色與租戶。查不到的資料和其他租戶的資料都回 404。
3. **存取資料:** 所有查詢都經過資料存取層,函式必須傳入租戶,避免漏加條件。
4. **記錄操作:** 管理端的寫入與 `audit_logs` 在同一個 batch 完成。

## 模組與目錄

沿用 PRD 第十一節的 Monorepo,只建立目前階段需要的目錄:

| 路徑 | 用途 | 建立時機 |
|---|---|---|
| `apps/api` | Hono API,同時提供靜態檔案 | Phase 1 |
| `apps/storefront` | 商品展示前台 | Phase 1 |
| `apps/admin` | 商品管理後台 | Phase 3 |
| `apps/platform-admin` | 平台總管理後台 | Phase 5 |
| `packages/database` | Drizzle schema 與資料存取層 | Phase 1 |
| `packages/validation` | Zod 驗證與共用型別 | Phase 1 |
| `packages/themes` | 主題設定與 CSS Variables | Phase 2 |
| `packages/storage` | 圖片儲存介面與 Cloudinary 實作 | Phase 3 |
| `migrations/`、`tests/` | Migration 與跨模組測試 | Phase 1 |

PRD 列出的 `core`、`ui`、`types`、`auth` 等到有第二個使用者時再拆出。PostgreSQL、R2、S3 只保留介面,不建立空的實作。

## 需求衝突與處理

| # | 衝突 | 影響 | 處理方式 |
|---|---|---|---|
| 1 | PRD 指定 Cloudflare Pages,但官方建議新的全端專案使用 Workers | 用 Pages 需要維護兩種部署方式 | 建議改用 Workers 靜態檔案,**待決定** |
| 2 | Vue SPA 的內容由瀏覽器產生,社群平台通常讀不到各商品的 Open Graph | 分享商品連結時沒有正確的標題與圖片 | Worker 在回傳商品頁 HTML 時填入 Metadata,不引入 SSR 框架 |
| 3 | 免費版 Worker 每次請求只有 10 ms CPU | 圖片上傳、CSV 匯入與密碼雜湊可能超時 | 不自行處理密碼;CSV 每批最多 200 列;圖片上傳先做技術驗證 |
| 4 | Cloudflare Access 免費版仍需填寫付款資料 | 與「免綁信用卡」的目標衝突 | **待決定** |
| 5 | Cloudinary 條款限於自己擁有或營運的網站,且不得再商業化或轉售 | 不能假設可用開發者的帳號服務多個客戶 | 單租戶由客戶自行申請帳號;多租戶改用 R2 或先取得書面同意 |
| 6 | GitHub 免費版的私有 Repository 不支援部署前的指定審核者 | 無法用內建功能人工核准 PROD 部署 | PROD 只能由手動觸發的 workflow 部署 |
| 7 | 快取功能需要自訂網域,`workers.dev` 不支援 | 沒有網域時,每次瀏覽都會讀取資料庫 | 正式環境必須使用自訂網域 |
| 8 | D1 的每日額度以帳號計算 | DEV、STAGING、PROD 同帳號時會共用額度 | PROD 使用客戶帳號,DEV 與 STAGING 使用開發者帳號 |

## 身分驗證方案

| | A. Cloudflare Access(PRD 建議) | B. Google 登入(OAuth) |
|---|---|---|
| 費用 | 50 位使用者以內 US$0 | 免費 |
| 付款資料 | 需要填寫 | 不需要 |
| 開發量 | 少,只驗證權杖 | 中,需處理登入流程與 Session |
| 客戶體驗 | Email 驗證碼即可登入 | 需要 Google 帳號 |
| 多租戶 | 受 50 人限制,超過後每人每月 US$7 | 適合 |

兩者都不儲存密碼,也使用相同的資料表,日後可以更換。**建議:** 客戶願意填寫付款資料時選 A;若「免信用卡」是必要條件則選 B。

管理 API 必須檢查 `Origin`,並只接受 JSON 或 multipart,以防範 CSRF。

## 圖片儲存方案

| | Cloudinary | Cloudflare R2 |
|---|---|---|
| 免費額度 | 每月 25 點,儲存、流量與轉檔共用 | 10 GB 儲存,流量免費 |
| 付款資料 | 不需要 | 需要完成訂閱結帳 |
| 超額 | 官方定價頁未說明免費版的處理方式 | 按用量計費 |
| 縮圖與 WebP/AVIF | 內建 | 需另外處理 |

**建議:** 單租戶預設使用 Cloudinary,由客戶申請自己的帳號;R2 保留給多租戶階段。

上傳時檢查檔案開頭的格式識別碼、大小(5 MB)與張數(20 張),只接受 JPEG、PNG、WebP,不接受 SVG。外部圖片連結只儲存網址,伺服器不會去抓取,以避免 SSRF。Logo、Banner 與 Favicon 使用相同規則,紀錄於 `site_assets`。

## 快取

- 只快取公開 API;管理 API 一律 `no-store`。
- 讀取快取前,先查 `domains` 與租戶狀態(只讀 2 列)。停用的租戶立即回 404。
- 快取鍵包含租戶 ID、路徑與查詢參數,網域改綁後不會拿到前一個租戶的內容。
- 有效時間 60 秒,因此商品更新後最慢約 1 分鐘會出現在前台。
- 只有 `published` 且未刪除的商品會進入公開回應。

## 遷移至 AWS

Hono 可在 Node.js 與 AWS Lambda 執行。資料存取層與儲存介面隔離了 D1 與圖片服務,遷移時更換實作即可。SQL 差異見 [DATABASE.md](DATABASE.md#postgresql-差異)。完整的 `AWS_MIGRATION.md` 留到需要時撰寫。
