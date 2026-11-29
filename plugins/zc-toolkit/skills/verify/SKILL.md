---
name: "verify"
description: "在声明工作完成、修复成立或结果通过前，按声明和风险核对当前验证证据。"
---

# verify

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:verify`
- 兼容语义名：`zc:verify`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

准备声明任务已完成、问题已修复或产物可交付时，读取 `skill:verification-before-completion`。可直接从已有产物或结果进入，按准备声明的范围、风险和项目门禁核对证据。

给出实际检查结果和仍待验证的范围。证据齐备后继续已授权的交付步骤。发现失败时，先确认具体失败及影响，再进入已授权的修复。仅验证的请求以结果和限制收尾。
