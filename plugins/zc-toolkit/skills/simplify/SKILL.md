---
name: "simplify"
description: "分析代码并进行简化重构，降低复杂度，提升可读性和可维护性。"
---

# simplify

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:simplify`
- 兼容语义名：`zc:simplify`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按 `skill:code-simplification` 简化指定代码，同时保留调用方依赖的行为。先确定要解决的阅读或维护问题，以及能够观察行为的测试。

例如整理重复的折扣计算时，核对分支条件、边界和错误行为；仅在这些语义一致时合并。只要求分析时交付候选改法及权衡。
