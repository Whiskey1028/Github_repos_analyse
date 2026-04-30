# 证据与摘录（Evidence）

## GitHub API 快照（2026-04-30）

- `full_name`: `openclaw/openclaw`
- `default_branch`: `main`
- `pushed_at`: `2026-04-30T02:13:30Z`
- `stars`: `366409`
- `forks`: `75167`
- `watchers`: `366409`
- `open_issues_count`: `6899`
- `license.spdx_id`: `MIT`
- `language`: `TypeScript`
- `has_discussions`: `false`

样本（API 第 1 页）：
- `release_count_page1`: `100`
- `contributors_count_page1`: `100`
- `open_pr_count_page1`: `100`
- `closed_pr_count_page1`: `100`
- `open_issues_only_page1`: `0`（issues 接口第 1 页基本被 PR 占满，需结合仓库总量字段判断）
- `closed_issues_only_page1`: `0`

## 本地仓库证据（clone + git）

- 命令：`git fetch --deepen=2000` 后统计
- 近 90 天提交数：`30293`
- 近 30 天提交数：`14672`
- 最新提交：`2026-04-30T03:25:03+01:00 4329cee0c fix: mirror sqlite-vec for bundled memory runtime`
- Tag 数量：`148`

## 工程与治理信号

- `.github/workflows` 文件数：`40`
- `.github` 下存在：`CODEOWNERS`、`dependabot.yml`、`codeql/`、`workflows/`、`pull_request_template.md`
- 根目录存在：`README.md`、`LICENSE`、`CONTRIBUTING.md`、`Makefile`、`package.json`、`pyproject.toml`

## 可执行玩转路径（来自 README）

- 官方安装与初始化：`npm install -g openclaw@latest` + `openclaw onboard --install-daemon`
- 快速运行：`openclaw gateway --port 18789 --verbose`
- 源码开发闭环：`pnpm install` -> `pnpm openclaw setup` -> `pnpm ui:build` -> `pnpm gateway:watch`

