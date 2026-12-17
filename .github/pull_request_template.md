<!--
PR 约定 / Guidelines:
- 优先聚焦单一真实问题，控制改动面与维护成本，避免在一个 PR 中混杂大范围重构或低收益微优化。
- 坚持纯本地、轻量级 UI / CDP 层定位（不引入周期性外部联网、第三方账号/凭证、宿主代理或 Language Server 越层逻辑）。
- Please keep PRs focused on a single real issue with minimal maintenance surface (pure local UI/CDP scope).
-->

## 改动说明 / Summary

- **关联 Issue / Related Issue**: <!-- 可选，例如 Fixes #123 / Optional -->
- **问题与必要性 / Problem & Why**:
- **改动内容 / Changes**:

## 验证方式 / Verification

- **测试环境 / Environment** (OS / Node.js / Antigravity):
- **已运行命令 / Commands**:

## 提交前自查 / Checklist

- [ ] 若改动 `core/`，已运行 `node install.mjs build-manifest` 同步 `core/manifest.json`，且改动文件保持 LF 换行（无 CRLF） / Ran `node install.mjs build-manifest` for `core/` changes with LF line endings
- [ ] 已通过 `npm run check` 与 `npm test` / Passed `npm run check` and `npm test`
- [ ] 若改动 `core/runtime/*.js`，已考虑 Swarm iframe 隔离（`IS_SWARM_PLUGIN_FRAME`）与 `window.__ag_cleanup_fns` 清理（如适用） / Handled Swarm iframe guard and `__ag_cleanup_fns` cleanup if applicable
- [ ] 若改动汉化词典，保持英文模型名与思考强度挡位不翻，高风险短词限定在容器内（如适用） / Kept model names and effort labels in English and scoped high-risk short words if applicable
