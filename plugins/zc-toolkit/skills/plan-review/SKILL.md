---
name: "plan-review"
description: "从产品、工程、设计、DevEx 多个角度评审 Spec/Plan，发现单一视角容易遗漏的问题。"
---

# plan-review

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:plan-review`
- 兼容语义名：`zc:plan-review`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

需要在实现前评审已有 Spec、Plan 或关键方案时，读取 `skill:multi-perspective-review`。给出 `Verdict`、`Stop Gates`、`Implementation Tasks` 和 `Verification Gates`，让结论可以直接用于修订方案。

规格缺口回到 `command:spec`，任务拆解缺口回到 `command:task-plan`。仅评审的请求以报告收尾。方案通过且已获实现授权时，从当前计划进入 `command:task-plan` 或 `command:build`。
