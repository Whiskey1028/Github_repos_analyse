# 证据与摘录（Evidence）

本页用于把“可复查”的关键信息集中到一起，避免报告正文里塞太多杂项。

## 1) 活跃度与时间线（本地 git 证据）

- 本地浅克隆并补深历史（用于避免 GitHub API 未登录限流影响）
- 最新提交时间（近似等同于 GitHub updatedAt 的时间近邻）：`2026-04-25T22:00:43+08:00`
- 提交量（按本地 `git log --since` 统计，单位：commit 数）：
  - 近 30 天：`9`
  - 近 90 天：`45`
  - 近 365 天：`288`
- Tag/Release 证据：
  - 本地 `git tag --list`：`0`（未发现 tags）
  - GitHub Releases/Tags 其他维度：未能通过 API 稳定确认（未登录 + 限流）

## 2) 仓库文件信号（文件存在性）

- `.pre-commit-config.yaml`：存在
- `pyproject.toml`：存在
- `mypy.ini`：存在
- `tests/`：存在
- `test/`：存在
- `.github/workflows/`：存在（仅发现 `deploy.yml`，偏文档/站点部署）
- `.editorconfig`：未发现
- `SECURITY.md`：未发现
- `CODEOWNERS`：未发现
- `CODE_OF_CONDUCT.md`：未发现
- `CONTRIBUTING.md`：未发现
- `CHANGELOG.md`：未发现

## 3) 安全风险证据（只写证据，不扩散敏感值）

- 发现高敏感字段/参数在代码配置中以“明文 token/url 参数字符串”的形式出现：
  - `config/xhs_config.py`：存在 `xsec_token` 参数值出现在拼接/配置 URL 字符串里（高敏信息外置化不足）
  - 相关调用位置：`store/xhs/_store_impl.py`、`store/xhs/__init__.py`
- 安全模式扫描（本地 rg）：
  - 未发现典型的私钥/平台凭证格式（例如 `-----BEGIN PRIVATE KEY`、`ghp_...`、`AKIA...` 等模式）
  - 但“token 字符串出现在配置文件”仍属于高风险信号（建议按“敏感信息外置化”处理）

## 4) 合规证据

- `LICENSE`：存在，内容为“NON-COMMERCIAL LEARNING LICENSE 1.1”（非商业学习许可，存在使用边界）

## 5) 文档与构建/发布信号

- `.github/workflows/deploy.yml`：VitePress 构建并部署到 GitHub Pages（workflow 内含 `npm ci`、`npm run docs:build` 等步骤）
- `README.md`：存在（并存在 `README_en.md` / `README_es.md` 多语言版本）