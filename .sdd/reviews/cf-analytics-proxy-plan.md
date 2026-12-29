# CF Analytics Proxy — 實作計畫

## 背景

在 `tools` Cloudflare Worker（ID: `47f9af77c36c48fcb501bf1be1d3c89b`）加一個 `/cf-analytics-proxy` endpoint，讓前端 Artifact 能查詢 CF GraphQL Analytics API，同時避免 CF API Token 暴露在瀏覽器端。

---

## 安全模型

```
[Browser Artifact]
  -- X-Proxy-Key: <proxy_key> -->
    [tools Worker @ /cf-analytics-proxy]
      -- Authorization: Bearer <CF_ANALYTICS_TOKEN> (server-side only) -->
        [api.cloudflare.com/client/v4/graphql]
```

- `CF_ANALYTICS_TOKEN`：CF API token，只存在 Worker secrets，瀏覽器永遠看不到
- `ANALYTICS_PROXY_KEY`：一串自訂隨機字串，前端帶這個來驗證身份，洩漏也只能打這個 proxy

---

## Step 1：建立 CF API Token

在 Cloudflare Dashboard → My Profile → API Tokens → Create Token：

- **Token name**：`tools-worker-analytics-read`
- **Permissions**：
  - Account → Account Analytics → Read
  - Account → Workers Scripts → Read
- **Account Resources**：Include → `Qqjckimo@gmail.com's Account`
- **Zone Resources**：不需要

產出：一串 token，下一步用。

---

## Step 2：設定 Worker Secrets

在 `tools` Worker 專案目錄執行：

```bash
# CF Analytics token（從 Step 1 取得）
wrangler secret put CF_ANALYTICS_TOKEN --name tools

# Proxy key（自己產一串隨機字串，例如用 openssl rand -hex 32）
wrangler secret put ANALYTICS_PROXY_KEY --name tools
```

執行後把 `ANALYTICS_PROXY_KEY` 的值另外記下來，Artifact 那邊要用。

---

## Step 3：修改 tools Worker

### 3a. 確認現有 router 結構

先閱讀現有 `src/index.ts`（或 `index.js`），確認用的是哪種 router 模式（Hono / itty-router / 裸 fetch handler），再決定插入位置。

### 3b. 加入 CORS headers helper

```typescript
const CORS_HEADERS = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'POST, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, X-Proxy-Key',
};
```

### 3c. 加入 `/cf-analytics-proxy` 路由

邏輯如下（偽 code，依實際 router 語法調整）：

```typescript
// Env interface 加上這兩個 secret
interface Env {
  CF_ANALYTICS_TOKEN: string;
  ANALYTICS_PROXY_KEY: string;
  // ... 其他既有欄位
}

// 路由處理
async function handleAnalyticsProxy(request: Request, env: Env): Promise<Response> {
  // 1. Preflight
  if (request.method === 'OPTIONS') {
    return new Response(null, { status: 204, headers: CORS_HEADERS });
  }

  // 2. 只接受 POST
  if (request.method !== 'POST') {
    return new Response('Method Not Allowed', { status: 405 });
  }

  // 3. 驗證 proxy key
  const incomingKey = request.headers.get('X-Proxy-Key');
  if (!env.ANALYTICS_PROXY_KEY || incomingKey !== env.ANALYTICS_PROXY_KEY) {
    return new Response('Forbidden', { status: 403 });
  }

  // 4. 轉發至 CF GraphQL，token 由 server 帶
  let body: string;
  try {
    body = await request.text();
  } catch {
    return new Response('Bad Request', { status: 400 });
  }

  const cfResp = await fetch('https://api.cloudflare.com/client/v4/graphql', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${env.CF_ANALYTICS_TOKEN}`,
    },
    body,
  });

  const responseText = await cfResp.text();

  return new Response(responseText, {
    status: cfResp.status,
    headers: {
      'Content-Type': 'application/json',
      ...CORS_HEADERS,
    },
  });
}
```

### 3d. 掛上路由

依現有 router 結構，把 `handleAnalyticsProxy` 掛到 `POST /cf-analytics-proxy` 和 `OPTIONS /cf-analytics-proxy`。

---

## Step 4：修改前端 Artifact（`遊戲載入時間預測工具.html` 同目錄的 analytics artifact）

### 4a. 把 input 欄位從「CF API Token」改為「Proxy Key」

```html
<!-- 改前 -->
<input type="password" id="tok" placeholder="Cloudflare API token">

<!-- 改後 -->
<input type="password" id="tok" placeholder="Analytics Proxy Key">
```

### 4b. 修改 `fetchCF` function

```javascript
// 改前：打 CF GraphQL，帶 CF token
const r = await fetch('https://api.cloudflare.com/client/v4/graphql', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({ query: q })
});

// 改後：打 proxy，帶 proxy key
const PROXY_URL = 'https://tools.<your-subdomain>.workers.dev/cf-analytics-proxy';

const r = await fetch(PROXY_URL, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-Proxy-Key': token,  // token 變數此時存的是 proxy key
  },
  body: JSON.stringify({ query: q })
});
```

`PROXY_URL` 填入實際的 `tools` worker URL。

---

## Step 5：部署與驗證

```bash
# 部署 worker
wrangler deploy --name tools

# 驗證 proxy endpoint（用正確的 proxy key）
curl -X POST https://tools.<subdomain>.workers.dev/cf-analytics-proxy \
  -H "Content-Type: application/json" \
  -H "X-Proxy-Key: <ANALYTICS_PROXY_KEY>" \
  -d '{"query":"{ viewer { accounts(filter:{accountTag:\"b584e4f8e29b432a0ea1e52672b48a49\"}) { workersInvocationsAdaptive(limit:1,filter:{scriptName:\"games-jzsobiz-cc\",datetime_geq:\"2026-05-01T00:00:00Z\",datetime_leq:\"2026-05-09T23:59:59Z\"},orderBy:[datetimeHour_ASC]){dimensions{datetimeHour}sum{requests errors}}} } }"}'

# 驗證 403（不帶 key 或錯誤 key）
curl -X POST https://tools.<subdomain>.workers.dev/cf-analytics-proxy \
  -H "Content-Type: application/json" \
  -d '{}' \
  # 預期回傳 403 Forbidden
```

---

## 受影響的檔案

| 檔案 | 動作 |
|---|---|
| `tools` worker `src/index.ts`（或 `index.js`） | 修改：加入 proxy 路由 |
| `tools` worker `wrangler.toml` | 確認 `name = "tools"` 正確，無需加 secret 宣告（secrets 不在 toml） |
| Analytics Artifact HTML | 修改：endpoint URL、header 名稱、input placeholder |

---

## 注意事項

- Secrets 透過 `wrangler secret put` 設定，不要寫進 `wrangler.toml` 或 commit 進 git
- `PROXY_URL` 填入 `tools` worker 實際 URL（可從 CF Dashboard 的 Workers 頁面查到）
- CF token 建議設定 expiry（90 天），並且只開 Analytics Read 權限，不要用 Global API Key