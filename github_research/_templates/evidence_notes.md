# 证据与摘录（Evidence）

用于把“可复查”的信息集中到一个地方，避免报告正文里塞一堆杂项。

建议按以下分类填：

## 1) `gh` 拉取字段摘录（优先）
- repos/owner/repo 信息（licenseInfo, updatedAt, isArchived, stargazerCount 等）
- releases / issues / pulls / commits 摘录（用关键数量与时间窗）

## 2) 仓库文件信号
- `.editorconfig` / lint / format 配置是否存在
- `test/`、`tests/` 是否存在
- `.github/workflows/` 是否存在（CI）
- `SECURITY.md`、`CODEOWNERS`、`LICENSE` 是否存在
- `README.md` / `CONTRIBUTING.md` 是否齐全

## 3) 安全风险证据（只写证据，不扩散敏感内容）
- 依赖风险（Dependabot / alerts 的可见证据）
- 机密泄漏位置（仅写文件路径与类型，不粘贴真实 key/value）

## 4) 链接清单（可追溯）
- 关键 issue/pull/release 链接
- 关键文档文件路径

