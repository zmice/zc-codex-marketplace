---
name: "quality-review"
description: "审查指定行、文件或整组代码变更，按实际覆盖范围报告发现；合并评估需核对整组 diff、风险与验证证据。"
---

# quality-review

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:quality-review`
- 兼容语义名：`zc:quality-review`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

已有变更需要审查时，读取 `skill:code-review-and-quality`。用用户指定的文件、提交或 diff 定位审查范围，按任务要求给出局部发现或合并评估。

先报告有位置和影响证据的发现，再给出结论和证据缺口。仅审查的请求以报告收尾。已授权修复的发现进入 `skill:review-response-and-resolution`；审查收敛后按交付声明进入 `command:verify`。
