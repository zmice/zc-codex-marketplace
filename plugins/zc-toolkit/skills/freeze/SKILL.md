---
name: "freeze"
description: "启用 Freeze 模式，在当前会话内保护指定文件、目录或 glob，防止误改。"
---

# freeze

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:freeze`
- 兼容语义名：`zc:freeze`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按当前会话可发现的名称读取 `safety-guardrails`，以 `Freeze` 模式保护指定文件、目录或 glob。

如果该 skill 无法读取，说明只能在当前会话遵守冻结。记录已明确的冻结范围，每次写、删、移动或运行生成命令前核对直接和间接影响，直到用户明确解除或调整范围。范围不清楚时，只暂停可能触及待保护范围的写操作，继续已授权的只读核查和其他工作。
