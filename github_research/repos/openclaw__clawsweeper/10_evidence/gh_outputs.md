# 证据与摘录（Evidence）

## 1) GitHub API 摘录
- `full_name`: `openclaw/clawsweeper`
- `default_branch`: `main`
- `created_at`: `2026-04-23T22:14:49Z`
- `updated_at`: `2026-04-30T02:09:06Z`
- `archived`: `false`
- `license`: `MIT`
- `primary_language`: `JavaScript`
- `stargazers_count`: `1343`
- `forks_count`: `144`
- `watchers_count`: `1343`
- `open_issues_count`: `0`

补充 API（轻量样本）：
- `release_count_page1`: `0`
- `contributors_count_page1`: `9`
- `open_pr_count_page1`: `0`
- `closed_pr_count_page1`: `19`
- `open_issues_page1_total`: `0`
- `open_issues_only_page1`: `0`
- `closed_issues_page1_total`: `21`
- `closed_issues_only_page1`: `2`

## 2) 本地 git 信号（/tmp/clawsweeper_eval）
- `last_commit`: `2026-04-30T02:09:03Z`
- `commits_30`: `>=301`（当前本地补深历史窗口上限）
- `commits_90`: `>=301`
- `commits_365`: `>=301`
- `tag_count`: `0`

## 3) 仓库文件与工作流信号
- 存在：`README.md`、`CHANGELOG.md`、`LICENSE`、`package.json`、`pnpm-lock.yaml`、`src/`、`test/`、`tsconfig.json`
- 存在：`.github/workflows/`（含 `ci.yml`、`sweep.yml`、`commit-review.yml`、多条 repair 相关 workflow）
- 未见（本地快速信号）：`SECURITY.md`、`CODEOWNERS`

## 4) 安全扫描（模式匹配）
- 常见硬编码密钥模式扫描结果：`no_secret_pattern_matches`
- 说明：该结果仅代表“未命中当前正则口径”，不代表绝对无风险

