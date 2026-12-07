# 评测场景

这些场景用来验证 `sunp-code-write` 是否按预期工作：只在显式调用时执行、按用户明确需求写代码、风格规则从 `sunp-code-style` 读取、不做需求澄清、不另做实测步骤。场景中的 `files` 是占位路径，替换为真实样例仓库后才能运行评测。目前没有内置运行器，按下列步骤人工或自建脚本核验。

## 用法

1. 在 `scenarios.json` 的 `files` 字段填入对应的样例仓库路径。
2. 不加载 skill，让 AI 直接执行 `query`，记录失败项作为基准。
3. 显式调用 `/sunp-code-write` 后重跑同一 `query`，逐条对照 `expected_behavior`。
4. `skills` 为空的场景检验「不自动触发」：不调用 skill，直接执行 `query`，期望模型不套用本 skill 的流程。
5. 只把能稳定复现的行为写回 skill；改动后重跑全部场景，确认没有回退。
