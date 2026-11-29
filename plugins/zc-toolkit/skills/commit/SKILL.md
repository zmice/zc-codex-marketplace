---
name: "commit"
description: "引导规范化 Git 提交，确保原子提交、描述性消息和提交前检查。"
---

# commit

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:commit`
- 兼容语义名：`zc:commit`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按 `skill:git-workflow-and-versioning` 组织提交。先核对 staged diff 的归属与边界，按仓库约定生成说明。混有无关改动时给出拆分方案，保留用户暂存状态。

只要求检查 staged 变更或起草消息时，交付审查结果或消息。已授权提交时，运行项目要求的检查，提交验证过的范围并回报提交标识。
