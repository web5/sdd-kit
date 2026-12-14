# 01 · 行业 SDD 规范与工具对比（摘要）

> 调研时间：2026-12；方法：读各工具的官方文档 / 仓库 + 第三方评测。
> 目的：弄清「我们的 SDD SOP 和业界差在哪」，决定借什么、不借什么。
> 注意：**SDD 没有统一标准**，下面的「规范」都是各工具自己的约定。

## 1. 先分清两个 SDD

| | 传统 SDD | AI 圈 SDD |
|---|---|---|
| 全称 | Software Design Description（软件设计说明书） | Spec-Driven Development（规格驱动开发） |
| 出处 | IEEE 1016-2009 | 2025 年起由 AI 编码工具带火 |
| 关注点 | 设计文档的信息内容、设计语言、设计视角 | 先写规格，再让 AI 生成计划 / 任务 / 代码 |
| 现状 | 仍在企业 / 合同中使用 | 术语仍在扩散，无正式标准 |

## 2. 三种强度（spec 的生命周期）

Thoughtworks 的 Birgitta Böckeler 把市面做法分成三层：

| 层级 | spec 的命运 | 代表 |
|---|---|---|
| **spec-first** | 写完用于这次任务，之后可丢 | Kiro、Spec Kit（实测偏此） |
| **spec-anchored** | spec 长期保留，随功能演进 | OpenSpec |
| **spec-as-source** | spec 是主文件，代码由它生成 | Tessl（愿景 / 实验中） |

## 3. 主流工具 / 规范一眼看

| 工具 | 流程 | 核心产物 | 规范要点 |
|---|---|---|---|
| **GitHub Spec Kit**（GitHub） | constitution → specify → plan → tasks → implement | `.specify/` + `specs/NNN-feature/`：`spec.md`、`plan.md`、`tasks.md`、`research.md`、`data-model.md`、`contracts/`、`quickstart.md` | 命令式；constitution（项目宪法）；模板可被 preset / extension / workflow 覆盖；2026 版已扩成扩展生态 |
| **AWS Kiro**（AWS） | requirements → design → tasks（可 design-first） | `requirements.md`、`design.md`、`tasks.md`；另有 bugfix spec、quick spec | 需求用 **EARS**；每阶段有审批门；task 生成依赖图按 wave 并行；steering 存组织标准 |
| **OpenSpec**（社区） | explore → propose → apply → archive | `openspec/specs/`（活基线）+ `changes/<change>/`（proposal、specs delta、design、tasks）+ `archive/` | 用 **ADDED / MODIFIED / REMOVED delta** 表达变更；轻量、迭代、棕地友好；Thoughtworks Radar 列为 Trial |
| **Tessl**（商业） | 写 spec → `tessl build` 生成代码 | `*.spec.md`；`@generate` / `@test`；另有 spec registry | 追求 **spec-as-source**；1 spec ↔ 1 代码文件；仍在 beta |
| **cc-sdd**（社区，Kiro 复刻） | discovery → requirements → design → tasks → impl | Kiro 风格三件套；tasks 带边界 / 依赖；design 带 File Structure Plan | 以 **Agent Skills** 分发；EARS；TDD + 独立 review 子代理；Kiro spec 兼容 |
| **相邻流派**：Agent OS / BMAD | standards → shape spec → plan tasks → implement；或角色化 agent 流程 | standards 文档、PRD / architecture / stories / tickets | 更像「给 agent 的组织流程 / 角色体系」，不是严格 SDD |

## 4. 我们从中得到的三条判断

1. **差异本质只有四个变量**：产物集（三件套还是全集）、门禁（是否人审 / 机器拦）、spec 生命周期（first / anchored / source）、spec 与代码谁是真源。
2. 我们的 SOP 更接近 **「Kiro 三件套 + OpenSpec 活基线 + 自己的机器门禁」**：采用 spec-anchored，保留 EARS + 可证伪锚点 + 状态字段 + 审计门禁。
3. **不照搬全家桶**：Spec Kit 的多文件默认套件对中小需求过重；Tessl 的 spec-as-source 对非确定生成链风险高；强 IDE 绑定会限制跨 agent 复用。

## 5. 参考

- GitHub Spec Kit：<https://github.com/github/spec-kit>
- Kiro Specs / Feature Specs：<https://kiro.dev/docs/specs/> · <https://kiro.dev/docs/specs/feature-specs/>
- OpenSpec：<https://github.com/Fission-AI/OpenSpec> · Thoughtworks Radar：<https://www.thoughtworks.com/radar/tools/openspec>
- Tessl：<https://tessl.io/blog/how-tessls-products-pioneer-spec-driven-development/>
- cc-sdd：<https://github.com/gotalab/cc-sdd>
- Agent OS：<https://github.com/buildermethods/agent-os> · BMAD：<https://github.com/bmad-code-org/BMAD-METHOD>
- Thoughtworks 的 SDD 工具剖析：<https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html>
