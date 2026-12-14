# 任务 · example-csv-export

> 上游：`requirements.md`、`design.md`

## T1 路由实现（FR-1）

- [ ] 实现 `GET /api/items/export`，复用列表查询。
- [ ] 校验分页参数，非法返回 400。

## T2 BOM 与表头（FR-2）

- [ ] 输出以 `EF BB BF` 开头。
- [ ] 首行 `id,name`。
- 依赖：T1。

## T3 验证

- [ ] 执行 `requirements.md` §5 的两条判据命令，记录输出作为证据。
