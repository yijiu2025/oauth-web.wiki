# ADR-0001 从根仓拆分为独立仓 oauth-web

- 状态：accepted
- 日期：2026-10-14
- 影响面：本仓整体

## 背景（Context）

本仓前身是根仓 `oauth21/` 目录。作为授权中心的 Web 端，它需要独立发版节奏、独立 CI，并对外开源（GPL-3.0）；继续嵌套在根仓内会导致根仓 `status` 恒脏、版本线纠缠，外部协作为看一个前端要克隆整个后端。

## 决策（Decision）

1. 整体拆为独立仓 `yijiu2025/oauth-web`，本地目录仍为 `oauth21/`；根仓 `.gitignore` 以前导斜杠忽略（`/oauth21/`，避免误伤后端同名目录）；
2. 删除 `file:..` nodeservers 依赖、清理 lockfile 的 `..` 树——外部可独立 `npm install`；
3. 别名双形态：上级 `packages/` 在→skinsuite / stable-deviceid 源码直供；不在→删键回落 node_modules npm 版（独立仓 / CI 环境）；
4. 自带 CI 五段（类型检查 → 规范 → 单测 → 构建 → dist 校验）+ 静态关卡 8 项；发版走 `scripts/release-web.mjs`，判据与根仓同源；
5. 社区标准文件（CoC / CONTRIBUTING / SECURITY / ACCESSIBILITY + Issue / PR 模板）与根仓同构；2026-10-16 补齐 CodeQL 与分支保护。

## 后果（Consequences）

- **好处**：独立发版 / 开源 / 被第三方集成；CI 自证不依赖根仓
- **代价**：跨仓改动双仓提交；alias 双形态带来一种"本地绿 CI 红"的可能（TS paths 未命中会回落、vite alias 精确匹配不回落）
- **放弃**：继续留在根仓（status 恒脏、版本纠缠）

## 备选方案（Alternatives）

- **git submodule**：提交流转笨重，且私有 submodule 在 CI 有拉取权限问题（根仓 phonecopy 即受此累）
- **monorepo workspace 成员**：共享 lock 与 CI，发版节奏无法分离，违背拆分初衷

相关：[[ADR-0002-view-equals-package|下一篇]] · [[Release-Process|发版流程]]
