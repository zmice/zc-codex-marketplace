---
name: "ci"
description: "搭建或优化 CI/CD 管道，配置质量门禁、自动化测试和部署策略。"
---

# ci

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:ci`
- 兼容语义名：`zc:ci`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按 `skill:ci-cd-and-automation` 配置项目流水线。先找现有 CI 文件、项目测试命令和需要覆盖的风险。

例如给支付模块增加数据库集成测试时，先验证该模块的测试命令，再接入相应 CI 作业。保留项目已有强制门禁，按变更影响决定是否增加集成、端到端、安全或部署步骤。已有流水线失败且目标只是修复时，从 `command:debug` 复现失败。
