# 证据与摘录（Evidence）

## 1) GitHub API 基础信息（快照）
- `full_name`: `Comfy-Org/ComfyUI`
- `created_at`: `2023-01-17T03:15:56Z`
- `updated_at`: `2026-04-30T02:12:17Z`
- `pushed_at`: `2026-04-30T02:01:41Z`
- `default_branch`: `master`
- `archived`: `false`
- `primary_language`: `Python`
- `homepage`: `https://www.comfy.org/`
- `has_discussions`: `true`
- `stargazers_count`: `110667`
- `forks_count`: `12913`
- `watchers_count`: `110667`
- `open_issues_count`: `4007`
- `license.spdx_id`: `GPL-3.0`

## 2) 维护/社区样本（仅第 1 页）
- `release_count_page1`: `>=100`
- `contributors_count_page1`: `>=100`
- `closed_pr_count_page1`: `>=100`

## 3) 关键文件信号（contents API）
- `README.md`: 存在
- `LICENSE`: 存在
- `SECURITY.md`: 未检测到
- `.github/workflows`: 存在

## 4) 本地仓库深度证据（clone + git）

- 最新提交：`2026-04-29T19:37:30-04:00 a164c82 Add high quality preview support for Flux2 latents (#13496)`
- `git fetch --deepen=2000` 后统计：
  - 近 90 天提交数：`480`
  - 近 30 天提交数：`111`
- Tag 总量：`145`

## 5) 工程与测试信号（本地文件）

- `.github/workflows` 文件数：`22`
- `.github` 下存在：`ISSUE_TEMPLATE`、`PULL_REQUEST_TEMPLATE`
- 根目录存在：`CONTRIBUTING.md`、`requirements.txt`、`pyproject.toml`
- 测试目录存在：`tests/`、`tests-unit/`
- 测试文档命令：
  - `pytest tests/inference`
  - `pytest tests-unit/`

## 6) 可执行上手命令（来自 README）

- `pip install comfy-cli`
- `pip install -r requirements.txt`
- `python main.py`

> 说明：API 第 1 页计数达到 100 仅表示“至少 100”，非全量统计。

