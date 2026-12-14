# SDD Kit · 规格驱动开发落地工具包

> 把「要做什么、不做什么、怎么验」写成版本化的 **spec**，让 AI 按 spec 实现；人只做决策与验收；能机器判定的约束全部下沉到门禁。

这套东西来自 `web_system` 工程 105 个 feature / 434 份 spec 的真实治理经验（含一次全量 spec 体积瘦身），不是某个工具的默认模板。

---

## 先看这两篇

- **想马上用起来** → [`docs/快速上手.md`](./docs/快速上手.md)：5 分钟跑通「接入 → 新建 spec → 门禁 → 交给 agent」
- **接手历史工程** → [`docs/历史工程适配.md`](./docs/历史工程适配.md)：能做到什么程度、会产出哪些 AI 协作文档

---

## 它解决什么问题

| 失效 | 对应解法 |
|---|---|
| 口头需求理解漂移 | spec 作为唯一事实源（`specs/<feature>/`） |
| 跨会话丢上下文 | D 表 + 变更日志 + 状态字段落盘 |
| 多 agent 互相覆盖 | spec 先行 + 一分支一 worktree |
| 「看着对」无法验收 | EARS + 可证伪锚点 + 机器门禁 |
| 文档漂移 | `new-spec` 生成器 + 白名单 + audit-specs 门禁 |
| 规范太重、大文档难读 | 体积指导线 + 拆分模式 + `--sizes` 工具 |

## 包含什么

```text
sdd-kit/
├── AGENTS.md                    # 给 agent 的入口规则（进仓即读）
├── docs/
│   ├── SDD-解决方案.md           # 总览：为什么这么做、五层解法、落地步骤
│   ├── SDD-SOP.md               # 方法真源：命名 / 状态 / requirements 模板 / EARS / 验收
│   ├── 执行卡.md                 # 一页对照：阶段 ↔ 产物 ↔ 命令 ↔ 门禁
│   ├── 快速上手.md               # 5 分钟接入与跑通
│   ├── 历史工程适配.md           # 存量工程能做到什么、产出哪些 AI 协作文档
│   └── research/                # 4 份调研摘要：工具对比 / 课程拆解 / 团队实践 / Agent 上下文
├── .agents/skills/sdd/SKILL.md          # agent skill（跨 agent 复用）
├── scripts/
│   ├── new-spec.mjs             # 新建 feature 骨架（可执行生成器）
│   ├── audit-specs.mjs          # 静态门禁 R1–R8
│   ├── gen-specs-index.mjs      # 生成 specs/README.md 索引
│   ├── report-spec-criteria.mjs # 判据锚点统计 / --sizes 体积提示
│   └── lib/spec-rules.mjs       # 规则常量（命名白名单 / 状态枚举 / 形状判定）
└── specs/example-csv-export/    # 示例 feature（requirements / design / tasks）
```

没有第三方依赖，Node.js ≥ 18 即可跑。

## 快速开始

```bash
npm run check:specs                 # 体系门禁（初始应通过）
npm run new:spec -- my-feature --design   # 新建 feature 骨架
# 按 docs/SDD-SOP.md 写 requirements/design/tasks；状态置为 已评审确认 后开工
npm run check:specs && npm run specs:index:check
npm run specs:sizes                 # 体积提示（只提示，不阻断）
```

命令：

| 命令 | 作用 |
|---|---|
| `npm run new:spec -- <slug> [--design] [--dry-run]` | 新建 feature 骨架；自动跑门禁与索引 |
| `npm run check:specs` | audit-specs 静态门禁（R1–R8） |
| `npm run specs:index` / `specs:index:check` | 生成 / 校验 specs 索引 |
| `npm run specs:sizes` | 每个 spec 的字节/行数/标题数 + `[体积提示]` |
| `npm run specs:report` | requirements 判据的 A/B/C 可证伪性统计（JSON） |

## 接入已有仓库

1. 复制 `scripts/`、`docs/SDD-SOP.md`（可改名）、`.agents/skills/sdd/`、`AGENTS.md` 到你的仓库；
2. 把 `package.json` 的 scripts 加到你的 `package.json`；
3. 建 `specs/` 目录；按 `docs/SDD-SOP.md` 的章节目录开始用 `new:spec`；
4. 可选：CI 增加 `npm run check:specs` + `npm run specs:index:check`；
5. 需要 agent 自动遵循的：确保宿主会读 `AGENTS.md` 或挂载 skill（见 `docs/SDD-解决方案.md` §8）。

## 方法速览

```text
L0 上下文   AGENTS.md（触发规则 + 指针）
L1 规格     specs/<feature>/：requirements / design / tasks + 类型化产物
L2 流程     sdd skill：Specify → Clarify → Plan → Tasks → Implement → Verify
L3 门禁     audit-specs R1–R8 + CI specs-gate
L4 度量     report-spec-criteria / --sizes
```

- **requirements.md**：8 个固定章节（背景 / 目标与非目标 / 前提 / 角色 / 术语 / FR+EARS / 边界与反例 / NFR / 待确认）；每条判据至少 1 个**可证伪锚点**（命令、接口字段、阈值、固定文案）。
- **状态**：`草稿 / 需求编写中 / 方案设计中 / 待评审 / 已评审确认 / 实施中 / 已实现 / 已归档`——状态就是流程真相。
- **文件命名白名单**：`requirements.md`、`design.md`、`tasks.md`、`api-design*`、`page-spec*`、`tech-design*`、`review*`、`progress*`、`glossary`、`index`、`handoff`、`guide*`、`inventory*`、`proposal*`、`adr*`、`decision*`；非 md 仅 `prototype.html`。
- **体积指导线**：requirements / design ≤ 8KB；任意 spec ≤ 15KB；超了先拆（`docs/SDD-SOP.md` §4.1.3）。

## 设计原则（踩过的坑）

- 门禁只做**机器能判的**；语义质量留给人评审。
- 新门先 notice / warn 跑观察期，升级要数据；**误杀比漏拦更贵**。
- 存量缺口用基线隔离，**不要逼人批量糊弄回填**。
- EARS 只是句式，**可验证性取决于锚点**。
- **大 spec 通常意味着 feature 太大**，先拆 feature，再把细节外移（并在原位留指针）。
- 规范必须可执行：模板做成生成器（`new-spec`），不要只放在文档里。

## 来源

`web_system` 的 SDD 实践（SOP v1.3、`audit-specs` 门禁、`sdd` skill、体积治理）。更详细的背景、业界对比与版本取舍见 `docs/SDD-解决方案.md`；调研依据见 [`docs/research/`](./docs/research/README.md)。

## 许可

[MIT](./LICENSE)
