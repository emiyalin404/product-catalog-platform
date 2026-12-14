# 資料庫設計

Phase 0 草案。目標資料庫為 Cloudflare D1(SQLite),保留遷移至 PostgreSQL 的能力。Phase 1 建立 Migration 時以本文件的 SQL 為準。

## 設計慣例

| 項目 | 規則 |
|---|---|
| 主鍵 | `TEXT`,由應用程式產生 UUIDv7 |
| 時間 | `INTEGER`,UTC 的 Unix 毫秒,欄位以 `_at` 結尾 |
| 金額 | `price_minor` 整數;`NULL` 表示詢價。幣別是每個租戶一種,存在 `site_settings.currency` |
| 最小單位 | 小數位數依 ISO 4217。TWD 為 2 位,所以 NT$100 存為 `10000`,前台顯示時省略小數 |
| 租戶隔離 | 租戶資料一律有 `tenant_id`,單租戶部署也保留 |
| 跨表一致性 | 子表以複合外鍵 `(tenant_id, 父表 id)` 參照,資料庫會拒絕跨租戶關聯 |
| 軟刪除 | `deleted_at`,只用於租戶、使用者、分類與商品 |
| 圖片 | 只存 URL、Object Key 與檔案資訊,不存圖片本體 |

## ER Diagram

```mermaid
erDiagram
    tenants ||--o{ tenant_members : "成員"
    users ||--o{ tenant_members : "加入"
    tenants ||--o{ categories : "擁有"
    tenants ||--o{ products : "擁有"
    categories o|--o{ products : "分類"
    products ||--o{ product_images : "圖片"
    products ||--o{ product_attributes : "規格"
    tenants ||--o| site_settings : "設定"
    tenants ||--o{ site_assets : "素材"
    themes ||--o{ site_settings : "主題"
    tenants ||--o{ domains : "網址"
    tenants ||--o{ audit_logs : "紀錄"
    users o|--o{ audit_logs : "操作"
    tenants ||--o{ usage_records : "用量"

    tenants {
        TEXT id PK
        TEXT status
        INTEGER product_limit
    }
    users {
        TEXT id PK
        TEXT auth_provider
        TEXT auth_subject
        TEXT email
    }
    tenant_members {
        TEXT id PK
        TEXT tenant_id FK
        TEXT user_id FK
        TEXT role
    }
    categories {
        TEXT id PK
        TEXT tenant_id FK
        TEXT name
    }
    products {
        TEXT id PK
        TEXT tenant_id FK
        TEXT category_id FK
        TEXT status
        INTEGER price_minor
    }
    product_images {
        TEXT id PK
        TEXT tenant_id FK
        TEXT product_id FK
        TEXT storage_provider
    }
    product_attributes {
        TEXT id PK
        TEXT tenant_id FK
        TEXT product_id FK
    }
    site_settings {
        TEXT tenant_id PK
        TEXT theme_key FK
        TEXT currency
    }
    site_assets {
        TEXT tenant_id PK
        TEXT kind PK
        TEXT storage_provider
    }
    themes {
        TEXT theme_key PK
    }
    domains {
        TEXT id PK
        TEXT tenant_id FK
        TEXT hostname
        TEXT path_prefix
    }
    audit_logs {
        TEXT id PK
        TEXT tenant_id FK
        TEXT actor_user_id FK
    }
    usage_records {
        TEXT id PK
        TEXT tenant_id FK
        TEXT metric
    }
```

## 資料字典

只列出無法從欄位名稱看出用途的欄位。

| 資料表 | 欄位 | 說明 |
|---|---|---|
| `tenants` | `status` | `active` 或 `disabled`;停用後公開 API 回 404、管理 API 回 403 |
| | `product_limit`、`image_bytes_limit` | 配額,`NULL` 表示不限制 |
| `users` | `auth_provider`、`auth_subject` | 外部身分。邀請時只有 email,`auth_subject` 在首次登入、確認 email 已驗證後才綁定 |
| | `is_platform_admin` | 平台管理員,不屬於任何租戶角色 |
| `tenant_members` | `role` | `tenant_admin` 或 `tenant_editor` |
| `categories` | `sort_order` | 單層分類,沒有父分類;未刪除的分類名稱在租戶內不可重複 |
| `products` | `status` | `draft`、`published`、`unpublished`;只有 `published` 且未刪除的商品會公開 |
| | `is_featured` | 首頁推薦商品 |
| `product_images` | `storage_provider` | `cloudinary`、`r2`、`s3`、`external`;外部連結(含 Google Drive)為 `external` |
| | `object_key` | 儲存服務的識別碼,用於刪除與搬遷;`external` 可為 `NULL` |
| `product_attributes` | `name`、`value` | 只用於展示的規格,不是可購買的款式 |
| `site_settings` | `banner`、`contact`、`social`、`seo`、`colors`、`fonts`、`home_layout` | JSON,結構與 [openapi.yaml](openapi.yaml) 的 `SiteFields` 相同 |
| `site_assets` | `kind` | Logo、Banner 與 Favicon 各一筆。比 PRD 多出這張表,才能刪除舊檔、搬遷並計入容量配額 |
| `domains` | `path_prefix` | 空字串表示整個網域;多筆符合時取最長的路徑 |
| `audit_logs` | `target_type`、`target_id` | 不設外鍵,資料永久刪除後紀錄仍保留 |
| `usage_records` | `metric`、`quantity` | 系統自行統計的用量,不是雲端帳單 |

## 初始化 SQL

D1 預設啟用外鍵檢查。本機用 SQLite 執行時,需先執行 `PRAGMA foreign_keys = ON;`。

```sql
CREATE TABLE tenants (
    id TEXT PRIMARY KEY NOT NULL,
    name TEXT NOT NULL CHECK (length(trim(name)) > 0),
    status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'disabled')),
    product_limit INTEGER CHECK (product_limit IS NULL OR product_limit >= 0),
    image_bytes_limit INTEGER CHECK (image_bytes_limit IS NULL OR image_bytes_limit >= 0),
    created_at INTEGER NOT NULL CHECK (created_at >= 0),
    updated_at INTEGER NOT NULL CHECK (updated_at >= created_at),
    deleted_at INTEGER CHECK (deleted_at IS NULL OR deleted_at >= created_at)
) STRICT;

CREATE TABLE users (
    id TEXT PRIMARY KEY NOT NULL,
    auth_provider TEXT NOT NULL CHECK (length(trim(auth_provider)) > 0),
    auth_subject TEXT CHECK (auth_subject IS NULL OR length(auth_subject) > 0),
    email TEXT NOT NULL CHECK (length(trim(email)) > 0 AND email = lower(email)),
    is_platform_admin INTEGER NOT NULL DEFAULT 0 CHECK (is_platform_admin IN (0, 1)),
    created_at INTEGER NOT NULL CHECK (created_at >= 0),
    updated_at INTEGER NOT NULL CHECK (updated_at >= created_at),
    deleted_at INTEGER CHECK (deleted_at IS NULL OR deleted_at >= created_at),
    UNIQUE (auth_provider, auth_subject),
    UNIQUE (auth_provider, email)
) STRICT;

CREATE TABLE tenant_members (
    id TEXT PRIMARY KEY NOT NULL,
    tenant_id TEXT NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT,
    user_id TEXT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    role TEXT NOT NULL CHECK (role IN ('tenant_admin', 'tenant_editor')),
    created_at INTEGER NOT NULL CHECK (created_at >= 0),
    updated_at INTEGER NOT NULL CHECK (updated_at >= created_at),
    UNIQUE (tenant_id, user_id)
) STRICT;

CREATE TABLE themes (
    theme_key TEXT PRIMARY KEY NOT NULL,
    name TEXT NOT NULL CHECK (length(trim(name)) > 0)
) STRICT;

CREATE TABLE site_settings (
    tenant_id TEXT PRIMARY KEY NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT,
    brand_name TEXT NOT NULL CHECK (length(trim(brand_name)) > 0),
    about TEXT NOT NULL DEFAULT '',
    banner TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(banner)),
    contact TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(contact)),
    social TEXT NOT NULL DEFAULT '[]' CHECK (json_valid(social)),
    seo TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(seo)),
    theme_key TEXT NOT NULL DEFAULT 'minimal' REFERENCES themes(theme_key) ON DELETE RESTRICT,
    colors TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(colors)),
    fonts TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(fonts)),
    home_layout TEXT NOT NULL DEFAULT '["banner","featured","categories","products","about","contact"]'
        CHECK (json_valid(home_layout)),
    show_prices INTEGER NOT NULL DEFAULT 1 CHECK (show_prices IN (0, 1)),
    currency TEXT NOT NULL CHECK (length(currency) = 3 AND currency NOT GLOB '*[^A-Z]*'),
    created_at INTEGER NOT NULL CHECK (created_at >= 0),
    updated_at INTEGER NOT NULL CHECK (updated_at >= created_at)
) STRICT;

CREATE TABLE site_assets (
    tenant_id TEXT NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT,
    kind TEXT NOT NULL CHECK (kind IN ('logo', 'banner', 'favicon')),
    storage_provider TEXT NOT NULL CHECK (storage_provider IN ('cloudinary', 'r2', 's3', 'external')),
    object_key TEXT,
    url TEXT NOT NULL CHECK (url LIKE 'https://%'),
    byte_size INTEGER CHECK (byte_size IS NULL OR byte_size >= 0),
    updated_at INTEGER NOT NULL CHECK (updated_at >= 0),
    PRIMARY KEY (tenant_id, kind),
    CHECK (storage_provider = 'external' OR (object_key IS NOT NULL AND length(object_key) > 0))
) STRICT;

CREATE TABLE domains (
    id TEXT PRIMARY KEY NOT NULL,
    tenant_id TEXT NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT,
    hostname TEXT NOT NULL CHECK (
        length(hostname) BETWEEN 1 AND 253
        AND hostname = lower(hostname)
        AND hostname NOT GLOB '*[^a-z0-9.-]*'
    ),
    path_prefix TEXT NOT NULL DEFAULT '' CHECK (
        path_prefix = ''
        OR (path_prefix GLOB '/[a-z0-9-]*' AND substr(path_prefix, 2) NOT GLOB '*[^a-z0-9-]*')
    ),
    created_at INTEGER NOT NULL CHECK (created_at >= 0),
    updated_at INTEGER NOT NULL CHECK (updated_at >= created_at),
    UNIQUE (hostname, path_prefix)
) STRICT;

CREATE TABLE categories (
    id TEXT PRIMARY KEY NOT NULL,
    tenant_id TEXT NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT,
    name TEXT NOT NULL CHECK (length(trim(name)) > 0),
    sort_order INTEGER NOT NULL DEFAULT 0 CHECK (sort_order >= 0),
    created_at INTEGER NOT NULL CHECK (created_at >= 0),
    updated_at INTEGER NOT NULL CHECK (updated_at >= created_at),
    deleted_at INTEGER CHECK (deleted_at IS NULL OR deleted_at >= created_at),
    UNIQUE (tenant_id, id)
) STRICT;

CREATE TABLE products (
    id TEXT PRIMARY KEY NOT NULL,
    tenant_id TEXT NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT,
    category_id TEXT,
    name TEXT NOT NULL CHECK (length(trim(name)) > 0),
    description TEXT NOT NULL DEFAULT '',
    status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'unpublished')),
    price_minor INTEGER CHECK (price_minor IS NULL OR price_minor >= 0),
    is_featured INTEGER NOT NULL DEFAULT 0 CHECK (is_featured IN (0, 1)),
    sort_order INTEGER NOT NULL DEFAULT 0 CHECK (sort_order >= 0),
    created_at INTEGER NOT NULL CHECK (created_at >= 0),
    updated_at INTEGER NOT NULL CHECK (updated_at >= created_at),
    deleted_at INTEGER CHECK (deleted_at IS NULL OR deleted_at >= created_at),
    UNIQUE (tenant_id, id),
    FOREIGN KEY (tenant_id, category_id) REFERENCES categories(tenant_id, id) ON DELETE RESTRICT
) STRICT;

CREATE TABLE product_images (
    id TEXT PRIMARY KEY NOT NULL,
    tenant_id TEXT NOT NULL,
    product_id TEXT NOT NULL,
    storage_provider TEXT NOT NULL CHECK (storage_provider IN ('cloudinary', 'r2', 's3', 'external')),
    object_key TEXT,
    url TEXT NOT NULL CHECK (url LIKE 'https://%'),
    alt_text TEXT NOT NULL DEFAULT '',
    width INTEGER CHECK (width IS NULL OR width > 0),
    height INTEGER CHECK (height IS NULL OR height > 0),
    byte_size INTEGER CHECK (byte_size IS NULL OR byte_size >= 0),
    mime_type TEXT,
    sort_order INTEGER NOT NULL DEFAULT 0 CHECK (sort_order >= 0),
    created_at INTEGER NOT NULL CHECK (created_at >= 0),
    updated_at INTEGER NOT NULL CHECK (updated_at >= created_at),
    CHECK (storage_provider = 'external' OR (object_key IS NOT NULL AND length(object_key) > 0)),
    FOREIGN KEY (tenant_id, product_id) REFERENCES products(tenant_id, id) ON DELETE RESTRICT
) STRICT;

CREATE TABLE product_attributes (
    id TEXT PRIMARY KEY NOT NULL,
    tenant_id TEXT NOT NULL,
    product_id TEXT NOT NULL,
    name TEXT NOT NULL CHECK (length(trim(name)) > 0),
    value TEXT NOT NULL CHECK (length(trim(value)) > 0),
    sort_order INTEGER NOT NULL DEFAULT 0 CHECK (sort_order >= 0),
    FOREIGN KEY (tenant_id, product_id) REFERENCES products(tenant_id, id) ON DELETE RESTRICT
) STRICT;

CREATE TABLE audit_logs (
    id TEXT PRIMARY KEY NOT NULL,
    tenant_id TEXT NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT,
    actor_user_id TEXT REFERENCES users(id) ON DELETE SET NULL,
    action TEXT NOT NULL CHECK (length(trim(action)) > 0),
    target_type TEXT NOT NULL CHECK (length(trim(target_type)) > 0),
    target_id TEXT,
    details TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(details)),
    created_at INTEGER NOT NULL CHECK (created_at >= 0)
) STRICT;

CREATE TABLE usage_records (
    id TEXT PRIMARY KEY NOT NULL,
    tenant_id TEXT NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT,
    metric TEXT NOT NULL CHECK (length(trim(metric)) > 0),
    period_start_at INTEGER NOT NULL CHECK (period_start_at >= 0),
    period_end_at INTEGER NOT NULL CHECK (period_end_at > period_start_at),
    quantity INTEGER NOT NULL DEFAULT 0 CHECK (quantity >= 0),
    updated_at INTEGER NOT NULL CHECK (updated_at >= 0),
    UNIQUE (tenant_id, metric, period_start_at, period_end_at)
) STRICT;

CREATE INDEX tenant_members_user_idx ON tenant_members(user_id);
CREATE INDEX domains_tenant_idx ON domains(tenant_id);
CREATE UNIQUE INDEX categories_active_name_uq ON categories(tenant_id, name) WHERE deleted_at IS NULL;
CREATE INDEX products_list_idx ON products(tenant_id, status, sort_order, id) WHERE deleted_at IS NULL;
CREATE INDEX products_newest_idx ON products(tenant_id, status, created_at DESC, id DESC) WHERE deleted_at IS NULL;
CREATE INDEX products_category_idx ON products(tenant_id, category_id, status, sort_order, id);
CREATE INDEX product_images_order_idx ON product_images(tenant_id, product_id, sort_order, id);
CREATE INDEX product_attributes_order_idx ON product_attributes(tenant_id, product_id, sort_order, id);
CREATE INDEX audit_logs_newest_idx ON audit_logs(tenant_id, created_at DESC, id DESC);
CREATE INDEX audit_logs_actor_idx ON audit_logs(actor_user_id);

INSERT INTO themes (theme_key, name) VALUES
    ('minimal', '極簡風格'),
    ('japanese', '日系風格'),
    ('tech', '科技風格'),
    ('luxury', '精品風格');
```

## 刪除規則

- **替換網站素材:** 先寫入新檔與資料列,成功後再刪除儲存服務上的舊檔。
- **軟刪除分類:** 在同一個 batch 中,先把相關商品的 `category_id` 設為 `NULL`,再標記分類。外鍵不會阻止參照已軟刪除的資料,應用程式必須檢查。
- **永久刪除商品:** 先刪除儲存服務上的圖片,再依序刪除 `product_images`、`product_attributes`、`products`。
- **永久刪除租戶:** 商品 → 分類 → 設定、素材、網域、用量、稽核紀錄、成員 → 租戶。執行前必須先匯出資料。
- **清理時機:** 軟刪除滿 30 天後由管理員手動執行,不自動刪除。

## 備份與匯出

| 方式 | 內容 | 用途 |
|---|---|---|
| 後台匯出 CSV | 商品 | 客戶自行編輯 |
| 後台匯出 JSON | 設定、分類、商品與圖片清單 | 帶走商品資料,不能還原帳號與紀錄 |
| D1 匯出(SQL) | 整個資料庫 | 單租戶的完整備份與還原 |
| 平台匯出租戶(Phase 5) | JSON 內容,加上網域、成員與操作紀錄 | 多租戶搬遷 |

D1 匯出不含圖片本體,圖片需依清單另外備份。

## 查詢注意事項

- **搜尋:** 使用 `instr(lower(name), lower(?)) > 0`。D1 的 `LIKE` 樣式上限為 50 bytes,中文約 16 字就會超過。搜尋會掃描該租戶的商品,數百至數千件時可以接受。
- **參數上限:** D1 每個查詢最多 100 個參數。批次寫入時,把整批資料作為一個 JSON 參數,以 `json_each` 展開。
- **總筆數:** 列表的 `total` 需要 `COUNT(*)`,會讀取所有符合的資料列,因此公開列表必須快取。

## PostgreSQL 差異

| D1 / SQLite | PostgreSQL |
|---|---|
| `INTEGER` 毫秒、金額、用量 | `BIGINT` |
| `INTEGER` 0/1 | `BOOLEAN` |
| JSON `TEXT` 加 `json_valid` | `JSONB` |
| `STRICT` | 移除 |
| `GLOB` 檢查 | 正規表示式 `~` |
| `instr()` | `position()` 或 `pg_trgm` 索引 |

部分索引、複合外鍵與唯一限制可以直接沿用。
