# 免費額度與成本控制

查證日期:2026-12-14,資料均來自官方頁面。額度與條款隨時可能變更,Phase 4 交付前必須重新查證。本文件不是法律意見。

## 額度

| 服務 | 免費額度 | 達到上限時 | 付款資料 |
|---|---|---|---|
| [Workers](https://developers.cloudflare.com/workers/platform/limits/) | 每日 100,000 次請求;每次 10 ms CPU、50 個子請求 | 進入 Worker 的請求會失敗 | 查閱的頁面未要求 |
| [Workers 靜態檔案](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/) | 請求免費且不限次數;每版 20,000 個檔案 | — | 查閱的頁面未要求 |
| [D1](https://developers.cloudflare.com/d1/platform/limits/) | 單庫 500 MB、帳號 5 GB、10 個資料庫、7 天內還原 | 容量用完後無法新增資料 | 查閱的頁面未要求 |
| [D1 讀寫](https://developers.cloudflare.com/d1/platform/pricing/) | 每日讀 500 萬列、寫 10 萬列 | 查詢回傳錯誤,UTC 00:00 重置 | 查閱的頁面未要求 |
| [Cloudflare Access](https://www.cloudflare.com/plans/sase-zero-trust.md) | 50 位使用者 | 付費方案每人每月 US$7 | [需要填寫](https://developers.cloudflare.com/cloudflare-one/setup/) |
| [R2](https://developers.cloudflare.com/r2/pricing/) | 10 GB 儲存、每月 100 萬次寫入類與 1,000 萬次讀取類操作 | **按用量計費** | [需要訂閱結帳](https://developers.cloudflare.com/r2/get-started/) |
| [Cloudinary](https://cloudinary.com/pricing) | 每月 25 點;1 點等於 1 GB 儲存、1 GB 圖片流量或 1,000 次轉檔 | 定價頁未說明 | 不需要 |
| [GitHub Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions) | 私有 Repository 每月 US$12 運算額度、500 MB 產物 | 沒有付款方式時會停止執行 | 不需要 |

PRD 第十節的五項規劃數字仍與官方一致。R2 儲存單價將於 2027 年 1 月 1 日起調漲為每 GB 每月 US$0.0185,免費額度不變。

## 商業使用條款

| 服務 | 重點 | 對本專案的影響 |
|---|---|---|
| [Cloudinary](https://cloudinary.com/tou) | 可用於自己擁有或營運的網站,不得再商業化或轉售 | 客戶用自己的帳號可行;用開發者帳號服務多個客戶前,需取得書面同意 |
| [Cloudflare CDN](https://www.cloudflare.com/service-specific-terms-application-services/) | 以 CDN 提供不成比例的大量圖片或大型檔案時,可能受到限制 | 圖片由 Cloudinary 直接提供,不經 Cloudflare 代理 |
| [Cloudflare SSL for SaaS](https://www.cloudflare.com/service-specific-terms-application-services/) | 可用於自己的 SaaS,但不得轉售 Cloudflare 服務 | 多租戶可行;[前 100 個自訂網域免費](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/plans/),之後每個 US$0.10 |

## 容量估算

以下是設計估算,不是帳單:

- **公開商品列表:** 以 500 件商品計算,一次未快取的查詢約讀 650 列,其中 500 列用於計算總筆數。每日額度約可支應 7,500 次未快取查詢。
- **快取效果:** 有效時間 60 秒,同一機房對同一頁每分鐘最多約查詢一次,所以瀏覽量成長不會等比例增加讀取量。每次請求仍需讀 2 列確認租戶狀態,每日 10 萬次請求約 20 萬列。
- **商品寫入:** 一件商品含圖片與規格,加上索引約寫 20–40 列。匯入 200 件約 4,000–8,000 列。
- **圖片:** 25 點若全用於儲存或流量,合計約 25 GB。500 件商品、每件 5 張、每張 300 KB,約需 0.75 GB 儲存。

## 控制措施

1. 不啟用任何付費方案。需要填寫付款資料的服務,必須先取得同意。
2. 商品數量與圖片容量以 `tenants` 的配額欄位限制,超過時回 409。
3. 每日彙總用量至 `usage_records`,在 50%、80%、90% 時於後台顯示警示。
4. 後台標示「系統統計」,實際用量與費用以服務商控制台為準。
5. 圖片上限 5 MB,前台使用縮圖與 WebP/AVIF。

## 尚未確認

- Cloudinary 免費版超過額度後的處理方式。
- Workers Rate Limiting binding 是否適用免費版;[官方頁面](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/)未說明。備案是 [WAF 免費版](https://developers.cloudflare.com/waf/rate-limiting-rules/)的 1 條規則(依 IP、10 秒為一期)。
- 圖片上傳與 CSV 匯入能否在 10 ms CPU 內完成,需在 Phase 1 實測。
