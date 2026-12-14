# 规格驱动开发 SDD SOP（通用版 · 基于 web_system 实践）

> 状态：v1.3 生效 ｜ v1.0 2026-11-06 拍板 · v1.1 同日修订（§2.1.1 核心产物最小要求，原「缺一则补」收口）· v1.2 同日修订（§4 模板可执行化 + §7 验收清单补 R7/R8 机器判据）· v1.3 2026-12-14 修订（§4.1.3 Spec 体积指南 notice + §7 补体积提示项）
> 适用：本仓库 `specs/<feature>/` 全部规格文档（模板与历史案例来自 web_system 实践）
> 关系：本文件是「怎么写 spec」的方法论真源；实现、发布与 CI 按各团队自己的工程规范，本文件不重复。
> 背景：`specs/` 治理前为 65 个 feature、115 份 md，体系成熟但**命名与状态用语长期不统一**（实测 42/65 缺标准状态字段、24 份文件命名违规、状态词出现 15+ 种写法）。本 SOP 把约定钉死，并作为「研发部技术债治理」任务 C1 的交付物。
> 治理后（2026-11-06）：63 个 feature / 113 份 md，命名 0 违规、状态字段覆盖 100%，并已下沉为机器门禁 `scripts/audit-specs.mjs`（CI job `specs-gate`）。
> 案例提示：文中出现的 web_system 历史数字/文件名是实践案例，落地到新仓库时按你的仓库替换即可。

---

## 0. 一句话定义

**Spec 是软件的唯一事实来源（single source of truth）。先写清楚「要做什么 / 不做什么 / 验收判据」，再让 AI / 人工基于 spec 生成、测试、验证代码。代码是可重新生成的产物，真正被维护的是 spec。**

四阶段（与 GitHub Spec Kit 同构，本仓库为手/agent 维护版，无 Spec Kit CLI）：

```
Specify  →  Plan  →  Tasks  →  Implement
requirements.md  design.md  tasks.md  代码 + 护栏验证
   ↑____________________________________|
              需求变更改 spec 重生成（不手改代码熵）
```

---

## 1. 目录结构（强制）

```
specs/
└── <feature>/                 # feature 名用 kebab-case，与代码模块/分支对齐
    ├── requirements.md        # 唯一需求规格（Specify）
    ├── design.md              # 技术方案（Plan）
    ├── tasks.md               # 任务拆解（可选；小 feature 可省略）
    ├── api-design.md          # 接口契约（可由 Swagger 自动提取）
    ├── page-spec[-<name>].md  # UI 规格（可多个）
    ├── tech-design.md         # 技术设计细节（与 design.md 并存时，design=总览，tech-design=细节）
    ├── review-<n>-<artifact>.md  # 评审记录
    ├── progress.md            # 进度
    ├── HANDOFF.md / P0-handoff.md / P1-handoff.md  # 交接
    └── glossary.md / index.md     # 术语 / 索引
```

- 一个 feature 目录 = 一个可独立交付的能力；不要把多个不相关能力塞进一个目录。
- 作废/归档的 spec 移到仓库根 `archive/`，不要在 `specs/` 里留死文件。

---

## 2. 文件命名约定（强制，解决历史不规范）

### 2.1 命名规则

每个文件必须是以下之一：

| 类别 | 允许文件名 | 说明 |
|---|---|---|
| 核心产物（每 feature 至多一份） | `requirements.md` / `design.md` / `tasks.md` | 不要改名；**最小要求见 §2.1.1**（不再是「缺一则补」） |
| 类型化产物 | `<type>[-<qualifier>].md` | `<type>` 取值见下表 |
| 允许的 `<type>` | `api-design` · `page-spec` · `tech-design` · `review` · `progress` · `glossary` · `index` · `handoff` · `guide` · `inventory` · `proposal` · `adr` · `decision` | `handoff` 允许 `P0/P1/HANDOFF` 前缀；`review` 允许 `review-<n>-requirements` 形式；`page-spec` 允许 `page-spec-<name>` |
| 非 md 产物 | `prototype.html` | 原型驱动型 feature 的唯一产物（见 §2.1.1 第 4 条） |

#### 2.1.1 核心产物的最小要求（2026-11-06 v1.1 修订）

一个 feature 目录**至少**满足下列之一，否则视为空壳（`scripts/audit-specs.mjs` 的 R5 判红）：

| # | 形态 | 判据 | 为什么算够 |
|---|---|---|---|
| 1 | 标准四阶段 | 有 `requirements.md` 或 `design.md` | 需求或方案本身已说明要做什么 |
| 2 | **接口契约型** | 只有 `api-design*.md` | 由 `gen-api-design.mjs` 从 Swagger/代码提取，接口契约即需求边界 |
| 3 | **页面规格型** | 只有 `page-spec*.md` | 单页面行为即需求 |
| 4 | **原型驱动型** | 只有 `prototype.html` | 视觉与交互即规格 |
| 5 | **整改清单型** | 只有 `inventory-*.md` | 问题清单本身即需求边界 |

> **2–5 属合法形态，不构成「缺 requirements.md」的欠账，不得为凑齐文件名反抄一份 requirements。**
>
> 🔴 **机器判据（R5）故意比上表更宽，这是有意的**：只要目录里存在**任意一个** §2.1 白名单内的
> 合规产物（含 `review-*` / `progress.md` / `guide-*` / `proposal-*` 等），即不判空壳。
> 上表 5 条回答「什么算够」，R5 只回答「是不是什么都没写」。护栏比规范更严 = 误判合理形态，
> 后果比漏拦严重（v1.0 的「缺一则补」就是踩了这个坑）。
>
> 口径依据（2026-11-06 实测 63 个 feature）：仅 `api-design` 11 个、仅 `page-spec` 4 个、
> 仅 `prototype.html` 3 个、仅 `inventory-*` 1 个；另有 36 个为「有 `design.md` 无 `requirements.md`」，
> 属上表第 1 条，同样合规。该分布由 `audit-specs.mjs` 的形态统计行输出。
>
> 🔴 v1.0 原文写的是「缺一则补」，字面执行需补 55 份 requirements，实测唯一结果是批量糊弄式回填
> —— 护栏比实际工作方式更严，只会逼人改护栏。故本条按真实形态收口。

### 2.2 明确禁止（历史已出现，必须迁移）

- ❌ 泛化无类型名：`plan.md` → 改 `design.md`；`requirement.md`（单数）→ 改 `requirements.md`
- ❌ 中文/模糊名：`TODO.md` → 删或并入 `progress.md`；`brainstorm.md` → 并入 `requirements.md` 或 `archive/`；`整改影响清单.md` → `impact-list.md`
- ❌ 自由主题名不声明类型：`pipeline-naming.md` / `pipeline-edit-ui.md` → `design.md` 或 `page-spec-<name>.md`；`proposal-permission-sync.md` → `design.md`
- ❌ `ui-spec-*` → 统一改 `page-spec-*`（v5/v6 只是版本号，放 qualifier）

### 2.3 历史违规清单与重命名映射（实测 23 份需处理，C2 任务执行）

> 执行方式：用 `git mv` 改名（保留历史）。**实测首版自动映射存在同名碰撞（同目录多个文件都指向 `design.md`），已诊断修正**：目标 `design.md` 已存在或只能有一个时，改用合规的 `tech-design-<qualifier>.md`；`kedou-ai-minigram` 实为改名非合并；`dict-module/proposal-permission-sync.md` 本就合规（proposal 是白名单类型）已移出；`iam-multi-system/brainstorm.md` 是唯一真正内容合并（并入已存在的 `requirements.md`），归 batch 2 评审。
> 处理量：22 个确定性改名（batch 1，已执行）+ 1 个内容合并（batch 2，待评审）。

| Feature | 现在 | 目标（合规） | 备注 |
|---|---|---|---|
| auto-deliver/2026-09-30-upload-logger | `plan.md` | `design.md` | 子目录下，无碰撞 |
| auto-deliver/2026-09-30-upload-logger | `requirement.md` | `requirements.md` | 子目录下，无碰撞 |
| ci-cd | `gh-actions-release.md` | `tech-design-gh-actions-release.md` | 原映射 design.md 已存在→改 qualified |
| config-master-key-distribution | `domain-split-guide.md` | `guide.md` | |
| deploy-console | `artifact-path-and-deploy-model.md` | `design.md` | 该目录原无 design.md |
| deploy-console | `backend-deploy-effect-tasks.md` | `tasks.md` | |
| deploy-console | `gateway-and-shell-versioned-release.md` | `tech-design-gateway-shell-release.md` | 4 个争 design.md，余 3 改 qualified |
| deploy-console | `monitor-health-single-ssh.md` | `tech-design-monitor-health-ssh.md` | |
| deploy-console | `pipeline-naming.md` | `tech-design-pipeline-naming.md` | |
| deploy-console | `pipeline-edit-ui.md` | `page-spec-pipeline-edit-ui.md` | |
| deploy-console-domain-split | `environment-design.md` | `tech-design-environment.md` | |
| deploy-console-domain-split | `service-env-config-inventory.md` | `inventory-service-env-config.md` | |
| iam-multi-system | `brainstorm.md` | 合并入 `requirements.md`（内容评审） | 真正内容合并，batch 2 |
| kedou-ai-minigram | `design-mp-account.md` | `design.md` | 改名非合并（原无 design.md） |
| kedou-ai-minigram | `requirements-mp-account.md` | `requirements.md` | 改名非合并（原无 requirements.md） |
| pipeline-node-model | `approval-permission-design.md` | `tech-design-approval-permission.md` | |
| pipeline-node-model | `pipeline-configs.md` | `tech-design-pipeline-configs.md` | 原 design.md 已存在 |
| rd-process-model | `TODO.md` | `progress.md` | |
| release-platform | `ui-spec-v5-nodes.md` | `page-spec-v5-nodes.md` | |
| release-platform | `ui-spec-v6-pipeline-scripts.md` | `page-spec-v6-pipeline-scripts.md` | |
| service-config-delivery | `internal-key-delivery-design.md` | `tech-design-internal-key-delivery.md` | 原 design.md 已存在 |
| static-cdn-phase2 | `sync-boundary-script-body.md` | `tech-design-sync-boundary.md` | 原 design.md 已存在 |
| ui-prototype-token-alignment | `整改影响清单.md` | `inventory-impact.md` | impact-list 非白名单→inventory 前缀 |

---

## 3. 状态字段（强制，解决 15+ 种写法混乱）

每个 `requirements.md` / `design.md` 顶部**必须**有一行标准状态声明：

```
> 状态：<枚举> ｜ <YYYY-MM-DD>
```

枚举（封闭集合，禁止自造）：

| 状态 | 含义 |
|---|---|
| `草稿` | 刚建，内容未成型 |
| `需求编写中` | 正在写 requirements |
| `方案设计中` | 正在写 design |
| `待评审` | 写好待用户/团队评审（含「待拍板」「待选择」「待负责人确认」「提案待拍板」等一律归此） |
| `已评审确认` | 评审通过，可开工（含「已定稿」「v1.0 已落码」等） |
| `实施中` | 正在写码（含「PR-A 施工中」「B1/B2 已实施并…」等） |
| `已实现` | 代码完成且验证通过 |
| `已归档` | 作废/合入主干，移 `archive/` |

> 排查发现的历史杂项写法（`待拍板` / `PR-A施工中` / `方案待负责人确认分批顺序` / `B1 已实施并` / `提案，待用户拍板` 等）一律映射到上表，不允许继续出现。

---

## 4. requirements.md 模板（强制章节）

```
# 需求 spec · <feature>

> 状态：<枚举> ｜ <YYYY-MM-DD>
> 关联代码：<真实代码目录，非 specs/ 引用>
> 下游文档：design.md → …

## 0. 一句话背景
## 1. 目标与非目标   （G1.. / NG1.. 表格）
## 2. 已确认前提     （D1..Dn 用户决策留痕，跨会话不丢）
## 3. 角色与场景
## 4. 术语表
## 5. 功能需求（FR）+ 验收判据（EARS）
## 6. 边界与反例（B1..Bn，必须显式处理）
## 7. 非功能需求（NFR）
## 8. 待确认项（未确认则写当前假设）
## 变更日志
```

> **模板已做成可执行形态**：`npm run new:spec -- <slug> [--design]`（`scripts/new-spec.mjs`）
> 直接生成上述 8 章节骨架 + 状态行 + EARS 表头，并自动跑一次门禁自检。
> 手抄章节名是本文件里最容易被抄歪的一步 —— 2026-11-06 实测存量 8 份 `requirements.md`，
> §4 八章节全齐的只有 2 份，其余语义齐全但标题各写各的（「需求辨证」「验证判据表」…）。
> **所以模板不能只写在文档里，必须有可执行入口。**

### 4.1 验收判据格式（EARS，强制）

```
当〈触发条件〉时，系统应〈行为〉，使得〈可观测结果〉。
```

示例：
> FR-1.3 当用户输入已存在的 key 时，系统应拒绝保存并返回明确冲突提示，**不得**产生第二条同 key 记录或静默覆盖。

#### 4.1.1 「可证伪」的判定口径（2026-11-06 补，强制于新增/改动）

EARS 三段式只保证句式齐，不保证能判。**一条判据必须至少带 1 个对照锚点**，否则只是意图陈述：

| 锚点类型 | 形态 | 例 |
|---|---|---|
| 可执行 | 测试名 / 脚本命令 / CLI 断言 | `pytest tests/test_key.py::test_dup_key`；`curl -X POST …/api/x → 409` |
| 结构可查 | 接口路径 + 字段名 / 枚举值 / 状态机态名 | `deploy_approvals.status ∈ {pending,approved,rejected}` |
| 数值可量 | 阈值 / 上限 / 时间窗 / 准确率 | 首屏 ≤ 1.5s；并发 50 时错误率 < 0.1% |
| 固定文案 | 固定提示语 / 日志关键字 / 审计 action 名 | 返回「驳回意见必填」；`audit_logs.action='wecom.reject'` |

**反例（无锚点，判不了的）**：「应保持一致」「按原样还原」「不报错」「体验流畅」「合理提示」——
这些只能靠人现场感觉，写进去等于没写。

#### 4.1.2 存量豁免与校验边界（2026-11-06 用户拍板）

- **存量不整改**：2026-11-06 实测 201 条判据中无锚点的 C 档 **36 条（17.9%）**，分布在 3 个 feature，
  其中 `release-platform` 38 条里 **28 条（73.7%，该 feature 状态却写「已实现」）** 最差。**决策：不做专项重写、不开整改工单**，
  随该 feature 下次实质变更时一并改；§4.1.1 只对新增与本次改动生效。
  > 🔴 **本节数字只作背景、不作判据**：上面是 2026-11-06 快照（`c9caba3a`，其中 5 条已补锚点升级，故 41 → 36）。
  > 要当前值一律跑 `node scripts/report-spec-criteria.mjs --json`。规范正文写死数字会变成下一个过期索引。
- **不做内容质量校验**：门禁 `audit-specs.mjs`（R7）只查「有没有可识别判据区与判据行」，**不判判据写得好不好**。
  语义/质量校验一律不做——正则判质量必然误杀（实测 ±5pp 误差），人工评审才是质量的唯一出口。
- 存量清单可随时复现：`node scripts/report-spec-criteria.mjs --json`（只量不设门禁）。

#### 4.1.3 Spec 体积指南（2026-12-14 增补 · notice 不阻断）

> spec 是 AI 实现时的「施工图」：AI 按 FR/章节**分段读**（`read` 带 offset/limit），不整读。
> 单份 spec 过大不是质量缺陷，本指南只提示 + 建议拆，**不做硬门**——避免重蹈 R5「护栏比工作方式更严，逼人凑数改护栏」的覆辙。
> 一个 feature 的 spec 过大，根因通常是 **feature 太大 / 需求与设计没分开 / 没吃满类型化产物**，先诊断再拆。

| 文件 | 建议上限（经验值，非硬门） | 超过建议 |
|---|---|---|
| `requirements.md` | 8KB，1–3 个可独立交付能力 | 先拆 feature，`npm run new:spec` 另开目录 |
| `design.md` | 8KB（总览） | 细节拆 `tech-design-*.md` / `api-design.md` / `page-spec.md` |
| `tasks.md` | 15 项，每项一行绑 V#/FR | 拆 phase / 并行 spec |
| 任意 spec | 带目录 + 编号（FR/V#） | AI 按编号 `read` 只读片段，不整读 |

**拆前判断（命中任一即拆）**：
1. 一个 `requirements.md` 有 >2 个可独立交付/上线的能力；
2. 一级标题 >10 个，或正文 >15KB；
3. `design.md` 同时装着总览 + 多个子系统细节；
4. `tasks.md` 一次改多个服务且互相无依赖；
5. 同一 spec 常被多 agent 并行改（冲突风险）。

**机器判定（待落地，notice）**：`scripts/report-spec-criteria.mjs` 增加 `--sizes` 模式，按 feature 输出字节数/行数/一级标题数，超过上表阈值标 `[体积提示]`；只提示不阻断、不进退出码，与 R8 同口径。

---

## 5. 多 agent 并行用法（对接 vibe coding 多会话痛点）

1. **每个 agent 会话开工前先读 `specs/<feature>/`**——spec 是跨会话/跨 agent 的单一事实源，避免各写各的约定互相覆盖（直接对症你此前遇到的「同一文件互相覆盖」）。
2. **改需求改 spec，不手改代码熵**：发现架构错了 → 改 `requirements.md` / `design.md` → 重新生成代码，而不是在散落会话里 patch。
3. **决策留痕**：用户拍板写进 `D1..Dn`，跨会话不丢；被否决的方案也记一行，免得下一个 agent 又提。
4. **护栏即验收判据**：EARS 判据就是自动化测试的素材，实现偏离 spec = bug。

---

## 6. 与本仓库其他规范的衔接

| 场景 | 真源 |
|---|---|
| 方案怎么写、怎么发 | 团队自己的方案/发布规范（可参考 `docs/SDD-解决方案.md`） |
| 写码前硬门禁 | 团队 hooks / CI；本仓库的 specs 静态门禁是 `scripts/audit-specs.mjs` |
| 交付收尾 | 按团队约定（可参考 `docs/执行卡.md`） |
| 技术债登记/定级 | 按团队自己的流程 |

---

## 7. 验收（本 SOP 自身的验收判据）

机器判据统一由 `scripts/audit-specs.mjs` 承担（CI job `specs-gate`；本地 `npm run check:specs`），
下列带〔机器〕标记的条目跑一次即可判定，不靠人自觉：

- [ ] 〔机器 R2/R3〕`specs/` 下所有 `requirements.md` / `design.md` 顶部含标准 `> 状态：` 字段，且取值属于 §3 封闭集合
- [ ] 〔机器 R1〕无任何 §2.2 禁止命名的文件残留
- [ ] 〔机器 R4〕`specs/` 内相对 markdown 链接无死链
- [ ] 〔机器 R5〕每个 feature 目录满足 §2.1.1 最小要求之一，无空壳目录
- [ ] 〔机器 R7〕每个 `requirements.md` 标题行含可验判据章节（§4 §5 功能需求 / §4.1 EARS）；按语义匹配，不认死标题
- [ ] 〔机器 R8 · notice 不阻断〕统计缺「边界与反例」「变更日志」的 `requirements.md` 份数（不参与退出码）
- [ ] 〔notice 待落地〕`report-spec-criteria.mjs --sizes` 输出体积提示（§4.1.3），与 R8 同口径只提示不阻断
- [ ] 〔机器〕`npm run check:specs` 退出码 0，CI job `规格体系静态门禁` 为绿（任意 worktree 内均可跑）
- [ ] 〔机器〕新开 feature 用 `npm run new:spec -- <slug> [--design]` 生成骨架（按 §1/§4），不手抄章节名
- [ ] 多 agent 并行会话均先读 `specs/<feature>/` 再动手（行为可观测）
