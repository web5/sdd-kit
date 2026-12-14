# 04 · Agent 上下文注入与「模式」机制（DSH 调研摘要）

> 环境：DeepSeek Harness `0.2.2-rc.5`（Desktop），方法：读本机安装包的 README 与源码。
> 目的：回答「SDD 的规则该怎么注入给 agent，才能跨会话、跨 agent 生效」。

## 1. DSH 的「模式」= Agent preset

- 一个「模式」就是一份 `@deepseek-ai/dsh-agent-preset` 声明：`id`、`name`、`description`、`order`、`plugins`（插件列表：persona、工具、skill、子代理、todo、plan 门禁…）。
- 模式挂在 profile 里，出现在新建任务 / 设置模式列表；**session 保存的是 preset id**。
- 旧会话保持它启动时的 composition revision；新模式只对新会话生效。
- 常见混淆：**SDD 模式是 preset**，设计评审门是 plan mode，流程说明是 skill / AGENTS.md——三者在不同层，不能互相替代。

## 2. 五个上下文通道

| 通道 | 何时进上下文 | 用户操作 | 适合放什么 |
|---|---|---|---|
| **persona**（preset 内） | 每次请求的系统提示 | 无 | 身份 + 5–10 行铁律 |
| **AGENTS.md** | 首个请求作为 baseline；嵌套目录在成功读写后补入 | 无（文件在仓库里） | 项目流程、命令、模板路径 |
| **prompt section 插件** | 每次请求 | 无 | 想绕过 skill、又不想用 persona 的常驻政策 |
| **skill** | 目录首请求注入；正文按需加载 | 无（自动）；`/name` 可显式触发 | 分阶段步骤、提问模板、检查清单 |
| **命令** | 不进模型上下文 | 手动 `/name` | 确定性动作（生成骨架、校验）；**不能注入 prompt** |
| 默认模式（触发层） | — | 设一次 | 让新会话自动进入某个模式 |

关键结论：

- **skill 不需要每次手动触发**：会话首请求会注入技能目录（name + 描述），模型按需加载正文。
- **命令不能注入 prompt**：`/specify` 不会「让模型开始写规格」；入口只能是自然语言 + skill 自动加载。
- **AGENTS.md** 是「进仓即读」的项目级规则，最适合承载 SDD 触发规则与命令。
- **plan mode 是软约束**（所有工具仍可用）；真正的硬门是 sandbox / pre-commit / CI。

## 3. 五层架构（我们最终采用的形态）

```text
L0 常驻（极小）     persona / AGENTS.md：铁律 + 触发条件 + 产物路径
L1 按需（说明）     skill：阶段步骤、提问模板、检查清单
L2 按需（文件）     specs/templates 等：用时才读
L3 强制（硬约束）   hook / CI / 沙箱权限
L4 度量             门禁日志、判据统计、返工记录
```

原则：高频稳定 → L0；高频多变 → L1；低频且重 → L2；必须阻断 → L3。

## 4. SDD 阶段 ↔ Agent 能力

| SDD 阶段 | 产物 | Agent 能力 | 强度 |
|---|---|---|---|
| 宪法 / 原则 | `AGENTS.md`、宪法 | AGENTS.md + skill 引导 | 软 |
| Specify | `requirements.md` | 写文件 + 提问 | 软 |
| Clarify | 无 `[NEEDS CLARIFICATION]` | 提问工具 | 软 |
| Plan / 评审 | `design.md` | plan mode（审批 / 审查） | 软 |
| Tasks | `tasks.md` | todo / 任务板 | 软 |
| Implement | 代码 + 测试 | bash / fs / jobs / 子代理 | 软 |
| Verify | 验收证据 | 跑测试 / 交付 | 软 |
| 硬门禁 | 提交 / PR 拦截 | 沙箱、pre-commit、CI | **硬** |

## 5. 这些调研如何落到我们的做法里

1. **规则放仓库**：`AGENTS.md`（触发规则）+ `docs/`（方法）+ `.agents/skills/sdd/SKILL.md`（步骤）；不写死在某个 prompt 或某个工具的聊天设置里。
2. **流程靠 skill 自动加载**，不是因为每次手动执行；`/sdd` 只是快捷入口。
3. **把门禁放 L3**：spec 静态门禁（`audit-specs`）在 CI 跑；写码前的硬门按团队环境决定（有 hook 的宿主用 hook，没有的靠 pre-commit / CI 兜底）。
4. **plan mode 当设计评审的软门禁**，但明确它不拦工具；需要硬约束时用权限 / 沙箱。

## 6. 局限（别当事实用）

- 本文基于 DSH 特定版本（0.2.2-rc.5）的安装包；不同版本的插件名 / 配置字段可能变化。
- 不同宿主（CodeBuddy / Claude Code / Codex / DSH / pi 等）的 skill 与 hook 目录不同；本项目只保证 `AGENTS.md` + `.agents/skills/` 这一层通用约定，其它按宿主配置。
