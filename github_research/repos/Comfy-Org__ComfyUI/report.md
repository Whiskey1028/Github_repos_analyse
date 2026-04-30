### 仓库评估报告：Comfy-Org/ComfyUI（深度版）

#### 1) 结论（30 秒读完）
- **综合评级**：S
- **加权总分**：91/100
- **是否建议采用**：建议采用（生成工作流领域事实标准之一）；但若涉及闭源分发/商用集成，`GPL-3.0` 必须作为前置门槛处理
- **采用前置条件**：
  - 先完成许可证合规确认（特别是分发场景）
  - 先跑最小推理闭环，再决定是否引入自定义节点生态

#### 2) 评分总览（按权重）
- **活跃度（40%）**：98/100  
  `pushed_at=2026-04-30`，近 90 天提交约 `480`，近 30 天提交约 `111`
- **代码质量与安全性（30%）**：72/100  
  有 workflows/测试目录，但未见 `SECURITY.md`
- **社区影响力（20%）**：100/100  
  `stars=110,667`、`forks=12,913`，生态与用户规模很大
- **文档与合规（10%）**：95/100  
  `README`、`CONTRIBUTING`、`LICENSE(GPL-3.0)` 完整

#### 3) 关键发现（证据驱动）
- **优势**
  - 主仓活跃且版本节奏稳定（tag 约 `145`）
  - Python 主栈明确，官方 README 提供可执行安装与启动命令
  - 测试资产存在：`tests/`、`tests-unit/`，并给出 pytest 运行说明
  - CI 信号较好：`.github/workflows` 约 `22` 个
- **风险**
  - 许可证约束强：`GPL-3.0`
  - 未检测到 `SECURITY.md`，安全披露路径需要你在内部补齐策略
  - 高热项目 issue 体量大，集成前应按你依赖方向抽样核查

#### 4) 玩转指南（Cursor / Codex，可直接执行）

**路径 A：官方快速上手（最短）**

```bash
# 1) 安装 CLI（官方 README 提及）
pip install comfy-cli

# 2) 克隆仓库
git clone https://github.com/Comfy-Org/ComfyUI.git
cd ComfyUI

# 3) 安装依赖
pip install -r requirements.txt

# 4) 启动
python main.py
```

**路径 B：带测试的工程化上手（推荐给二开）**

```bash
git clone https://github.com/Comfy-Org/ComfyUI.git
cd ComfyUI

# 基础依赖
pip install -r requirements.txt

# 单元测试依赖
pip install -r tests-unit/requirements.txt
pip install pytest websocket-client==1.6.1

# 先跑轻量测试
pytest tests-unit/
```

**最小验收闭环（必须完成）**
1. `python main.py` 能稳定启动  
2. 至少完成 1 条你目标模型的端到端推理  
3. `pytest tests-unit/` 可运行并记录失败项  
4. 固化一份你的“模型+节点+参数”复现脚本

**生产前 4 项门槛**
1. 许可证合规确认（GPL-3.0）  
2. 推理节点与扩展节点白名单  
3. 运行环境隔离（容器/GPU 资源限制/文件权限）  
4. 依赖漏洞扫描与升级策略

#### 5) 适用性判断（结合用户用途）
- **适合做什么**
  - 图形化生成工作流编排
  - 作为内部图像生成引擎和节点生态底座
  - 做定制节点或自动化生成流水线
- **不适合做什么**
  - 不愿承担 GPL 合规成本的闭源分发产品
  - 期望“零运维、零依赖管理”的纯托管场景
- **替代方向**
  - 若许可证不匹配，优先选许可证更宽松的引擎并重做对标评估

#### 6) 下一步行动清单（可执行）
- **P0（本周）**：跑通最小推理闭环 + 完成 GPL 影响评估 + 固化复现步骤
- **P1（1-2 周）**：建立版本跟随策略（固定 tag）与节点白名单治理
- **P2（2-4 周）**：建设生产基线（容器化、权限最小化、扫描与回归）

