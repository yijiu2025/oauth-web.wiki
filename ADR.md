# ADR —— 架构决策记录

ADR（Architecture Decision Record）记录**重要的、有长期后果的**技术决策：当时面对什么、选了哪条路、放弃了什么、后果是什么。

## 约定

- 命名：`ADR-NNNN-短标题.md`（页面名即文件名，英文连字符）
- 状态：`proposed`（提案）→ `accepted`（生效）→ `superseded`（被取代，注明取代者）/ `deprecated`（已废弃）
- 新决策先建 `proposed`，合入相关代码 PR 时一并评审转正
- **补录友好**：历史上的重要决策允许事后补录，标注"补录于 \<日期\>"

## 记录表

| # | 标题 | 状态 | 日期 |
| --- | --- | --- | --- |
| [0001](ADR-0001-standalone-split) | 从根仓拆分为独立仓 oauth-web | accepted | 2026-10-14 |
| [0002](ADR-0002-view-equals-package) | `view ≡ pkg` 与版式四入口优先级 | accepted | 补录 2026-10-16 |

## 待补录候选

以下决策已有规范文档承载，尚未整理成正式 ADR：

- `/mini-login` iframe 嵌入架构与 postMessage 双校验（宿主 origin + source）
- H5 签名定位：便捷特性而非安全边界（后端权限判定以 CoreFlow 为准）
- 别名双形态（源码直供 / npm 回落）与 CI 差异化守门

## 模板

```markdown
# ADR-NNNN 标题

- 状态：proposed / accepted / superseded / deprecated
- 日期：YYYY-MM-DD
- 影响面：<仓库 / 模块>

## 背景（Context）
<面对什么问题，有哪些约束>

## 决策（Decision）
<选了哪条路，核心判据>

## 后果（Consequences）
<带来什么好处；付出了什么代价；放弃了哪些备选>

## 备选方案（Alternatives）
<认真考虑过但没选的路，以及理由>
```

相关：[[Release-Process|发版流程]] · [[Roadmap|路线图]]
