# 第四阶段：Bug 分类检查（固定 Checklist）

不要想到什么查什么。逐项过以下清单，每项给出 PASS/FAIL + 证据：

### 空值
- null / Optional / Empty List / Empty String / `Map.get()` 返回值未判空

### 集合
- ConcurrentModification / 越界 Index / Iterator 删除 / Stream 关闭 / parallelStream 线程安全

### 并发
- 锁粒度与死锁 / CAS ABA / volatile 误用 / ThreadLocal 未清理 / Future 未处理异常 / 线程池耗尽（禁止把 webhook 等 IO 任务塞进 `pdfGenerationExecutor` 这类 CPU 池，必须用 `taskExecutor`）

### 数据库
- 事务边界（多表写入是否同一事务）/ 回滚完整性 / 索引覆盖 / 行锁与死锁 / 慢 SQL / 深分页 / N+1
- 涉及多表写入的 API/Service 必须过 RELIABILITY.md 写操作规范检查清单

### Redis
- 缓存穿透 / 击穿 / 雪崩 / TTL 合理性 / 缓存与 DB 一致性 / 缓存 key 是否含全宗维度（防跨全宗泄漏）

### MQ / 异步
- 重复消费 / 消息丢失 / 顺序性 / 幂等设计

### API 兼容
- 字段删除 / 字段新增（旧客户端是否兼容）/ 字段类型变更 / 默认值变更 / 对接方（泛微OA、NCC）契约是否破坏

### JSON
- 序列化/反序列化对称 / 枚举映射 / 日期格式（JacksonTypeHandler 已注册 JavaTimeModule）/ Long 精度（前端 JS 丢失）/ BigDecimal

### 时间
- UTC / 时区 / DST / LocalDateTime 序列化

### IO
- 文件/Stream/连接是否关闭（try-with-resources）

### 前端（如涉及）
- 权限点精确性（禁止宽 OR 条件，用 computed + every()）/ `react-hooks/exhaustive-deps` / useCallback 包裹 props 函数 / Zustand 精确 selector
- **表单与模型契约对齐**：新建/编辑表单是否覆盖了对应实体/DTO 的全部业务字段？严禁列表展示但表单漏写输入项
- **交互与状态流转防死锁（RULES.md §8）**：检查所有新增的 `disabled`、`readonly` 与状态拦截 `if (status !== 'DRAFT')`。用户在非草稿状态下能否完成必要操作？若不能就地修改，是否有明确的「复制为草稿/创建新版本」入口？无替代链路即判定为交互死锁缺陷（P0 阻断）

### 存量数据兼容
- 新代码对存量生产数据的假设是否成立（字段 null、旧枚举值、旧格式 JSON、历史脏数据）
- Schema/字段语义变更是否需要数据订正脚本；订正脚本是否幂等
- 新增非空约束前，存量数据是否已回填

### 测试与验证证据
- 关键修复/新逻辑是否有对应单元测试或回归测试（缺失即 P1）
- 表单/CRUD 组件测试是否包含提交载荷全字段断言与编辑状态可用性断言
- 已执行 CLAUDE.md 最少验证命令并附输出：前端改动 `npm run lint` + `npm run test:run`；路由/边界/模块改动补 `npm run check:arch` + `npm run modules:validate`；后端改动 `npm run backend:test`（涉及实体/自动填充改动必须通过 `AutoFillEntityContractTest`）
- 验证命令未执行时，对应检查项不得判 PASS
