# 调研笔记（摘要）

> 这 4 份笔记解释了这套 SDD 做法的来源与取舍。
> 这里是**摘要**：结论、对比表、参考链接；完整调研材料为内部文档。

| # | 文件 | 内容 |
|---|---|---|
| 1 | [`01-行业SDD规范与工具对比.md`](./01-行业SDD规范与工具对比.md) | IEEE 1016 的传统 SDD vs AI 圈 Spec-Driven Development；spec-first / spec-anchored / spec-as-source；Spec Kit / Kiro / OpenSpec / Tessl / cc-sdd；我们的四条判断 |
| 2 | [`02-DeepLearning.AI-SDD课程规范拆解.md`](./02-DeepLearning.AI-SDD课程规范拆解.md) | DeepLearning.AI × JetBrains 短课的规范：三份宪法 + 三份 feature spec + 三问访谈 + skill 化；我们借鉴与不照搬的部分 |
| 3 | [`03-业界SDD团队实践案例.md`](./03-业界SDD团队实践案例.md) | Ford / Nulab / FIXER / Nissan / 腾讯云 / Thoughtworks 的实践与踩坑；共识、坑、对做法的改变 |
| 4 | [`04-Agent上下文注入与模式机制.md`](./04-Agent上下文注入与模式机制.md) | DSH「模式」= Agent preset；persona / AGENTS.md / prompt section / skill / 命令 五个上下文通道；五层架构的由来 |

## 一句话

这些调研没有让我们照搬任何一家，而是形成了自己的取舍：**用 EARS + 锚点保证可验证，用状态 + 门禁保证不漂移，用分档和体积治理保证不把流程做重，用 AGENTS.md + skill 保证跨 agent 复用。**
