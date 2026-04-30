# 证据与摘录（Evidence）

## GitHub API 快照
- `pushed_at`: `2026-04-30T02:59:53Z`
- `stars`: `21430`
- `forks`: `1968`
- `watchers`: `21430`
- `open_issues_count`: `148`
- `license.spdx_id`: `AGPL-3.0`
- `language`: `Python`
- `has_discussions`: `true`

## 第 1 页样本
- `release_count_page1`: `100`
- `contributors_count_page1`: `83`
- `open_pr_count_page1`: `99`
- `closed_pr_count_page1`: `100`

## 关键文件信号
- `README.md`: 存在
- `LICENSE`: 存在
- `SECURITY.md`: 存在
- `.github/workflows`: 存在

## README 实操命令证据（raw 文件）

- 快速启动：
  - `pip install skyvern`
  - `skyvern quickstart`
- 运行与调试：
  - `skyvern run all`
  - `skyvern run server`
  - `skyvern run ui`
  - `skyvern status`
  - `skyvern stop all`
- 贡献者模式：
  - `uv sync --group dev`
  - `uv run skyvern quickstart`

## 本地仓库深度证据（clone + git）

- 最新提交：`2026-04-29T21:39:08-07:00 89400b0d fix(SKY-9352): copilot asks for sample value before testing parameterized workflows (#5733)`
- `git fetch --deepen=2000` 后统计：
  - 近 90 天提交数：`849`
  - 近 30 天提交数：`294`
- Tag 总量：`46`

## 工程治理信号（本地）

- `.github/workflows` 文件数：`14`
- 根目录存在：`CONTRIBUTING.md`、`pyproject.toml`

