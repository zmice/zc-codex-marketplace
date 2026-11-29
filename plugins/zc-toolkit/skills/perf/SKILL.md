---
name: "perf"
description: "分析代码性能瓶颈并提供优化方案，从测量开始，用数据驱动优化决策。"
---

# perf

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:perf`
- 兼容语义名：`zc:perf`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按 `skill:performance-optimization` 分析或优化性能。先明确慢在哪条用户路径、负载规模和可重复的度量方法。

例如排查五十万行数据下的订单列表延迟，先用代表性输入测量基线并定位耗时。修复后用相同条件对比；只做分析时交付瓶颈证据和候选改法。
