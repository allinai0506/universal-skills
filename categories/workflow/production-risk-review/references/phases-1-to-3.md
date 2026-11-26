# 第一至第三阶段：改动理解、影响分析与 Bug 推演

## 第一阶段：理解（不要急着看代码）

审计第一件事不是 Review，而是回答：**这个 PR 到底改变了什么？**

必须输出下表（每项无改动也要显式写"无"）：

| 项目       | 内容 |
| ---------- | ---- |
| 修改目的   |      |
| 修改模块   |      |
| 修改流程   |      |
| 修改数据库 |      |
| 修改缓存   |      |
| 修改接口   |      |
| 修改配置   |      |
| 修改权限   |      |
| 修改第三方 |      |

然后继续问：**真正受影响的地方有哪些？**

不是"修改了 UserService"，而是"所有调用 UserService 的地方"。必须画调用链：

```
Controller -> Service -> Domain -> Repository -> MySQL -> Redis -> MQ -> 第三方
```

任何节点都不能遗漏。用 Grep/SearchCodebase 找出每个改动符号的全部调用方，不允许只读 diff。

---

## 第二阶段：影响分析（Dependency Expansion）

这是整个审计最重要的一步。不断问自己：

```
如果这里变了，还有谁依赖它？
```

示例推演：

```
改了 DTO
  -> 谁引用 DTO？
  -> 有没有旧接口？
  -> 有没有前端页面/小程序？
  -> 有没有 SDK/对接方（泛微OA、NCC、福寿康）？
  -> 有没有导出（Excel/PDF）？
  -> 有没有报表/统计（dashboardStats）？
```

**直到没有新的影响为止。**

不要只 Review 代码，Review 依赖。

NexusArchive 特定扩散点（必须逐一检查）：

- 归档链路 ID（批次/凭证/文件 ID）必须保持 `String`，禁止改 `Long`
- `sys_doc_field_definition` 配置驱动的单据解析逻辑，接口 `/api/v1/integration/documents` 按 `sourceSystem` 复用
- 全宗隔离：`fonds_code` / `X-Fonds-No` / `FondsContext` 相关改动必须检查跨全宗数据泄漏
- Redis 缓存 key 维度变更（dashboardStats、groupedFonds、fondsScope）必须评估旧缓存失效
- Flyway 迁移：禁止修改已发布文件（checksum 红线），只能新增版本
- 8 个保留字段（voucherType, businessDate, amount, counterparty, summary, sourceSystem, fondsCode, fiscalYear）禁止在 displayFields 中重配

---

## 第三阶段：Bug 推演（Reverse Thinking）

不要问"有没有 Bug"，应该问：

```
如果线上炸了，最可能为什么？
```

然后持续问"为什么"直到根因。示例：

```
数据库锁死
  为什么？← SQL 变慢
  为什么？← 索引失效
  为什么？← 新增 OR 条件
```

对本次改动至少做 3 条独立的故障推演链，每条推演到根因并给出证伪/证实证据。
