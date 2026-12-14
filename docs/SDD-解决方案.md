# SDD 研发解决方案（基于 web_system 实践）

> 状态：v1.0 ｜ 2026-12-14
> 适用：想把 AI 编码纳入可审计、可追溯研发流程的团队 / 仓库
> 来源：web_system 的 SDD SOP v1.3 + DSH 模式接入实践 + 本轮 spec 体积治理经验
> 一句话：**把「要做什么、不做什么、怎么验」写成版本化的 spec，让 AI 按 spec 实现；人做决策与验收；能机器判定的约束全部下沉到门禁。**

---

## 目录

1. 要解决的问题
2. 解决总览（五层）
3. 目录与文件规范
4. 写法：需求 / 设计 / 任务
5. 研发流程（六阶段）
6. 门禁：机器能判的才做门禁
7. spec 体积治理
8. 跨 agent 接入
9. 新项目落地 7 步
10. 原则与常见坑
11. 参考真源

---

## 1. 要解决的问题

| 失效 | 现象 | 解决的对应层 |
|---|---|---|
| 意图漂移 | 口头需求 → AI 按自己理解写 | spec 作为唯一事实源 |
| 跨会话丢上下文 | 下次对话重新解释 | spec 落盘 + 显式决策记录（D 表） |
| 多 agent 撞车 | 各自改同一文件、各写各的约定 | 一 feature 一目录 + worktree 纪律 + spec 先行 |
| 无法验收 | 「看着对」但不可判 | EARS + 可证伪锚点 + 机器门禁 |
| 文档漂移 | spec 与代码越来越远 | 状态字段 + 生成器 + 门禁 + （可选的）delta/归档 |
| 规范太重 | 小改动也走全套流程，AI 变慢 | 体积治理 + 轻量档（见 §10） |

---

## 2. 解决总览（五层）

```text
L0 上下文层   AGENTS.md：进仓即读的 SDD 触发规则 + 指针
L1 规格层     specs/<feature>/：requirements / design / tasks + 类型化产物
L2 流程层     sdd skill：Specify → Clarify → Plan → Tasks → Implement → Verify
L3 门禁层     audit-specs（R1–R8）+ CI specs-gate + commit trailer / hooks
L4 度量层     report-spec-criteria + --sizes + 门禁观察日志
```

**一句话理解**：spec 是「写什么」的事实源，skill 是「怎么做」的说明书，门禁是「必须怎么做」的硬约束，度量是「做得好不好」的证据。

---

## 3. 目录与文件规范

```text
specs/
└── <feature>/                      # kebab-case；一个 feature = 一个可独立交付的能力
    ├── requirements.md             # 需求（Specify）
    ├── design.md                   # 技术方案（Plan）
    ├── tasks.md                    # 任务拆解（可选）
    ├── api-design[-<qualifier>].md # 接口契约
    ├── page-spec[-<name>].md       # 页面规格
    ├── tech-design[-<qualifier>].md# 设计细节
    ├── review-<n>-<artifact>.md    # 评审记录
    ├── progress[-<qualifier>].md   # 进度
    ├── guide[-<qualifier>].md      # 说明 / 上下文
    ├── decision[-<qualifier>].md   # 决策记录
    ├── glossary.md                 # 术语
    ├── proposal-*.md               # 提案
    ├── adr-*.md                    # 架构决策记录
    └── prototype.html              # 原型驱动型 feature 的唯一产物
```

**命名（强制）**：只允许 `requirements.md` / `design.md` / `tasks.md` 三个核心产物 + 白名单类型前缀（`api-design`、`page-spec`、`tech-design`、`review`、`progress`、`glossary`、`index`、`handoff`、`guide`、`inventory`、`proposal`、`adr`、`decision`）。禁止 `plan.md`、`requirement.md`、中文/随意主题名。

**状态（强制，封闭枚举）**：每个 `requirements.md` / `design.md` 顶部一行
`> 状态：<枚举> ｜ <YYYY-MM-DD>`
枚举：`草稿` · `需求编写中` · `方案设计中` · `待评审` · `已评审确认` · `实施中` · `已实现` · `已归档`。
含义：「已评审确认」= 可开工；「实施中」= 正在写码；「已实现」= 代码完成且验证通过。**状态就是流程的真相**。

**最小要求**：一个 feature 目录至少有 `requirements.md` 或 `design.md`，或合法的类型化产物（纯 api-design / page-spec / prototype / inventory 都算合规形态，不得为凑文件名反抄）。

---

## 4. 写法：需求 / 设计 / 任务

### 4.1 requirements.md 的 8 个章节

```markdown
# 需求 spec · <feature>
> 状态：<枚举> ｜ <YYYY-MM-DD>
> 关联代码：<真实代码目录>
> 下游文档：design.md → …

## 0. 一句话背景
## 1. 目标与非目标     （G1.. / NG1..）
## 2. 已确认前提       （D1..Dn 用户决策留痕，跨会话不丢）
## 3. 角色与场景
## 4. 术语表
## 5. 功能需求（FR）+ 验收判据（EARS）
## 6. 边界与反例       （B1..Bn）
## 7. 非功能需求（NFR）
## 8. 待确认项         （未确认写当前假设）
## 变更日志
```

以**可执行生成器**保证格式：`npm run new:spec -- <slug> [--design]`，不手抄章节名。

### 4.2 需求必须「可证伪」：EARS + 锚点

句式（EARS）：

> 当〈触发条件〉时，系统应〈行为〉，使得〈可观测结果〉。

**仅有句式不够**——每条判据至少带 1 个对照锚点，否则只是意图陈述：

| 锚点类型 | 形态 | 例 |
|---|---|---|
| 可执行 | 测试名 / 脚本命令 / CLI 断言 | `curl -X POST …/api/x → 409` |
| 结构可查 | 接口路径 + 字段名 / 枚举值 / 状态机态名 | `deploy_approvals.status ∈ {pending,approved,rejected}` |
| 数值可量 | 阈值 / 上限 / 时间窗 | 首屏 ≤ 1.5s |
| 固定文案 | 固定提示语 / 日志关键字 / action 名 | 返回「驳回意见必填」 |

反例（不可证伪）：「应保持一致」「按原样还原」「不报错」「体验流畅」「合理提示」。

### 4.3 design.md / tasks.md

- `design.md`：架构与数据流、数据模型、接口与错误码、失败语义、迁移、测试策略、回滚、验收方式。
- `tasks.md`：任务拆解，每项绑定验收判据（`V#` / `FR-x.y`），标依赖与可并行项。
- 细节外置：大方案拆 `tech-design-*`、接口拆 `api-design*`、页面拆 `page-spec*`、评审拆 `review-*`（见 §7 体积治理）。

---

## 5. 研发流程（六阶段）

```text
Specify（requirements） → Clarify → Plan（design） → Tasks（tasks） → Implement → Verify
        ↑__________________________________________________|
                     发现 spec 错了：改 spec，再重做
```

| 阶段 | 做什么 | 产物 | 关键动作 |
|---|---|---|---|
| 开工前 | 读现状 | — | `npm run check:specs`；读 `specs/<feature>/` |
| Specify | 写清楚要什么 | `requirements.md` | `npm run new:spec -- <slug>`；EARS + 锚点 |
| Clarify | 一次问清 | D 表 / 待确认 | 未确认项一次打包问；残留 `[NEEDS CLARIFICATION]` 不进设计 |
| Plan | 技术方案 | `design.md` | 评审通过后状态到「已评审确认」 |
| Tasks | 拆任务 | `tasks.md` | 每项绑 V#/FR |
| Implement | 写码 | 代码 + 测试 | TDD；worktree；commit 带动作门 trailer |
| Verify | 给证据 | 测试输出 / 变更清单 | `npm run check:specs` + `specs:index:check`；逐条对判据 |

**多 agent 并行**：一分支一 worktree；主仓停 master；开工先读 `specs/<feature>/`；改需求改 spec，不手改代码熵。

---

## 6. 门禁：机器能判的才做门禁

### 6.1 specs 静态门禁（`scripts/audit-specs.mjs`，本地 `npm run check:specs`，CI job `specs-gate`）

| 规则 | 查什么 |
|---|---|
| R1 | 文件名在白名单（命名规范） |
| R2/R3 | `requirements.md` / `design.md` 顶部有标准状态字段，且枚举合法 |
| R4 | specs 内相对 markdown 链接无死链 |
| R5 | 每个 feature 目录满足最小形态，无空壳 |
| R7 | `requirements.md` 有可验判据章节（功能需求 + EARS） |
| R8 | notice：缺「边界与反例」「变更日志」只提示不阻断 |

设计原则：
- **只做机器能判的**；语义/质量判断留给人评审。
- **存量用基线隔离**：历史缺口不进「本次新增」，不逼人批量糊弄回填。
- **护栏不能比工作方式更严**：误杀合理形态比漏拦更糟（R5 的教训）。
- **改判据只改一处**（真源），门禁引擎与被生成的文档同步。

### 6.2 动作门 / 发布门（另一层，不混用）

- 代码面（UI / 接口 / 契约 / 发布）有自己的动作门：commit trailer（如 `Design: pass` / `Contract: pass` / `Plan: pass` / `Code: pass` / `Proto: pass` / `Release: pass`）+ L2 git hooks + L3 CI。
- 规范真源是 `gates.yaml` + `gate.ts`（单一判据来源）；不在这里展开。

---

## 7. spec 体积治理（本轮新增，很重要）

**问题**：spec 是 AI 的「施工图」，但 AI 按 FR/章节**分段读**，不整读；单文件太大时，DSH 的单次 read 还会被内容裁剪阈值截断（会丢中段）。大文档通常不是写法问题，而是**feature 没过细**。

**指导线（notice，不阻断）**：

| 文件 | 建议上限 | 超过怎么办 |
|---|---|---|
| `requirements.md` | 8KB，1–3 个可独立交付能力 | 先拆 feature |
| `design.md` | 8KB（总览） | 细节拆 `tech-design-*` |
| `tasks.md` | 15 项，每项一行绑 V#/FR | 拆 phase / 并行 spec |
| 任意 spec | 带目录 + 编号（FR/V#） | AI 按编号只读片段 |

**拆分模式（实战总结）**：
1. 多能力 requirements → 按能力拆 feature；
2. 历史/评审/实施记录 → `review-*` / `progress*`；
3. 细节/数据模型/接口 → `tech-design-*` / `api-design*`；
4. 逐屏 page-spec → `page-spec-<screen>.md`；
5. 共用上下文（现状/D 表/术语/验证表）→ `guide-*` / `decision` / `glossary` / `guide-verification`。

**工具**：`node scripts/report-spec-criteria.mjs --sizes` 输出每个 spec 的字节/行数/标题数，超阈值标 `[体积提示]`——只提示、不进退出码。

**本轮实测效果**：超限文件 **54 → 0**；治理后 105 个 feature / 434 份 md，全部 requirements ≤ 8KB、design.md ≤ 8KB、任意 spec ≤ 15KB，`check:specs` 无新增违规。

---

## 8. 跨 agent 接入

- **`AGENTS.md`**：仓库根放 SDD 段（铁律 + 指针），所有读 AGENTS.md 的 agent 自动生效。
- **`.agents/skills/sdd/SKILL.md`**：agent 无关的 SDD skill（DSH/Codex/pi 等自动发现；CodeBuddy 用 `.codebuddy/skills/sdd/SKILL.md` 指针转发，不复制正文）。
- **DSH 侧**：模式 = Agent preset；skill 目录自动注入；`AGENTS.md` 首请求注入；plan mode 可做设计评审软门禁。
- **硬约束边界**：plan mode 是提示词软约束；真正的硬门是沙箱/权限、pre-commit 与 CI。
- **一页执行卡**：`docs/development/sdd-integration.md`（阶段 ↔ 产物 ↔ 命令 ↔ 门禁 ↔ 角色 ↔ DSH 能力）。

---

## 9. 新项目落地 7 步

1. 建 `specs/` 与脚本：`new-spec.mjs`、`audit-specs.mjs`、`gen-specs-index.mjs`、`report-spec-criteria.mjs`；
2. 定 file 命名白名单、状态枚举、每 feature 最小产物；
3. 写 `AGENTS.md` 的 SDD 段（触发规则 + 命令）；
4. 写 `.agents/skills/sdd/SKILL.md`（六阶段 + 命令 + 反例）；
5. 配 npm scripts（`new:spec` / `check:specs` / `specs:index[:check]`），CI 接 `specs-gate`；
6. 接入现有动作门/trailer（如已有 gates.yaml），没机器门的先 notice；
7. 度量与治理：`--sizes`、`check:specs`、保留基线；有债先记账不逼回填。

---

## 10. 原则与常见坑

- **spec 先行**：先写「要什么/不做什么/怎么验」，再让 AI 实现；改需求改 spec。
- **不要为规范而规范**：不是所有改动都吃全套流程；小改动、单文件修复可走轻量档（行业复盘显示多数小任务被流程拖慢）。
- **可验证性靠锚点**，不是 EARS 句式本身。
- **门禁只做机器能判的**；新门先 notice/warn，升级要有数据；误杀比漏拦更贵。
- **大 spec = feature 太大**：先拆 feature / 移出细节，再考虑重写。
- **拆分保留指针**：移出的内容在父文件原位保留「指针」，避免引用悬空。
- **事实留痕**：拍板写 D 表；结论写变更日志；评审写 review；状态如实。
- **防空转**：状态行不真实、空白章节、凑文件名的产物，都是后续漂移的种子。

---

## 11. 参考真源

| 内容 | 路径 |
|---|---|
| SDD SOP（方法真源，v1.3） | `docs/SDD-SOP.md` |
| 一页执行卡 | `docs/执行卡.md` |
| 入口规则 | `AGENTS.md` |
| SDD skill | `.agents/skills/sdd/SKILL.md` |
| CodeBuddy 指针 | 可选：`.codebuddy/skills/sdd/SKILL.md` 指向 `.agents/skills/sdd/SKILL.md` |
| 门禁 | `scripts/audit-specs.mjs`；可接 CI `specs-gate` |
| 脚本 | `scripts/new-spec.mjs` · `audit-specs.mjs` · `gen-specs-index.mjs` · `report-spec-criteria.mjs` |
| 设计背景 | 见本文件 §1/§10（web_system 实践与业界调研结论已浓缩进本方案） |

---

> 需要把这份方案给到别人：最推荐同时附上「SDD SOP（方法）」+「sdd skill（执行）」+「audit-specs/new-spec（可执行）」三件套，而不是只发这份总览。
