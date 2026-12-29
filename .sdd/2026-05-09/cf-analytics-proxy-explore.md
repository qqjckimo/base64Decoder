# Explore Findings — cf-analytics-proxy
Date: 2026-05-09

## Problem Statement

為 `tools` Cloudflare Worker（name = "tools"，目前是純靜態資產 serving 模式）加入 `/cf-analytics-proxy` POST endpoint，作為 server-side proxy 隱藏 CF API Token，讓獨立的 `analytics-artifact.html` 工具能夠透過 Proxy Key 安全查詢 Cloudflare GraphQL Analytics API 並視覺化 Workers Analytics 資料。

安全模型：
```
[Browser Artifact]
  -- X-Proxy-Key: <ANALYTICS_PROXY_KEY> -->
    [tools Worker @ /cf-analytics-proxy]
      -- Authorization: Bearer <CF_ANALYTICS_TOKEN> (server-side only) -->
        [api.cloudflare.com/client/v4/graphql]
```

## Affected Files

| 檔案 | 動作 | 說明 |
|---|---|---|
| `wrangler.toml` | 修改 | 加入 `main = "src/worker.js"` 欄位 |
| `src/worker.js` | 新增 | Worker script 入口；處理 `/cf-analytics-proxy`，其餘 fallthrough 至 `env.ASSETS.fetch(request)` |
| `analytics-artifact.html` | 新增 | 獨立 HTML 工具頁，專案根目錄，不進 webpack |

## Key Findings

1. **wrangler.toml 現況**：純靜態資產模式，只有 `[assets] directory = "./docs"`，**沒有 `main` 欄位**。加入 `main` 後變 Worker + static assets fallthrough 混合模式。

2. **無現有 worker entry**：`src/` 只有 codecs/、components/、core/、tools/、utils/，沒有任何 worker.js / index.ts。**Greenfield worker script**。

3. **無現有 analytics artifact**：`analytics-artifact.html` 從零新建，不是修改現有檔案。

4. **webpack 不涉及**：`src/worker.js` 由 wrangler 自己 bundle（esbuild），`analytics-artifact.html` 放根目錄不參與打包。

5. **Secrets 已外部設定**：`CF_ANALYTICS_TOKEN` 與 `ANALYTICS_PROXY_KEY` 透過 `wrangler secret put` 設定，Worker 透過 `env.*` 存取。

6. **靜態資產 fallthrough**：未匹配路由需 Worker 主動呼叫 `env.ASSETS.fetch(request)`。

## Solution Approach

### Worker Script (`src/worker.js`)
裸 `fetch` handler（不引 Hono/itty-router）：
- `GET/POST /cf-analytics-proxy` → `handleAnalyticsProxy(request, env)`
- 其他 → `env.ASSETS.fetch(request)`

### Analytics Artifact (`analytics-artifact.html`)
Single-file HTML（vanilla JS），含：
- Proxy URL input + Proxy Key input（type="password"）
- 日期範圍選擇 + script name input
- 純 SVG 折線圖視覺化（requests/errors over time）
- GraphQL query 針對 `workersInvocationsAdaptive`

### wrangler.toml 修改
```toml
main = "src/worker.js"   # 新增
```

## Risks

| 風險 | 緩解 |
|---|---|
| 忘記呼叫 `env.ASSETS.fetch()` → 所有靜態資產 404 | worker.js default route 必須 fallthrough |
| Open CORS + Proxy Key 是唯一驗證 | 接受 trade-off；建議高熵 key |
| PROXY_URL 硬編進 HTML 難以重用 | 改用雙 input（URL + Key）讓使用者填入 |

## Scope Boundaries

In Scope：worker.js、wrangler.toml 修改、analytics-artifact.html（含基本視覺化）、CORS preflight
Out of Scope：router 框架、webpack 修改、analytics-artifact.html 整合進 SPA、secrets setup、rate limiting、圖表庫
