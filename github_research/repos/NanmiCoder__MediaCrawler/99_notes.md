# 额外补充与待办（Notes）

## 本次评估的限制（重要）

- 未登录 GitHub API 时遇到 403 rate limit，因此：
  - 社区规模指标（Stars/Forks/Watchers）
  - issue/PR close ratio 与平均处理时长
  - releases/tags 的 GitHub 侧确认
  均无法从 API 稳定抽取；因此社区与活跃度部分按“本地 git + 仓库文件信号”做了保守估计。

## 安全边界争议点

- `config/xhs_config.py` 中出现 `xsec_token` 参数值并嵌入 URL 字符串。
  - 即使它在仓库中被标注为“配置示例”，也被视为高敏感信息外置不足。
  - 建议在复用/二开前做一次“敏感 token 移出 + 运行时注入”的安全改造，并评估是否需要对相关平台 token 的使用边界合规。

## 下一步（如果你要我继续补全）

- 你如果允许（可登录/或提供 GitHub API token），我可以补抓：
  - Stars/Forks/Watchers、release/tags 频率
  - issue/PR 的数量与 close ratio（并更新评分细节）