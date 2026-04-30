# 下一步行动清单

## P0（必须）
- 补齐合规基础：增加可机器识别的 `LICENSE` 文件，并补 `SECURITY.md`（当前 API 显示 `NOASSERTION`）
- 按 README 跑通最小闭环：`npm install` -> `npm run dev` -> `npm run typecheck` -> `npm run build:full`
- 在你的真实场景做 3 条任务回归（例如新闻聚合、地图图层、风险摘要），验证稳定性和可解释性

## P1（建议）
- 为生产场景做权限与数据边界审计（采集源、外部 API、缓存层、日志留存）
- 固定版本基线（tag/commit）并建立升级回归清单（避免高迭代引入回归）

## P2（可选）
- 建立 SLO 监控：采集成功率、摘要延迟、页面渲染性能、数据新鲜度
- 形成“多变体站点”发布规范（world/tech/finance/commodity/happy 的差异化配置）

