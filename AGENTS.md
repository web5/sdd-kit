# AGENTS.md · SDD 入口

本仓库使用 **SDD（规格驱动开发）**。做任何非平凡改动前：

1. 读 `docs/SDD-SOP.md`（怎么写）与 `docs/执行卡.md`（一页对照）
2. 加载 skill `sdd`（`.agents/skills/sdd/SKILL.md`）
3. 开工先跑 `npm run check:specs`

## 铁律

- **先规格后码**：Specify(`requirements.md`) → Clarify → Plan(`design.md`) → Tasks(`tasks.md`) → Implement → Verify。
- **状态是一等公民**：`requirements.md` / `design.md` 顶部一行
  `> 状态：<枚举> ｜ YYYY-MM-DD`（枚举见 SOP §3）；`已评审确认` 才写码，`已实现` 才算完。
- **可验证靠锚点**：FR 用 EARS 句式；每条判据至少 1 个锚点（可执行 / 结构可查 / 数值可量 / 固定文案）。
- **新 feature 用生成器**：`npm run new:spec -- <slug> --design`，不手抄章节名。
- **命名白名单**：见 SOP §2；禁止 `plan.md` / `requirement.md` / 中文文件名。
- **不手改生成物**：`specs/README.md` 由 `npm run specs:index` 生成。
- **大 spec 先拆 feature**：见 SOP §4.1.3；移出细节时原位留指针。
- **收尾**：`npm run check:specs` + `npm run specs:index:check` 必须绿；逐条给验收证据。

## 接入到你的仓库

把本文件的 SDD 段落、`docs/`、`.agents/skills/sdd/`、`scripts/` 复制到你的仓库；按你的路径替换命令。`specs/example-csv-export/` 是一个可跑的示例 feature。
