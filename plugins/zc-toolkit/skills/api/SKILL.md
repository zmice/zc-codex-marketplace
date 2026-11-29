---
name: "api"
description: "设计和审查 API 接口，确保一致性、易用性和向后兼容性。"
---

# api

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:api`
- 兼容语义名：`zc:api`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按 `skill:api-and-interface-design` 设计或审查接口。先定位调用方、请求和响应契约、错误语义及兼容要求。

设计任务给出接口签名、必要的字段说明和一组请求/响应示例，沿用项目已有的在线接口文档约定。审查已有接口时，按调用方影响列出问题和依据。
