# 设计 · example-csv-export

> 状态：已评审确认 ｜ 2026-12-14
> 上游：`requirements.md`

## 1. 方案

- 路由：`GET /api/items/export`，复用列表查询，附加 CSV 渲染。
- 响应：`Content-Type: text/csv; charset=utf-8`，`Content-Disposition: attachment; filename="items-YYYYMMDD.csv"`。
- 文件头：`\uFEFF` + 表头 `id,name`。

## 2. 失败与边界

- 未登录 → 401；参数非法 → 400；空结果 → 仅表头。
- 不实现异步与列自定义（见 `requirements.md` 非目标）。

## 3. 测试

- 单测覆盖 FR-1 / FR-2；集成测试按 `requirements.md` §5 的判据命令执行。

## 4. 回滚

- 关闭路由即可完整回滚，无数据迁移。
