# 02 · DeepLearning.AI × JetBrains SDD 课程规范拆解（摘要）

> 课程：《Spec-Driven Development with Coding Agents》，DeepLearning.AI × JetBrains 短课
> 讲师：Paul Everitt（JetBrains Developer Advocate）｜15 节 / 1h26m / 2026-11-13 更新
> 注：吴恩达是 DeepLearning.AI 创始人，负责发布与推荐，不是本课讲师。
> 配套仓库：<https://github.com/https-deeplearning-ai/sc-spec-driven-development-files>

## 1. 一句话

用「持久化 Markdown 规格」替代 vibe coding：spec 是 agent 的单一事实源，把「想做什么 / 怎么验」写死在仓库，而不是每次 session 重新口头解释。

它教的是**一套可跟做的工作流 + 模板 + 可复用 skill**，不是标准；课程最后两节就是「Build your own workflow」和「Agent replaceability」。

## 2. 规范总览（真实目录，取自伴学仓）

```text
repo/
├── specs/
│   ├── mission.md               # 宪法 1：使命 / 用户 / 成功标准
│   ├── tech-stack.md            # 宪法 2：技术栈 / 理由 / 不做什么
│   ├── roadmap.md               # 宪法 3：Phase 1..N
│   └── YYYY-MM-DD-<feature>/    # 每个 phase 一个日期目录
│       ├── requirements.md      # Scope / Out of Scope / Decisions / Context
│       ├── plan.md              # Group 1..N 编号任务组
│       └── validation.md        # DoD：自动测试 + 手工检查 + 语气检查
├── prompts.md
├── backlog/
├── CHANGELOG.md
└── .claude/skills/
    ├── feature-spec/SKILL.md
    └── changelog/SKILL.md
```

## 3. 每份文件写什么

| 文件 | 固定章节 | 要点 |
|---|---|---|
| `mission.md` | What We Do / Who We Serve / Target Audience / What Success Looks Like | 用叙事写使命；明确服务对象与成功标准 |
| `tech-stack.md` | Core（Layer / Choice / **Rationale**）/ Data / Testing / Tooling / **What We Are Not Using** | 不只写选了什么，还写为什么、明确不用什么 |
| `roadmap.md` | Phase 1..N（每个 phase 可独立交付 / 评审）+ `Later phases (not yet planned)` | 每 phase 3–4 条 |
| `requirements.md` | **Scope**（含字段表）/ **Out of Scope** / **Decisions** / **Context** / Stakeholder Notes | **没有 EARS、没有用户故事**；决策直接写「不做客户端 JS、不上 ORM」 |
| `plan.md` | **Group 1..N**，每组编号子任务；组可独立实现 | 典型顺序 Package → Entry → Dev Script → Page → Layout → Verify |
| `validation.md` | **Automated Tests**（命令 + 具体断言清单）/ **Manual Checks** / Tone Check / **Definition of Done**；初期还有 **Not Required** | 每条可勾选、可执行；DoD 还要求「分支 rebase 干净、无 console.log」 |

## 4. 流程硬规则（写死在 prompt / skill 里）

1. 从 `roadmap.md` 找第一个所有项都是 `[ ]` 的 phase，据此定分支 `phase-N-<kebab-name>`。
2. **写任何文件前，必须用 AskUserQuestion 一次问 3 个问题**（硬门禁）：**Scope / Decisions / Context**。
3. 然后才创建 `specs/YYYY-MM-DD-<feature>/` 三件套。
4. 实现 → 按 validation 验 → 合并 → **replan**（改 roadmap / tech-stack）→ 下一 phase。
5. 合并前手动调用 `changelog` skill（脚本按 git 历史生成，日期倒序，幂等）。
6. 把重复的提示词封装成 local skill（`feature-spec` / `changelog`），换 agent / IDE 仍可用。

## 5. 与我们 SOP 的差异

| 维度 | 本课程 | 我们的 SOP |
|---|---|---|
| 工作单元 | Phase（roadmap 小切片） | Feature（长期维护目录） |
| 宪法 | 3 文件：mission / tech-stack / roadmap | 无独立宪法文件（建议补） |
| 需求写法 | Scope / Out of Scope / Decisions / Context | 8 章节 + **EARS** + 可证伪锚点 |
| 任务 | `plan.md` 编号任务组 | `tasks.md`，每项绑 V#/FR |
| 验证 | 独立 `validation.md` | 验收判据在 requirements，锚点 + 测试 |
| 状态 | 无状态字段；roadmap `[ ]` 表进度 | `> 状态：` 8 枚举，机器可查 |
| 门禁 | 3 问访谈 + 人跑 validation | R1–R8 脚本 + CI specs-gate |
| 载体 | skill（`.claude/skills`） | 文档 + skill + 人自觉（已接门禁） |

## 6. 我们借鉴了 / 没照搬

**借鉴**：
- 验收要可执行（自动命令 + 断言 + 手工检查 + DoD 的思路）——没有另建 `validation.md`，而是放进 requirements 的验收判据与锚点
- 先问再写（Clarify 阶段一次问清 Scope / Decisions / Context）
- 流程 skill 化（跨 agent 复用）
- 小步、可独立交付（落成 feature 拆分与 tasks，没有采用 roadmap phase）

**没照搬**：
- 三份宪法（mission / tech-stack / roadmap）文件形态
- `validation.md` 独立成文件
- 日期目录（找「当前规格」要拼历史，不适合存量仓库）
- 无 EARS / 锚点（需求本身不够精确，全靠 validation 兜）
- 无状态机 / 机器门（存量一大就漂移）
- 绿地假设（legacy 只用一课带过）

## 7. 参考

- 课程页：<https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents/>
- 伴学仓：<https://github.com/https-deeplearning-ai/sc-spec-driven-development-files>
