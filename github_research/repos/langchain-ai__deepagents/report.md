### 仓库评估报告：langchain-ai/deepagents（深度版）

#### 1) 结论（30 秒读完）
- **综合评级**：S
- **加权总分**：90/100
- **是否建议采用**：建议采用（作为通用 agent harness 的优质底座）
- **采用前置条件**：
  - 生产使用时把权限控制落实在工具/沙箱层，不依赖模型自律

#### 2) 评分总览（按权重）
- **活跃度（40%）**：100/100  
  `pushed_at=2026-04-30T02:30:49Z`，PR/release/contributor 样本强
- **代码质量与安全性（30%）**：72/100  
  README 明确安全模型，且发布/协作信号强；但 `SECURITY.md` 仍缺失
- **社区影响力（20%）**：93/100  
  `stars=22,017`、`forks=3,079`
- **文档与合规（10%）**：95/100  
  快速上手、CLI、FAQ、安全说明完整

#### 3) 关键发现（证据驱动）
- **优势**
  - 开箱即用能力明确：planning/filesystem/shell/sub-agent/context 管理一体化
  - 上手成本低：`pip install deepagents` 或 `uv add deepagents`
  - CLI 路径完善，支持 headless 与 TUI
  - MIT 许可证友好
- **风险**
  - 仓库安全模型是“trust the LLM”，边界要靠你自己定义工具权限
  - `SECURITY.md` 未发现，生产场景建议自建披露与响应机制

#### 4) 玩转指南（Cursor / Codex，可直接执行）

**路径 A：Python 最小接入**

```bash
pip install deepagents
# 或
uv add deepagents
```

```python
from deepagents import create_deep_agent

agent = create_deep_agent()
result = agent.invoke({
    "messages": [{"role": "user", "content": "Research LangGraph and write a summary"}]
})
print(result)
```

**路径 B：CLI 一键安装**

```bash
curl -LsSf https://raw.githubusercontent.com/langchain-ai/deepagents/main/libs/cli/scripts/install.sh | bash
```

**最小验收闭环**
1. 跑通 1 个 research 任务（可写入文件）  
2. 跑通 1 个 shell/文件工具任务（验证权限边界）  
3. 验证超长输出是否落文件并可追踪  
4. 记录失败场景（工具超时/上下文截断）

#### 5) 下一步行动清单
- **P0**：跑通最小任务闭环并建立工具权限白名单
- **P1**：增加沙箱与审计（命令白名单、文件路径限制、日志追踪）
- **P2**：沉淀内部 harness 模板 + 回归任务集

