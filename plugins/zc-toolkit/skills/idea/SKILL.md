---
name: "idea"
description: "只有初步点子，需要探索产品方向、界定值得解决的问题或设计最小验证行动时使用。"
---

# idea

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:idea`
- 兼容语义名：`zc:idea`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

用户只有初步点子，想探索值得尝试的方向时，调用 `skill:idea-refine`。复用已知的用户、目标和约束，交付问题陈述、推荐方向和最小验证行动。

已有产品方向，需要划定范围、优先级或验收时，进入 `command:product-analysis`。目标明确但有具体设计路线待选时，进入 `skill:brainstorming-and-design`。用户要求把已定方向写成规格时，直接进入 `command:spec`。
