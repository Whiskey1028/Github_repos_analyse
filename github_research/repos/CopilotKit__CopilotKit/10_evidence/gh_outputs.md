# 证据与摘录（Evidence）

## GitHub API 快照
- `pushed_at`: `2026-04-30T02:12:29Z`
- `stars`: `30511`
- `forks`: `3940`
- `open_issues_count`: `425`
- `license.spdx_id`: `MIT`
- `language`: `TypeScript`

## 维护/社区样本（第 1 页）
- `release_count_page1`: `>=100`
- `contributors_count_page1`: `>=100`
- `closed_pr_count_page1`: `>=100`

## 关键文件信号（contents API）
- `README.md`: 存在
- `LICENSE`: 存在
- `SECURITY.md`: 存在
- `.github/workflows`: 存在

## 本地仓库深度证据（clone + git）

- 最新提交：`2026-04-29T19:51:52-07:00 723cfd88d fix: add missing byoc-json-render deps to mastra showcase (#4453)`
- `git fetch --deepen=2000` 后统计：
  - 近 90 天提交数：`3979`
  - 近 30 天提交数：`3420`
- Tag 总量：`1387`

## 工程化信号（本地）

- `.github/workflows` 文件数：`26`
- `.github` 下存在：`CODEOWNERS`、`ISSUE_TEMPLATE`、`PULL_REQUEST_TEMPLATE.md`
- README 快速接入命令：
  - `npx copilotkit@latest create -f <framework>`
  - `npx copilotkit@latest init`
- 测试信号（仓内可见）：
  - `showcase/tests/playwright.config.ts`
  - `showcase/shell-dashboard/vitest.config.ts`
  - 多个 `tests/`、`e2e/`、Python tests 目录

