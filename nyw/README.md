# 我眼中的你 · 新年心意墙（纯静态版）

- 页面：`https://geo.legendcapital.com.cn/nyw/`
- 数据：`nyw/data/cards.json`（便签）、`nyw/data/roster.json`（名字候选），通过 GitHub Contents API 写入
- 写入需 Fine-grained PAT（仅本仓库 Contents: 读写），首次访问用 `?token=xxx` 注入，页面存入 localStorage
- 不进 sitemap，`noindex`，IndexNow workflow 不会推送此路径
