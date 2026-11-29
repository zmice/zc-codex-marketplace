---
name: "retro"
description: "触发 Sprint 回顾，统计产出数据、总结决策效果、识别瓶颈、输出改进清单。"
---

# retro

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:retro`
- 兼容语义名：`zc:retro`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按 `skill:sprint-retrospective` 回顾指定周期、模块或事故。用可访问的任务记录、Git 和 CI 证据说明计划与实际结果的差异，把行动项交给明确的负责人或标为待认领。

缺少指标时标明缺口。若有跨任务复用的模式，可转 `command:learn` 评估证据、适用范围和保存目标。
