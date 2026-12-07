# 橙芽学堂 · 云端后端

家里电脑关机后，网页端（student.html / parent.html）打的就是这里的接口。
数据存在 Netlify Blobs，AI 走智谱（Key 放环境变量 ZHIPU_KEY，不要写进代码）。

部署：Netlify 导入本仓库 → 站点名填 `chengya-api` → 环境变量 `ZHIPU_KEY` → Deploy。

- 探活：`/api/ping`
- 接口：`/api/sync`（做题量）、`/api/remote`（家长设置与任务）、`/api/gen`（AI 出题）、
  `/api/advice`、`/api/snap`、`/api/ver`

<!-- redeploy to pick up env vars -->
