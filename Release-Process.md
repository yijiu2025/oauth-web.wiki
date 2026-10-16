# 发版流程（Release-Process）

> 权威规范：[docs/git-release-rules.md](https://github.com/yijiu2025/oauth-web/blob/main/docs/git-release-rules.md)（与根仓同源，每仓各持一份）。
> 本仓用 `scripts/release-web.mjs`——两通道（git tag + GitHub Release），`--npm` 可选开启 npm 发布。

## 一分钟版本

**版本源是 git tag，不是 package.json。** 当前版本线 **v1.0.1**（对外前端从 v1.0.0 起步，与根仓版本号无关）。提交前缀决定档位：

| 提交类型 | 发版档位 |
| --- | --- |
| `feat` | minor |
| `fix` / `perf` | patch |
| 破坏性（footer `BREAKING CHANGE:` 行首+冒号，或 `!:` 简写） | major |
| 其余（docs / chore / ci / test / refactor / style / build / revert） | 不发版 |

## 标准流程

```bash
# 1. 预览（dry-run，不做任何写操作）——每次发版先跑这个
node scripts/release-web.mjs

# 2. 执行：打 annotated tag + 推 main/tag + 建 GitHub Release
node scripts/release-web.mjs --apply

# 3. 独立核实（不信脚本自述、不信 push 退出码）
git ls-remote origin main
git ls-remote --tags origin | grep v1.

# 4. package.json version 对齐新 tag，提交推送
```

- 工作区有并行任务遗留改动时用 `--allow-dirty`（语义：**要发的内容已提交**，剩余脏文件属于别的任务）
- 复盘 / 补发：`--from <ref>` 显式指定起算基线
- 发 npm（默认不开）：`--apply --npm`

## 🔴 嵌套仓注意事项

本仓本地位于根仓的 `oauth21/` 目录：

- **提交 / 推送必须在本仓目录里做**（`cd oauth21 && git …`）——在根仓执行 `git commit` 对本仓无效
- 根仓 `.gitignore` 以 `/oauth21/`（前导斜杠）忽略本仓；克隆根仓**不会**带上本仓，需单独 clone
- 本仓**独立维护自己的 tag 线**（`v1.0.0` 从 1.0.0 起算，与根仓 v2.x 无关）
- 基线 = 最近的 tag（不是最高版本）——发版前 `git ls-remote --tags origin` 核对无游离 tag（根仓 2026-10-16 踩过：误建的 v1.0.0 劫持基线，把预览带偏成 patch）

## 发版后收尾

1. `package.json` 的 `version` 对齐新 tag（提交 `chore: 对齐版本号`；脚本只警告漂移，不自动改）
2. Release 页检查说明——命中敏感词表的提交标题（`token` / `secret` / `密钥` / `漏洞`…）会被脚本列出要求人工确认，**说明对公网可见**；安全问题标题写"加固"，细节放 body
3. push 提示远端不一致时重试并用 `git ls-remote` 复核——**超时不等于失败**

## 分支模型速查

| 分支 | 规则 |
| --- | --- |
| `main` | 唯一长期分支；发版唯一入口；禁强推（分支保护已配） |
| `feature/*` | 一个需求一条，`--no-ff` 合回 main 即删 |
| `hotfix/*` | 从出问题的 tag 切出，回 main 补 patch |

相关：[[Roadmap|路线图]] · [[ADR|决策记录]] · [git-release-rules.md 全文](https://github.com/yijiu2025/oauth-web/blob/main/docs/git-release-rules.md)（根仓 CoreFlow 维基有同名页面，规则一致）
