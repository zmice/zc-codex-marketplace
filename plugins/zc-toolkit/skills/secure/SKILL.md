---
name: "secure"
description: "对代码进行安全审计和加固，识别漏洞并提供修复方案。"
---

# secure

这是 Codex 的 command-alias skill。

使用方式：

- 在 Codex 中直接调用 `$zc-toolkit:secure`
- 兼容语义名：`zc:secure`（仅用于旧文档或跨平台说明，不是 Codex 原生命令）
- 正文指定当前步骤使用某个 skill 时，按宿主发现名读取其 SKILL.md 后执行；可选参考按需读取。

按 `skill:security-and-hardening` 审查指定模块、接口或改动。先定位信任边界、受保护的数据及现有控制。

例如审查支付回调时，核对签名验证及重复请求的处理。每项发现说明触发条件、影响、证据和修复办法；对无法验证的风险标明缺少的证据。
