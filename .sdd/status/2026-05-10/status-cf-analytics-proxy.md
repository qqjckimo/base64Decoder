## Goal
實作 cf-analytics-proxy change：Worker proxy endpoint + analytics-artifact.html

## Done
- `wrangler.toml` 加入 `main = "src/worker.js"`
- `src/worker.js` 新建（`/cf-analytics-proxy` POST/OPTIONS + 靜態資產 fallthrough）
- `analytics-artifact.html` 新建（Proxy URL/Key 輸入、眼睛 toggle、SVG 折線圖）
- Verify 修正 GraphQL 型別 bug（`string` → `String!`）
- Simplify 修正（jsonError helper、showEmptyState、extractSeries double guard、CSS vars）
- 全部 commit `ad306d5`，worker 已部署且 key validation 邏輯正常

## Active
—

## Next
1. **重建 CF API Token**（現有 token 已過期，code 10000 Authentication error）
   - CF Dashboard → My Profile → API Tokens → Create Token
   - 權限：`Account Analytics: Read`
   - 執行：`echo -n "<新token>" | npx wrangler secret put CF_ANALYTICS_TOKEN --name tools --env=""`

2. **重設 Proxy Key**（現在是 debug key `debugtest123`，必須換成自己的）
   - 執行：`echo -n "<你的key>" | npx wrangler secret put ANALYTICS_PROXY_KEY --name tools --env=""`
   - **必須用 `echo -n |` pipe 方式**，直接互動式輸入在 Windows 下夾帶換行符號

3. 以新 key 開啟 `analytics-artifact.html` 驗證端對端流程

## Blockers
- `CF_ANALYTICS_TOKEN` 過期（CF API 回傳 HTTP 401 code 10000）
- `ANALYTICS_PROXY_KEY` 目前是 debug key，尚未換成正式值
