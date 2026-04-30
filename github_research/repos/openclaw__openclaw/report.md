### 仓库评估报告：openclaw/openclaw（深度版）

#### 1) 结论（30 秒读完）

- **综合评级**：S
- **加权总分**：95/100
- **是否建议采用**：建议采用（个人 AI 助手赛道的头部开源项目）；建议以“最小闭环 + 安全边界先行”的方式落地，而非一次性全量接入

#### 2) 评分总览（按权重）

- **活跃度（40%）**：100/100  
近 90 天提交约 `30,293`，近 30 天提交约 `14,672`，版本标签总量 `148`
- **代码质量与安全性（30%）**：85/100  
有 `SECURITY.md`、`CODEOWNERS`、`dependabot.yml`、`codeql` 与大量工作流（约 40 个）
- **社区影响力（20%）**：100/100  
`stars=366,409`、`forks=75,167`、`watchers=366,409`
- **文档与规范（10%）**：95/100  
`README`、`LICENSE(MIT)`、`CONTRIBUTING.md`、官方文档入口完整

#### 3) 关键发现（证据驱动）

- **优势**
  - 社区与生态势能极强，文档覆盖从入门到安全、平台接入、运维
  - CLI 路径清晰：安装后可直接 `openclaw onboard --install-daemon`
  - 源码开发路径成熟：`pnpm install -> pnpm openclaw setup -> pnpm gateway:watch`
- **风险**
  - 这是“高复杂度 + 多渠道 + 多扩展”的平台型仓库，配置与权限边界是主要风险，不是功能缺失
  - `open_issues_count=6899`，需要按你目标场景做子域抽样（例如 WhatsApp/Telegram/Slack 某一条链路）
  - 默认能力较强，生产前必须先做 DM/allowlist/sandbox 策略收敛

#### 4) 玩转指南（Cursor / Codex，可直接执行）

**路径 A：先用官方 CLI 跑通（最快）**

```bash
# 1) 安装
npm install -g openclaw@latest

# 2) 初始化（推荐）
openclaw onboard --install-daemon

# 3) 启动网关（观察日志）
openclaw gateway --port 18789 --verbose

# 4) 发送一条消息做烟雾测试
openclaw message send --target +1234567890 --message "Hello from OpenClaw"

# 5) 直接让 agent 跑一条任务
openclaw agent --message "Ship checklist" --thinking high
```

**路径 B：从源码进入（适合 Cursor/Codex 二开）**

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
pnpm openclaw setup
pnpm ui:build
pnpm gateway:watch
```

**最小验收清单（做完这 4 条再谈扩展）**

1. `openclaw doctor` 无高危告警
2. 网关可稳定启动并持续运行（5-10 分钟无异常重启）
3. 至少 1 个真实通道成功收发消息
4. agent 可完成 1 条你的真实任务（不是 demo 文案）

**上线前安全收敛（必须）**

1. DM 策略先保持 pairing（不要直接 open）
2. 明确 allowlist；先小范围白名单
3. 非 main 会话启用 sandbox（`non-main`）
4. 仅开放必要工具，默认拒绝浏览器/外部动作能力

#### 5) 适用性判断（结合你的场景）

- **适合做什么**
  - 构建个人 AI 助手中枢（多渠道接入、统一控制面）
  - 做本地优先的 agent 编排与消息分发
  - 在 Cursor/Codex 协同下二次开发扩展能力
- **不适合做什么**
  - 希望“一键零配置、纯托管、无运维”的团队
  - 对安全边界不愿投入治理成本的场景
- **替代方向（按需求）**
  - 只做聊天编排：选择更轻量的单通道框架
  - 只做企业内部自动化：优先 workflow/agent 平台产品

#### 6) 下一步行动清单（可执行）

- **P0（本周）**：按“路径 A”跑通 + 完成最小验收清单 + 固化一份你自己的 `openclaw.json` 基线
- **P1（1-2 周）**：只接入 1 个主通道，围绕真实任务做 20-50 条对话回归样本
- **P2（2-4 周）**：按模块拆出内部封装层（通道适配、策略校验、审计日志），再扩展第二通道

