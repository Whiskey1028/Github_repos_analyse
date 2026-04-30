### 仓库评估报告：mattpocock/skills

#### 1) 结论（30 秒读完）

- **综合评级**：S
- **加权总分**：86/100
- **是否建议采用**：建议（用于 Cursor/Codex 工作流/技能学习；若用于企业生产流程，建议先做一次内部安全与权限审查）
- **采用前置条件**（如有）：
  - 在目标工程仓库运行 `/setup-matt-pocock-skills`，把 issue tracker / triage labels / `CONTEXT.md` 对齐好
  - 把它当“工作流资产”而不是“可编译/可发布的软件依赖”
  - 如涉及自动化执行（尤其 git 操作），允许你在本地/沙箱先跑通验证

#### 2) 评分总览（按权重）

- **活跃度（40%）**：88/100
- **代码质量与安全性（30%）**：87/100
- **社区影响力（20%）**：80/100
- **文档与合规（10%）**：90/100

#### 3) 关键发现（证据驱动）

- **优势**：
  - 维护活跃：latest commit `2026-04-29`；近 30 天提交约 `38`、近 90 天约 `59`（GitHub commits API 估算）
  - 响应节奏快：近 180 天 closed PR 约 `41` 个，平均耗时约 `3.15` 天（按 PR 的 created_at/closed_at）
  - 社区影响力强：Stars `40277`、Forks `3156`、Watchers `341`
  - 工作流结构化：`.claude-plugin/plugin.json` 明确列出本技能集合，并与 `skills/**/SKILL.md` 对齐（用于 `/setup-matt-pocock-skills` 初始化上下文）
  - 安全边界明确：存在 `.out-of-scope/question-limits.md`（grilling hard limits），并提供危险 git 操作 guardrails 的技能（`git-guardrails-claude-code`）
- **风险**：
  - Release/Tag 体系弱：GitHub Releases 为 `0`、Tags 为 `0`（版本节奏主要靠提交与 PR/issue 闭合速度支撑）
  - 维护者集中度较高：contributors 估算约 `2` 人（单点风险需要你结合企业流程做“最小验证”）
  - 非传统代码库：缺少 `.github/workflows`/测试目录（但已按 Skill-Collection 类型对质量评分做了适配；如果你期待传统 CI/测试保障仍需自建验证）
  - 未检索到标准工程配套文档：例如 `CONTRIBUTING.md`/`CHANGELOG.md`（本仓库更偏工作流与技能说明）

#### 4) 分项细评（可复查）

按评分细则逐项给出：分数、理由、证据、改进建议。

- **活跃度（88/100，40%）**
  - 提交连续性：近 30d 提交约 `38` 次、近 90d 约 `59` 次（GitHub commits API 估算），最新提交 `2026-04-29`
  - 维护节奏：Releases/Tags 为 `0`，但 PR/issue 的闭合节奏支撑持续维护
  - Issue/PR 处理速度（近似）：近 90d issue（不含 PR）close ratio 约 `0.89`
- **代码质量与安全性（87/100，30%）**
  - 项目类型：Skill-Collection（有 `.claude-plugin/plugin.json` 与 `skills/**/SKILL.md`）
  - 质量保障映射（按最新体系）：用“技能结构完整性与安全边界”替代传统测试/CI 的硬惩罚
  - 安全治理证据：`.out-of-scope/question-limits.md` + 危险 git 操作 guardrails（如 `git-guardrails-claude-code`）
- **社区影响力（80/100，20%）**
  - 规模指标：Stars `40277`、Forks `3156`、Watchers `341`
  - 贡献者多样性：contributors 估算约 `2`（维护稳定性需要你在企业场景做最小验证）
- **文档与合规（90/100，10%）**
  - README：提供清晰 Quickstart（npx 安装 + `/setup-matt-pocock-skills`）
  - 许可证：LICENSE 为 MIT（`license_spdx=MIT`）
  - 领域语汇与一致性：`CONTEXT.md` 与多技能工作流强约束，提升长期可复用性

#### 5) 玩转指南（Cursor / Codex）

把它当作“工程实践工作流库”，而不是软件库依赖。
最省时间的路线是：先装（装插件/技能）→ 再初始化当前项目仓库（让它知道 issue tracker/triage labels/领域语汇）→ 再按你要做的事情选对应 `/命令`。

1. 在终端安装技能包（只做一次）
  - `npx skills@latest add mattpocock/skills`
2. 进入你要工作的“目标工程仓库”并初始化（只做一次/每个仓库一次）
  - 在目标仓库对话里运行：`/setup-matt-pocock-skills`
  - 它会引导你选择 issue tracker（GitHub/Linear/local markdown 等）、triage label 词表、以及 `CONTEXT.md`/`docs/adr` 的布局方式
3. 开始用“最常见的 4 条命令闭环”
  - 写改动前对齐需求与术语：`/grill-with-docs`
  - 把计划拆成可落地 issue：`/to-issues`
  - 写代码走 red-green-refactor：`/tdd`
  - 卡 bug 时用可验证诊断闭环：`/diagnose`
4. 其他常用命令（按场景）
  - Issue 流程治理：`/triage`
  - 重构/架构提深：`/improve-codebase-architecture`
  - 扩大理解/定位全局上下文：`/zoom-out`
  - 防止危险 git 命令：`/git-guardrails-claude-code`

实战小抄（你可以直接照着用）：  
“我要加功能 X → 先 `/grill-with-docs` 把分支边界问清 → 再 `/to-issues` 拆 vertical slices；每个 slice 用 `/tdd` 一轮推进；如果某个 slice 失败，用 `/diagnose` 把反馈回路做出来。”

#### 6) 适用性判断（结合用户用途）

- **适合做什么**：
  - 工程工作流（TDD/诊断/架构改进/拆 issue）学习与复用
- **不适合做什么**：
  - 直接当作软件库依赖（该仓库是“技能集合”，不是可发布的产品代码）
- **替代方案建议**（可选，1-3 个方向即可）：
  - 待填写

#### 7) 下一步行动清单（可执行）

- **P0（必须）**：
  - 按“玩转指南”在一个目标工程仓库跑通：`/setup-matt-pocock-skills` → `/grill-with-docs` → `/to-issues` → `/tdd`（至少一条完整闭环）
  - 把关键 GitHub 指标/证据（提交量、contributors、stars、PR 闭合节奏）落到 `10_evidence/gh_outputs.md`
  - 将最终 S/A/B/C 与加权分落到本页（当前已给出，但建议你在企业场景再复核一次）
- **P1（建议）**：
  - 如要在企业流程使用，重点做一次 prompt 安全与权限边界复核（尤其自动化执行/危险 git 命令路径），并在本地/沙箱先跑通
- **P2（可选）**：
  - 待填写