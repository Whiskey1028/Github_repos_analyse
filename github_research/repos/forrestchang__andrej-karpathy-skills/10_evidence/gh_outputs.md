# 证据与摘录（Evidence）

## 1) GitHub API 快照（2026-04-30）

- `full_name`: `forrestchang/andrej-karpathy-skills`
- `default_branch`: `main`
- `created_at`: `2026-01-27T03:53:13Z`
- `updated_at`: `2026-04-30T07:36:45Z`
- `pushed_at`: `2026-04-20T10:05:04Z`
- `archived`: `false`
- `license.spdx_id`: `null`（API 未识别到标准 LICENSE 文件）
- `stars`: `101115`
- `forks`: `9912`
- `watchers`: `101115`
- `open_issues_count`: `77`
- `has_discussions`: `false`

样本（API 第 1 页）：
- `release_count_page1`: `0`
- `contributors_count_page1`: `7`
- `open_pr_count_page1`: `48`
- `closed_pr_count_page1`: `28`

## 2) 本地仓库证据（clone + git）

克隆位置（保留不删）：
- `/Users/whiskey/Projects/Github/AI_Skills/forrestchang__andrej-karpathy-skills`

本地 git 统计：
- 最新提交：`2026-04-20T18:05:04+08:00 2c60614 Sync Chinese README with English version (add Cursor section) (#95)`
- 近 30 天提交数：`1`
- 近 90 天提交数：`1`
- 近 180 天提交数：`28`
- Tag 总量：`0`

## 3) 仓库结构信号（Skill-Collection / 规则资产）

关键入口文件存在：
- `README.md`、`README.zh.md`
- `CURSOR.md`
- `CLAUDE.md`
- `.claude-plugin/plugin.json`
- `skills/karpathy-guidelines/SKILL.md`
- `.cursor/rules/karpathy-guidelines.mdc`（`alwaysApply: true`）

关键治理/合规文件缺失（本地文件信号）：
- `LICENSE*`: **未发现**
- `SECURITY.md`: **未发现**
- `CONTRIBUTING.md`: **未发现**
- `.github/workflows/**`: **未发现**

## 4) 可执行安装/迁移步骤证据（来自 README/CURSOR.md）

- Claude Code 插件路径：
  - `/plugin marketplace add forrestchang/andrej-karpathy-skills`
  - `/plugin install andrej-karpathy-skills@karpathy-skills`
- CLAUDE.md（按项目）：
  - `curl -o CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md`
- Cursor（推荐）：
  - 复制 `.cursor/rules/karpathy-guidelines.mdc` 到目标项目的 `.cursor/rules/`

