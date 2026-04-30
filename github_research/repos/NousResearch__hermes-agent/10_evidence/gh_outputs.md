# 证据与摘录（Evidence）

## GitHub API 快照
- `pushed_at`: `2026-04-30T02:08:19Z`
- `stars`: `125168`
- `forks`: `18667`
- `open_issues_count`: `7194`
- `license.spdx_id`: `MIT`
- `language`: `Python`

## 第 1 页样本
- `release_count_page1`: `10`
- `contributors_count_page1`: `>=100`
- `closed_pr_count_page1`: `>=100`

## 关键文件信号
- `README.md`: 存在
- `LICENSE`: 存在
- `SECURITY.md`: 存在
- `.github/workflows`: 存在

## 本地仓库深度证据（clone + git）

- 最新提交：`2026-04-29T18:56:17-07:00 8cce85b8 Merge pull request #17669 from NousResearch/bb/tui-scroll-precision-mod`
- `git fetch --deepen=2000` 后统计：
  - 近 90 天提交数：`6551`
  - 近 30 天提交数：`3653`
- Tag 总量：`10`

## 工程与运行信号（本地）

- `.github/workflows` 文件数：`10`
- `.github` 下存在：`ISSUE_TEMPLATE`、`PULL_REQUEST_TEMPLATE.md`
- README 可执行命令：
  - `uv venv venv --python 3.11`
  - `uv pip install -e ".[all,dev]"`
  - `python -m hermes_cli.main web --no-open`
  - `python -m tui_gateway.entry`
- `tests/` 目录规模较大，含多类工具与集成测试文件

