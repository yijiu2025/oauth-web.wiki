# 路线图（Roadmap）

> 本仓没有独立的多年期规划文档；本页汇总**已立项的设计分期**与当前重点。
> 主题热更完整设计见 [docs/theme-hot-update.md](https://github.com/yijiu2025/oauth-web/blob/main/docs/theme-hot-update.md)——尚未实现，未落地前对现有行为**零影响**（未配置 manifest 端点时整个机制不发请求）。

## 主题体系：三档诉求的现状

| 档位 | 诉求 | 现状 | 靠什么 |
| --- | --- | --- | --- |
| L1 | 换几个色值 / 圆角 | ✅ 已支持 | 后端下发 token 覆写（`VITE_THEME_ENDPOINT`，`src/theme/remote.ts`） |
| L2 | 内置配色之间切换 | ✅ 已支持 | 后端下发 `theme` id（只能选构建期已登记的） |
| L3 | 换一整套设计（新配色 + 新结构 + 新版式） | 📐 设计中 | CDN 主题包 + manifest（下表 P0–P3） |

## 主题热更（L3）分期路线

| 期 | 内容 | 状态 |
| --- | --- | --- |
| **P0** | 注册表 `registerRuntimeTheme` + `hot.ts` 加载器 + main.ts 接线 + 单测；**只热更包定义 + CSS 配色** | ⬜ 未开始 |
| **P1** | `scripts/build-themes.mjs` + 产物契约落地 + 一个示例包（如 `ocean`）的真实构建 | ⬜ 未开始 |
| **P2** | 版式组件（.vue）热更评估；manifest 签名 | ⬜ 未开始 |
| **P3** | 按 `client_id` 的 manifest 路由 + 灰度开关（部署方后台侧） | ⬜ 未开始 |

每期独立可回滚；任一期叫停，前端行为回到"仅内置主题"。

**安全边界（P0 起生效）**：热更 JS 是代码注入面而非配置——同源 / 受信域、SRI 逐文件校验、token 白名单不放松、P0 不热更 .vue 版式组件。详见设计文档 3.6 节。

## 当前重点（2026-10 周期）

- ✅ 社区标准文件补齐（CoC / CONTRIBUTING / SECURITY / ACCESSIBILITY + Issue / PR 模板）——2026-10-16
- ✅ CodeQL 代码扫描接入（push main + 每周一定时 + 手动触发）——2026-10-16
- 🔄 Dependabot 依赖更新：本仓未配 `dependabot.yml`（默认每周、并发上限 5）；依赖告警随日常升级滚动处理，可按需新增配置
- ⬜ 主题热更 P0（设计已完备，待排期）

相关：[[Release-Process|发版流程]] · [[ADR|决策记录]] · [theme-hot-update.md 全文](https://github.com/yijiu2025/oauth-web/blob/main/docs/theme-hot-update.md)
