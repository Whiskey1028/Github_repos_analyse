# 证据与摘录（Evidence）

## 1) GitHub API 快照（2026-04-30）

- `full_name`: `koala73/worldmonitor`
- `default_branch`: `main`
- `created_at`: `2026-01-08T17:26:06Z`
- `updated_at`: `2026-04-30T07:59:16Z`
- `pushed_at`: `2026-04-30T06:03:27Z`
- `archived`: `false`
- `language`: `TypeScript`
- `license.spdx_id`: `NOASSERTION`
- `stars`: `53063`
- `forks`: `8511`
- `watchers`: `53063`
- `open_issues_count`: `124`
- `has_discussions`: `true`

样本（第 1 页）：
- `release_count_page1`: `43`
- `contributors_count_page1`: `71`
- `open_pr_count_page1`: `79`
- `closed_pr_count_page1`: `100`
- `open_issues_only_page1`: `40`
- `closed_issues_only_page1`: `0`

## 2) 本地仓库证据（clone + git）

评估克隆路径：
- 临时分析：`/tmp/koala73__worldmonitor_eval`
- 持久保留：`/Users/whiskey/Projects/Github/AI_Skills/koala73__worldmonitor`

本地 git 统计（`git fetch --deepen=2000` 后）：
- 最新提交：`2026-04-30T10:03:26+04:00 b6fa68b7 fix(stale-bundle-check): trigger reload on visibilitychange + periodic interval (background-tab gap) (#3502)`
- 近 90 天提交数：`3015`
- 近 30 天提交数：`768`
- tag 总量：`48`

## 3) 工程与治理信号（本地文件）

- `.github/workflows` 文件数：`12`
- `.github` 目录存在：`CODEOWNERS`、`ISSUE_TEMPLATE`、`pull_request_template.md`
- 根目录存在：`README.md`
- 测试目录存在：`tests/`（大量测试文件）
- 根目录未检出：`LICENSE*`、`SECURITY.md`、`CONTRIBUTING.md`

## 4) README 运行命令证据

- 快速启动：
  - `npm install`
  - `npm run dev`
- 变体开发：
  - `npm run dev:tech`
  - `npm run dev:finance`
  - `npm run dev:commodity`
  - `npm run dev:happy`
- 构建/校验：
  - `npm run typecheck`
  - `npm run build:full`

## 5) 安装失败复现与修复证据（本地）

复现环境：
- `node`: `v24.14.1`（初始）
- `npm`: `11.11.0`（初始）

失败现象（用户与本地复现一致）：
- `npm install` 在 `node_modules/sharp` 阶段失败
- 关键错误：`ld: library 'vips-cpp.42' not found`、`sharp@0.32.6` 编译失败

修复步骤（已验证通过）：
1. 切换到 Node 22：`nvm install 22 && nvm use 22`
2. 添加覆盖依赖：`npm pkg set "overrides.@xenova/transformers.sharp=^0.34.5"`
3. 重新安装：`npm install`（成功）

修复后状态：
- 产生本地变更：`package.json`、`package-lock.json`（仅在本地克隆仓库中）
- 安装完成，后续可执行 `npm run dev`

## 6) 仓库定位与意义证据摘录（README）

- 仓库定位描述：`Real-time global intelligence dashboard`
- 价值主张：多源新闻聚合、地图引擎、风险信号汇聚、金融雷达、桌面端与多语言支持
- 交付形态：Web 多站点变体 + Tauri 桌面应用 + 文档站点

