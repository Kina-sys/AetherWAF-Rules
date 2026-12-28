# AetherWAF-Rules

AetherWAF 的版本化载荷防护规则库分发仓库。保持现有 AetherWAF Lite 规则引擎与 V1 自建规则包兼容。

## 规则库状态

当前最新发行： [2026.12.29.1 观察规则包](releases/2026.12.29.1/payload-rules.json)（1 条，默认禁用、仅观察）。请先阅读 [版本变更](releases/2026.12.29.1/CHANGELOG.md) 和 [清单](releases/2026.12.29.1/manifest.json)。此版本仅通过受控合成场景的兼容性与观察信号验收，并非完整漏洞修补。请勿将未验收的内容导入生产 WAF。

## 发行约定

每个经审核的正式版本包含：

- `releases/<version>/payload-rules.json`：兼容 `aetherwaf-payload-rules` V1 的增量自建规则包。
- `releases/<version>/manifest.json`：版本、兼容范围、规则数量、文件摘要与验收状态。
- `releases/<version>/CHANGELOG.md`：规则变化、适用范围、撤回或替换提示。
- `latest.json`：只指向已验收的正式发行版。

规则 ID 保持稳定；重复导入优先采用 `skip`，避免覆盖各实例的本地启停及分值。正式导入前应核对目标版本及规则适用条件；管理端导入可能触发发布流程，应先在隔离 WAF 验证与备份。

此仓库不包含原始 PoC、客户请求、密钥或生产配置。

项目：[AetherWAF](https://github.com/Kina-sys/AetherWAF)
