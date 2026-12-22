---
name: sdd
description: SDD（规格驱动开发）执行流程。做功能、接口、页面、数据或其它非平凡改动前使用：先定位或新建 specs/<feature>/，确认 requirements/design 状态与 EARS 验收判据，拆 tasks 后实现，收尾跑门禁并逐条给证据。
whenToUse: 在本仓库内做任何非平凡改动；用户提到 spec、需求、设计、方案、拆任务、验收；或要求新增/修改接口、页面、服务、数据结构时。
---

# SDD · 执行流程

> 方法论真源：`docs/SDD-SOP.md`；一页执行卡：`docs/执行卡.md`。
> 本文件只写执行步骤，不复制 SOP 正文；正文改动只改真源。

## 开工前（30 秒）

1. `npm run check:specs`：体系红了先修，不在红体系上加需求。
2. 确认自己的分支 / worktree（多 agent 场景一分支一 worktree）；主仓保持干净。
3. `ls specs` 并读相关 `specs/<feature>/requirements.md`、`design.md`；已有 feature 沿用既有约定，不另起一套。

## 阶段 1 · Specify

- 新 feature：`npm run new:spec -- <slug> --design`（生成 8 章节骨架 + 状态行；不手抄章节名）。
- 已有 feature：只改对应章节，并在「变更日志」记一行。
- 必须：文件顶部 `> 状态：<枚举> ｜ YYYY-MM-DD`；FR 用 EARS；每条判据至少 1 个锚点（测试名/接口字段/阈值/固定文案）。
- 禁止：`plan.md`、`requirement.md`、中文或自由主题文件名（SOP §2.2）。

## 阶段 2 · Clarify

- 待确认项打包成**一次**提问，不逐条打断。
- 拍板写进 `## 2. 已确认前提`；被否的方案也记一行。
- 残留 `[NEEDS CLARIFICATION]` = 规格未完成，不进入设计。

## 阶段 3 · Plan

- `design.md` 覆盖：架构与数据流、接口与错误码、数据模型与迁移、失败模式、测试策略、回滚。
- 状态到 `已评审确认` 才算过门；评审走团队约定的评审方式（如 design reviewer / plan mode）。
- 契约/数据变更：先出契约表，再写码。

## 阶段 4 · Tasks

- `tasks.md` 每项绑定验收判据（`V#` / `FR-x.y`），标依赖与 `[P]` 可并行。
- 同步任务板；一项一验收。

## 阶段 5 · Implement

- 红 → 绿 → 重构；一次只动一个任务。
- 命中共享面（公共库、接口契约、数据模型、迁移、全局配置、CI 基建）：先出变更范围/测试范围提案，等人确认。
- commit 按团队的动作门带 trailer（如 `Design` / `Contract` / `Plan` / `Code` / `Release`）。

## 阶段 6 · Verify

- 跑受影响范围的测试 / 类型检查（按你的项目命令）。
- `npm run check:specs` 必须绿；改了 `specs/` 就 `npm run specs:index` 重生成索引，`npm run specs:index:check` 校验。
- 逐条给验收证据（测试名 / 命令输出 / 接口返回 / 固定文案），更新 `> 状态：已实现 ｜ <日期>`。
- 交付按团队约定的清单/表格收尾。

## 足量交付（不许因任务多而降级）

- **任务规模不是降级理由**：不得用「简化实现 / 先留 TODO / 先 mock / 后续再补」换提前结束。
- **不许私自缩 scope**：真要缩，先出「缩减提案」（缩什么 / 影响哪条 V# / 风险），等人确认。
- **收尾回 `tasks.md` 全量对账**：逐项勾选，未做写明原因；`V#` 逐条给可复现证据，无证据 = 没做。
- **流程合规 ≠ 作品合格**：质量与品味看本仓库的品味规范（AiWorkspace：`20-私域资产/品味与美/README.md`）。

## 越界与退回

- 发现 spec 错了：改 spec 并记变更日志，再重做；不在代码里打补丁绕过规格。
- 用户口头同意 ≠ 评审通过：`已评审确认` 必须落库到状态行。
- 存量无锚点判据不专项重写，但本次新增/改动的判据必须带锚点。
- 大 spec 先拆 feature（SOP §4.1.3）；大文档按章节拆 `tech-design-*` / `guide-*` / `progress*`，并在原位留指针。

## 命令速查

| 用途 | 命令 |
|---|---|
| 新建 spec | `npm run new:spec -- <slug> --design` |
| 只看将创建什么 | `npm run new:spec -- <slug> --design --dry-run` |
| 体系门禁 | `npm run check:specs` |
| 重生成索引 | `npm run specs:index` |
| 索引一致性 | `npm run specs:index:check` |
| 体积提示（只量不设门） | `npm run specs:sizes` |
| 判据锚点统计 | `npm run specs:report` |
