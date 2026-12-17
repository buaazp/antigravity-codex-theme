# 安全策略 / Security Policy

## 支持版本 / Supported Versions

仅对最新发布的稳定版本提供安全修复。反馈前建议先更新到最新版本确认问题是否仍存在。

*Only the latest stable release receives security fixes. Please verify against the latest release first.*

## 安全边界 / Security Model

- 仅连接本机回环地址（`127.0.0.1`）的 Antigravity CDP 调试端口，不修改应用安装包。
- 本地状态栏指标与用量分析均在本机只读解析，不向外部上传对话内容、代码或账号凭证；可选 SSH Remote 功能仅对用户显式配置的主机别名执行只读脱敏统计。
- 在线自更新（`node install.mjs update`）会在应用前校验 `core/manifest.json` 的 SHA-256 哈希，并自动保留上一版本备份（`core.prev/`）。

*The plugin connects only to local `127.0.0.1` CDP endpoints, never patches the app bundle, keeps telemetry/analytics local and read-only, and verifies `core/manifest.json` SHA-256 hashes before applying updates.*

## 漏洞上报 / Reporting a Vulnerability

请**不要**在公开 Issue 中直接披露可被利用的安全漏洞细节。

请通过本仓库的 **Security → Advisories → Report a vulnerability**（GitHub Private Vulnerability Reporting）私密提交报告，并尽量附上：

- 影响版本（插件版本、Antigravity 版本、操作系统与 Node.js 版本）
- 复现步骤或最小验证用例
- 潜在影响说明（如有）

*Please do **not** report exploitable security vulnerabilities via public issues. Use **Security → Advisories → Report a vulnerability** in this repository and include affected versions, reproduction steps, and impact details.*
