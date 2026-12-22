# 规格索引（specs/）

> 本文件由 `node scripts/gen-specs-index.mjs` 生成，**请勿手工编辑**。
> 改完后跑 `npm run specs:index` 重新生成；CI/本地校验用 `npm run specs:index:check`。
> 规范见《规格驱动开发 SDD SOP》；新增 feature 用 `npm run new:spec -- <slug> [--design]`。

## 一图看规模

| 指标 | 数量 |
|---|---|
| feature 总数 | 2 |
| 有 requirements.md | 2 |
| 有 design.md | 2 |
| 仅 api-design | 0 |
| 仅 page-spec | 0 |
| 仅原型 | 0 |
| 仅 inventory | 0 |
| 空目录 | 0 |
| 文件总数 | 6 |

> 「文件总数」口径：`specs/<feature>/` 下递归的 `.md` 文件数（不含 `.sdd-baseline.json`、`prototype.html`、`.sql` 等非 md 产物）。

## 按形态分组

> 形态判定与 `scripts/audit-specs.mjs` 同源（`scripts/lib/spec-rules.mjs`），不另立口径。

### 有 design（2）

| Feature | 状态 | 文件 | 最后更新 |
|---|---|---|---|
| [`example-csv-export`](./example-csv-export/) | 已评审确认 | requirements.md · design.md · tasks.md | 2026-12-14 |
| [`sdd-skill-full-delivery`](./sdd-skill-full-delivery/) | 已实现 | requirements.md · design.md · tasks.md | 2026-12-22 |

### 空目录（0）

（无）

## R8 章节欠账（notice，不阻断）

| Feature | 缺什么 |
|---|---|
| （无欠账） | — |

> 判定与 `npm run check:specs` 同源：只统计已具备可验判据章节的 requirements.md；缺「边界与反例」「变更日志」不阻断提交。
