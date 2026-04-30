# 下一步行动清单

## P0（必须）
- 按官方 CLI 路径完成最小可运行闭环：`onboard -> gateway -> message -> agent`
- 运行 `openclaw doctor` 并清零高优先级告警
- 固化安全基线：DM policy=pairing、allowlist 收敛、non-main sandbox

## P1（建议）
- 选择一个主通道（如 Telegram 或 Slack）做 20-50 条真实任务回归
- 建立“失败样本清单”：鉴权失败、通道中断、工具调用超时、提示注入防护

## P2（可选）
- 做内部封装层：配置模板、策略校验、审计日志
- 再接入第二通道，并复用同一套回归标准

