# 2026.12.29.1 — 首版观察规则包

- 新增 INTD67EEAD77EB1E：CVE-2026-123790（ComfyUI-Easy-Use）。参考 CrowdSec Hub 同一 URI 的两项检测条件，转换为 AetherWAF 可识别的规范化 URI 观察信号。
- 这是有限覆盖的防御性观察规则，并不是完整漏洞虚拟补丁。默认禁用且仅观察，需结合受影响产品、真实业务样本和部署版本复核后，由本地管理员决定启用；不得作为厂商修补或访问控制替代。
- 验收：真实 OpenResty 1.25.3.1 / PCRE 8.45 编译；工作台两个合成正例、四个合成反例；实际隔离 HTTP 测试正常与观察命中均回源 200，命中记录观察事件，三个反例未记录该事件；原有 V1 导入器内存数据库首次导入及重复 skip 保持本地分值通过。
- 兼容基线：AetherWAF main `22e8fce6d62b89b23de7a015db9776da39abe666`。其他版本、生产发布和现场误报率尚未验证。
- 来源： [CERT/CC VU#944667](https://kb.cert.org/vuls/id/944667)，[GitHub Advisory](https://github.com/advisories/GHSA-25xv-w465-qr9f)，[CrowdSec Hub 固定版本](https://github.com/crowdsecurity/hub/blob/123e60cea432bae061a06a710663aa0e8cb9607b/appsec-rules/crowdsecurity/vpatch-CVE-2026-123790.yaml)。CrowdSec Hub MIT 许可证见 THIRD-PARTY-NOTICES.txt。
