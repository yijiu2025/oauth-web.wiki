# oauth-web 维基

> 这一页是维基的门户：项目是什么、现在到哪了、东西都在哪。
> 深度文档在仓库 [docs/](https://github.com/yijiu2025/oauth-web/tree/main/docs)，本页只做导航与状态快照，不重复它。

## 一句话介绍

oauth-web 是 CoreFlow 的 **SSO 登录前端**（OAuth 2.1 授权中心的 Web 端）：Vue 3 + Vite 8 + TypeScript，内置多主题体系（token / 皮肤 / 版式三正交）、四类设备版式，并提供 `/mini-login` 嵌入式登录页——供 retroweb 等宿主以 iframe 接入，宿主与登录页之间走 postMessage 双校验。

## 快速导航

| 我想… | 去哪里 |
| --- | --- |
| 跑起来、看架构、配环境变量 | [README](https://github.com/yijiu2025/oauth-web/blob/main/README.md)（英文版 [README.en.md](https://github.com/yijiu2025/oauth-web/blob/main/README.en.md)） |
| 多主题 / 主题替换规范 | [docs/multi-theme.md](https://github.com/yijiu2025/oauth-web/blob/main/docs/multi-theme.md) · [docs/theme-replacement.md](https://github.com/yijiu2025/oauth-web/blob/main/docs/theme-replacement.md) |
| 前端代码规范 / 生成指南 | [docs/frontend/](https://github.com/yijiu2025/oauth-web/tree/main/docs/frontend) · [docs/frontend-generation-guide.md](https://github.com/yijiu2025/oauth-web/blob/main/docs/frontend-generation-guide.md) |
| 提交代码、提 Issue、发 PR | [CONTRIBUTING.md](https://github.com/yijiu2025/oauth-web/blob/main/CONTRIBUTING.md) |
| 报告安全漏洞（私密渠道） | [SECURITY.md](https://github.com/yijiu2025/oauth-web/blob/main/SECURITY.md) |
| 无障碍问题与承诺 | [ACCESSIBILITY.md](https://github.com/yijiu2025/oauth-web/blob/main/ACCESSIBILITY.md) |
| 行为守则 | [CODE_OF_CONDUCT.md](https://github.com/yijiu2025/oauth-web/blob/main/CODE_OF_CONDUCT.md) |

## 仓库地图

| 仓库 | 内容 |
| --- | --- |
| [oauth-web](https://github.com/yijiu2025/oauth-web)（本仓） | SSO 登录前端全部源码 |
| [CoreFlow](https://github.com/yijiu2025/CoreFlow) | 后端（授权 / 防火墙 / PBAC）——本仓所有 API 的对面 |
| [theme](https://github.com/yijiu2025/theme) | 主题内核；本仓以 **npm 依赖** 或 monorepo **源码直供** 两种形态使用（报 bug 请说明形态） |

## 当前状态

> 快照日期：2026-10-16 · 随版本发布更新

| 项 | 状态 |
| --- | --- |
| 最新版本 | **v1.0.1** |
| 开发端口 | 5174（strictPort，写死） |
| CI | 类型检查 → 规范 → 单测 → 构建 → dist 校验 → 静态关卡（[ci.yml](https://github.com/yijiu2025/oauth-web/blob/main/.github/workflows/ci.yml)） |
| 安全 | 私密漏洞报告已开启；CodeQL 代码扫描已接入（每周一定时 + push main） |
| 分支保护 | main：必检 CI、禁强推 / 禁删除 |

## 维基页面

| 页面 | 内容 |
| --- | --- |
| [[Release-Process]] | 发版流程：release-web.mjs 用法、提交判据、嵌套仓注意事项 |
| [[Roadmap]] | 路线图：主题热更 L3 的 P0–P3 分期 + 当前重点 |
| [[ADR]] | 架构决策记录：0001 独立仓拆分 / 0002 view ≡ pkg |

## 开发速查

- **两种依赖形态**：单仓 npm 版 / monorepo 源码直供（`config/aliases.ts` 条件注册，上级无 `packages/` 时回落 npm 版）
- **env 四文件同序同注释**：`.env` / `.env.development` / `.env.production` / `.env.example`
- **第三方端点只认相对路径**；postMessage 宿主 **origin + source 双校验**
- **`view ≡ pkg`**：版式优先级 `?view=` > 包声明 > `VITE_<PAGE>_VIEW` > 包名；URL 显式非法值不回退
- **H5 签名不是安全边界**（预期设计），后端权限判定以 CoreFlow 为准

## 维基使用约定

- **维基放**：门户导航、状态快照、路线图、决策记录（ADR）
- **不放**：会被代码引用或需要评审的规范——那些进 `docs/` 并走 PR
- 页面名用英文连字符（如 `Release-Process`），页内互链用 `[[Release-Process]]`
- 每次发版后顺手更新「当前状态」一节

---

*创建于 2026-10-16*
