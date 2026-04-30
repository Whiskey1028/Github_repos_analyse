# GitHub 研究归档（固化研究文档）

这个目录用于把你对不同 GitHub 仓库的“研究/尽调/评估”结果**标准化落盘**，便于复查、对比、复用。

## 目录约定

- `github_research/repos/<owner__repo>/`：每个仓库一个目录
- 每个仓库目录内固定文件（建议按用途分层更新）：
  - `00_meta.md`：基本信息与研究时间线
  - `report.md`：主报告（S/A/B/C + 加权总分 + 证据驱动发现）
  - `10_evidence/`：证据碎片（比如 `gh` 输出摘要、关键文件/链接）
  - `20_action_plan.md`：下一步行动清单（P0/P1/P2）
  - `99_notes.md`：你自己的补充、争议点、后续待办

## 固化流程（推荐）

1. 先用 `github-repo-evaluator` 生成一份标准化评估报告（S/A/B/C）。
2. 把生成报告对应的内容粘贴/替换到 `report.md`。
3. 把关键证据（`gh` 输出字段、关键配置文件路径、可复查链接）整理到 `10_evidence/gh_outputs.md`。
4. 把最终建议落到 `20_action_plan.md`（P0/P1/P2）。
5. 在 `github_research/INDEX.md` 增加一行索引（用于全局对比）。

## 命名规则

- 目录名：`owner__repo`（双下划线，避免和普通文件命名冲突）
- 例子：`mattpocock__skills`