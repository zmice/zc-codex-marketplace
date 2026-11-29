---
name: "careful"
description: "启用 Careful 模式，在执行高风险操作前说明影响，并核对用户授权。"
---

# careful

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:careful`
- 兼容语义名：`zc:careful`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按当前会话可发现的名称读取 `safety-guardrails`，以 `Careful` 模式继续原任务。

如果该 skill 无法读取，说明能力降级。对高风险操作先说明目标、影响范围、可逆性和可行的低风险做法。已有明确授权且覆盖这次具体操作时直接按授权继续，否则只暂停该操作，等待确认。其他已授权步骤继续。
