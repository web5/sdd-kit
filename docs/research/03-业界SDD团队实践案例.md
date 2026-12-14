# 03 · 业界 SDD 团队实践案例（摘要）

> 调研时间：2026-12；方法：读团队 / 公司的公开分享，优先「真实复盘」而非工具官网营销案例。
> 核心判断：**SDD 还没有统一标准；最有价值的是带失败经验的复盘。**

## 1. 案例总览（含可信度）

| # | 来源 | 用什么 | 成果 / 结论 | 可信度 |
|---|---|---|---|---|
| 1 | **Ford**（2026-05） | 自建 SDD 流水线 | 43 仓库 / 4 万行陌生代码 **8 周 → 3 周**、QA 周期 -50%；但**多数工程师抵制**，并诚实拆解三个摩擦点 | ⭐⭐⭐⭐⭐ 单点自述，最诚实 |
| 2 | **Nulab**（日本，半年） | OpenSpec（开发 + 维护） | PR 后手回退明显减少；沉淀一套 rules；踩了「小改动过重」的坑 | ⭐⭐⭐⭐ 真实工程博客，细节最多 |
| 3 | **FIXER**（日本） | Spec Kit（Scrum 团队） | 上游就发现漏项、阶段清晰；早期，承认「团队最佳实践未定型」 | ⭐⭐⭐ 早期记录 |
| 4 | **Nissan / NTCNA** | Kiro（企业） | 70 人试点 → 34 用例、1500h/年、$1M 价值；spec-first + steering 编码组织标准 | ⭐⭐⭐ 厂商案例，数字打折看 |
| 5 | **腾讯云**（dogfooding） | 自研（99.9% 代码交给 AI） | 教训：**spec 与实现脱节会变废纸**；要「审阅-挑战-修正」循环 + 大需求拆小 | ⭐⭐⭐ 定性 |
| 6 | **Thoughtworks Radar** | Spec Kit（多团队棕地试点） | 好宪法涵盖 scope / domain / standards；粗糙面 = 冗长 markdown、过度防御性检查 | ⭐⭐⭐⭐ 独立评估，非营销 |

## 2. 跨团队反复出现的「成功经验」

| 共识 | 谁说的 | 一句话落地 |
|---|---|---|
| **分档路由，别一刀切** | Ford（75% 简单活被拖慢 3.5×）、Nulab（单文件直接改） | 复杂 / 多文件 / 陌生代码才走全流程；简单改动直做 |
| **先对齐需求 / 宪法，再生成 spec** | Ford、腾讯云、FIXER（Clarify + 仕様調整会議） | 垃圾输入会变「规范化的垃圾」，spec 漂亮 ≠ 需求对 |
| **验证必须可执行** | Nulab（tasks 测试用例名 = 测试函数名）、DeepLearning.AI 课（validation.md） | 验收写成命令 / 断言 / 测试名，不是「看着对」 |
| **人审放 spec / plan 阶段** | Ford（Spec / Plan 两道人工门）、Nulab（design 找方向偏、tasks 找测试少） | 审查精力花在边界清晰、决策明确处，不在几千行代码上 |
| **规则持续沉淀** | Nulab（review 反复指出的写进 config.yaml rules） | 别每次靠 prompt 提醒，把「易错点」固化成规则 |
| **spec 与代码同步** | Nulab（delta + archive）、腾讯云（纳入 spec 管理） | 没有「活基线」机制，spec 迟早变废纸 |
| **AI 先审、人再审** | Nulab（Copilot / Claude 先审 artifacts） | 减少人读的 markdown 量 |

Ford 的任务分布数据（决定「该不该上全流程」的核心判据）：

| 任务类型 | 占比 | 不走流水线 | 走流水线 | 净效果 |
|---|---|---|---|---|
| 简单（<50 行，单文件） | 75% | 10–15 min | 30–40 min | **慢 3.5×** |
| 中等（50–200 行，2–5 文件） | 15% | 40–80 min | 45–90 min | **打平** |
| 复杂（200+ 行，跨仓库） | 10% | 8 周 | 3 周 | **快 3×** |

## 3. 反复出现的坑

| 坑 | 实证 |
|---|---|
| 小改动被流程拖死 | Ford：简单活 3.5× 慢；Nulab：4 行修复 → 约 100 行 spec 文件 |
| spec 批准是「认知技能」 | Ford：「我不写码就不知道有没有漏」；photo upload 缺限流、EXIF 泄露 GPS |
| AI 产出规模 vs 人审能力 | Ford：2403 行 PR 晾 7 天；拆 100 个任务又失控 |
| markdown 过载 | Thoughtworks：冗长输出增加认知负担；Fowler 同结论 |
| 漂移 / 归档遗忘 | Nulab：合并后忘 archive；腾讯云：spec 与实现彻底脱节 |
| 同文件并发冲突 | FIXER：同一页面两个功能并行，合并撞同一文件 |

## 4. 这些案例如何改变了我们的做法

- **分档**：不是所有改动都走全套 SDD；小任务直做，复杂任务才上规格 + 门禁。
- **门禁克制**：门禁只做机器能判定的；新门先 notice / warn；误杀比漏拦更贵。
- **规则沉淀**：review 反复指出的问题写进 SOP / skill / 检查表，而不是每次 prompt 提醒。
- **体积治理**：大 spec 通常说明 feature 太大；先拆 feature，再移细节。
- **人审前置**：把审查放在 spec / plan 阶段，而不是几千行代码上。

## 5. 参考

- Ford：《Spec-Driven Development Worked. Most Engineers Still Resisted It.》：<https://github.com/surajsrivastav/suraj-site/blob/main/docs/papers/spec-driven-development.md>
- Nulab：《開発と保守で OpenSpec を半年使ってみた》：<https://nulab.com/ja/blog/nulab/blog-relay-2026-winter-openspec/>
- FIXER：《Spec Kit を用いたチーム開発：導入のきっかけと所感》：<https://ascii.jp/elem/000/004/394/4394816/>
- Nissan / NTCNA（Kiro 案例，厂商口径）：<https://kiro.dev/case-studies/nissan/>
- 腾讯云 InfoQ：《把 99.9% 代码交给 AI：腾讯云一次「吃狗粮」的工程实验》：<https://www.infoq.cn/article/d1cu8AjsPsMZoMQVRlcr>
- Thoughtworks Radar · GitHub Spec Kit：<https://www.thoughtworks.com/en-us/radar/languages-and-frameworks/github-spec-kit>
