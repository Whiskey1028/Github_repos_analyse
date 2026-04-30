# 证据与摘录（Evidence）

- `pushed_at`: `2026-04-30T02:30:49Z`
- `stars`: `22017`
- `forks`: `3079`
- `watchers`: `22017`
- `open_issues_count`: `218`
- `license.spdx_id`: `MIT`
- `language`: `Python`
- `has_discussions`: `true`

样本（第 1 页）：
- `release_count_page1`: `100`
- `contributors_count_page1`: `100`
- `open_pr_count_page1`: `56`
- `closed_pr_count_page1`: `100`

文件信号：
- `README.md`: 存在
- `LICENSE`: 存在
- `SECURITY.md`: 未检测到
- `.github/workflows`: 存在

README 实操命令信号：
- `pip install deepagents`
- `uv add deepagents`
- `curl -LsSf https://raw.githubusercontent.com/langchain-ai/deepagents/main/libs/cli/scripts/install.sh | bash`

本地仓库深度证据（clone + git）：
- 最新提交：`2026-04-30T01:50:47-04:00 419d46b3 fix(ci): retry release-branch lockfile push on rejection (#3042)`
- `git fetch --deepen=2000` 后统计：
  - 近 90 天提交数：`1250`
  - 近 30 天提交数：`372`
- Tag 总量：`101`

工程治理信号（本地）：
- `.github/workflows` 文件数：`25`
- 根目录存在：`README.md`、`LICENSE`

