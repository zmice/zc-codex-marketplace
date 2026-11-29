---
name: "migrate"
description: "规划和执行代码迁移或 API 废弃，确保平滑过渡，不破坏现有功能。"
---

# migrate

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:migrate`
- 兼容语义名：`zc:migrate`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按 `skill:deprecation-and-migration` 处理接口废弃、框架升级或数据迁移。先确定新旧契约、受影响调用方和兼容窗口。

请求迁移方案时交付分步迁移、验证与回退条件。已授权实施时按阶段验证新旧路径，在调用方迁移和下线条件满足后处理旧实现。
