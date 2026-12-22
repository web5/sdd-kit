# 任务 · sdd-skill-full-delivery

> 上游：`requirements.md`、`design.md`

## T1 sdd-kit skill 加「足量交付」段（FR-1 / FR-3）

- [x] 在 `.agents/skills/sdd/SKILL.md` 的「阶段 6 · Verify」之后、「越界与退回」之前插入 design.md §2 的段落。
- [x] 段内含固定文案：「任务规模不是降级理由」「不许私自缩 scope」「缩减提案」「全量对账」「流程合规 ≠ 作品合格」。
- 验收：V1、V3。

## T2 web_system skill 同步（FR-2）

- [x] 在 web_system 的独立 worktree 内，同步同一段到 `.agents/skills/sdd/SKILL.md`。
- [x] 两仓该段逐字一致（awk 取段 diff 为空）。
- 验收：V2。

## T3 门禁与索引（FR-4）

- [x] 两仓各跑 `npm run check:specs`、`npm run specs:index:check`（web_system 在 worktree 内）。
- [x] 记录命令输出摘要作为证据。
- 验收：V4。
