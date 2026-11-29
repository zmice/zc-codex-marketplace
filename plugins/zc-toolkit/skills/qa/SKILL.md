---
name: "qa"
description: "执行真实浏览器自动化 QA 测试，覆盖用户流程、交互、可访问性。"
---

# qa

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:qa`
- 兼容语义名：`zc:qa`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按 `skill:browser-qa-testing` 验证实际运行的页面。指定目标 URL 或项目已有启动入口、要验证的用户流程和预期结果。

例如验证结算页时，记录哪些操作成功、哪一步出现异常，以及相关控制台、网络或截图证据。需要只读设计点评时转 `skill:ui-ux-review`。
