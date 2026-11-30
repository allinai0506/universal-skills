## 7. 结构健康（透镜 B — 不可用"测试全绿"驳回）

### 7.1 依赖方向与分层合理性（ArchUnit 绿 ≠ 方向合理）

- **MAJOR** 新增跨模块引用（尤其 domain→domain）时，必须在报告中给出方向选择的推理：
  - 反向引用是否会形成循环（`git grep "com.xiyu.bid.<对端模块>"` 查既有方向）？
  - 共享常量/类型放在哪一侧是最优解？有没有第三方共享位？
  - 该方向是否有既有先例（方向约定本身可能是历史决策，先例≠免审）？
- ArchUnit 只编码"禁止什么"，回答不了"这个位置/方向是否最优"——后者是判断题，必须附推理文字。
- **注意**：对"已被 wiki/lessons 正当化的历史决策"也要保留质疑权——先例是证据，不是豁免。

### 7.2 常量/全局参数影响面（命令模板，不靠自觉）

- **MAJOR** PR 改动任何 `static final` 常量、全局参数（如 `CONTEXT_AFTER_LINES`）、关键词表、阈值时，必须列出全部使用方并逐一评估非目标场景：

```bash
# 改动的常量/参数逐个跑：
git grep -n "<常量名>" -- backend/src/main/java
git grep -n "<常量名>" -- document-converter-sidecar src/
```

- 评估问题：该参数是否只影响目标场景？非目标场景（其他模块/其他业务路径）受不受影响？影响多大（如 token 消耗、召回率、误报率）？是否需要差异化策略（目标场景局部放宽、其余保持不变）？

### 7.3 复杂度与可读性（轻量判据，不引重型工具）

- **MAJOR** 单个方法分支点（`continue`/`break`/`return`/`throw` 合计）> 5 或嵌套 > 3 层 → 必须提出"提取方法"建议（如返回枚举 `KEEP/SKIP/PASSTHROUGH` 的分类方法）。
- **MAJOR** 循环体内含 3 个以上 `if-continue` 隐式编码的优先级判据 → 建议显式化（分类函数/策略表）。
- **MINOR** 魔法数哨兵值（如 `return -1000`）应提取为具名常量或改用 `Optional` 表达。
- **MINOR** 嵌套遍历消除算法（O(n²) `stream().noneMatch(...contains...)`）在数据增长前可读性优先：注释写清"保留不被更长词包含的词"语义。
- **MINOR** 多个常量词表高度重叠（>50% 交集）时，要求 Javadoc 明确各自职责边界，或用组合/差集定义消除重复。

### 7.4 "两层互救"反模式检测（PR !2399 教训）

- **MAJOR** A 层"跳过/过滤"、B 层"守卫抢救"的耦合结构必须标出：正则判跳过 + 提取器守卫捞回、拦截器丢弃 + 下游重试兜底等。特征：注释中出现"已知误杀面""兼容保留""由 X 侧守卫保留"字样。
- 要求：优先在单层内消除误杀（收窄判据）；确需两层协作时，两端必须各有锚定测试，且在两处代码注释中互相指向。
- **MINOR** 同一文件内风格改动（for→stream、多行→单行）与功能改动混排（特征：大行数变动但净增 ≈ 0）→ 建议拆独立 commit。
- **MINOR** 跨语言/跨进程契约（Java ↔ Python 关键词表等）若仅靠注释约束 → **MAJOR**，必须有自动化校验（如 `scripts/check-keyword-sync.mjs`）。

---

## 8. 交付就绪（透镜 C — 不可用"行为正确"驳回）

### 8.1 合入状态硬清单（第 0 步快照异常项在此收口）

- **CRITICAL** `mergeable: false` → 阻断合入，提示 rebase 并列出冲突文件（`git merge-tree` 定位）。
- **CRITICAL** CI 未通过 / 未跑完 → 阻断。
- **MAJOR** PR body 项目复选框（知识沉淀 / wiki 回填 / 测试证据）未勾选且对应改动缺失。
- 工具：`scripts/gitee-pr-helper.sh check <num>`（打印 mergeable）；`scripts/gitee-pr-helper.sh merge <num>` 合入前会强制断言 `mergeable=true`（逃生阀 `GITEE_PR_FORCE_MERGE=1`）。

### 8.2 commit 卫生

- **MINOR** 风格改动与功能改动混在同一 commit（见 §7.4 特征）。
- **MINOR** commit 数量与改动规模不匹配（单个巨型 commit 无法分域审查）。
- **MINOR** 误用旧提交消息（`git commit -C` 复用）→ 检查最新 commit message 与实际改动匹配。

### 8.3 仓库卫生

- **MAJOR** 生成物/笔记类文件（`implementation-notes.html`、`ui_mvp_preview.html` 等）被改动或新增入库 → 提示迁移到 `docs/` 或加入 `.gitignore`。
- **MINOR** 根目录新增游离 `*.md` 笔记（应进 `docs/` 对应目录，见知识沉淀纪律）。
- **MINOR** 追踪的符号链接/文件被本地删除（会挡住 rebase）→ `git checkout -- <path>` 恢复。

### 8.4 跨语言契约自动化（§7.4 的工程化配套）

```bash
node scripts/check-keyword-sync.mjs
# 契约两侧（Java PriceScoringKeywords ↔ Python converter.py 关键词元组）不一致即失败；
# 仅一侧存在（单边新增契约）同样失败，防"加了 Java 忘加 Python"的静默回退。
```

---

## 9. 专项深度审计（透镜 A — 按 diff 特征触发，见审查原则 9）

> 本节为触发式审计：未命中触发条件不空跑，命中则**强制穷举**，不得以"测试全绿 / 自动化通过"跳过。

### 9.1 Record/DTO 字段增改透传审计

**触发条件**：diff 中新增、重命名或修改了核心领域 Record / DTO / Entity 的字段（含 record 组件字段、getter/setter、`@JsonProperty` 别名）。

**强制动作**：穷举该类型所有构造器调用点与映射点，断言每个中转管道正确传播新字段。

```bash
git grep -n "new <RecordName>(" -- backend/src/main/java
git grep -n "<RecordName>" -- backend/src/main/java | rg -i 'copy|convert|toDto|toEntity|of\(|from\('
```

**逐点断言**：
- **构造参数漏传** — 新字段是否在所有 `new XxxRecord(...)` 调用点被显式传入？（record 固定位置构造参数漏传会静默错位）
- **命名位置记录** — 比对每个调用点的参数顺序。
- **映射管道缺口** — `BeanUtils.copyProperties` / MapStruct 源/目标两侧是否都声明了新字段。
- **序列化边界** — 是否影响 JSON 序列化（`@JsonProperty`、`@JsonIgnore`、DTO 跨服务契约）。
- **持久化边界** — Entity 增字段是否配套 Flyway 迁移（见 §4.3）、查询投影是否缺该字段。

**判定**：任一调用点漏传/错位/映射缺口 → **CRITICAL**，写清文件:行号与影响路径。

### 9.2 新组件挂载与三态降级审计

**触发条件**：diff 新增 Spring Bean（`@Component` / `@Service` / `@Repository` / `@Configuration` 中的 `@Bean`）或提取出新的策略/接口实现。

**强制动作**：
```bash
git grep -n "<新Bean类名>" -- backend/src/main/java
git grep -n "class .*Test" -- backend/src/test | rg -i "<新Bean|策略接口名>"
```

**三态降级断言**（缺一类即 **MAJOR**）：
- **有 Bean 正常** — 存在至少一个该 Bean 生效的路径测试。
- **无 Bean 降级** — 组件缺失时主链路有明确 fallback 且被测试覆盖（或有直接失败依据）。
- **抛异常降级** — 组件抛异常时不拖垮主链路（有 try-catch / 熔断 / 降级返回值及测试）。

**补充检查**：多实现选型（`@Primary` / `@Qualifier` / `Map<String, T>`）与构造器内 IO/配置风险（未兜底异常风险 → **CRITICAL**；孤儿 Bean → **MAJOR**）。

### 9.3 逐行 Nullability 逆向攻击

**触发条件**：diff 新增/修改了含入参或 getter 返回值调用的代码。

**强制动作**：默认假设每个入参和 getter 返回值为 null，逐行检查 NPE 风险（命中任一项且链路上无 `@NotNull` / `Objects.requireNonNull` 前置保证 → **CRITICAL**；有隐式前置保证 → **MAJOR**）：
- **包装类型拆箱** — `Boolean` 直接 `if (flag)`、`Integer` 算术、`Long` 比较
- **Optional 直接取值** — `.get()` 未先 `isPresent()` / `orElseThrow()`
- **String 未判空即操作** — `.length()`、`.substring()`、`.trim()`、`.toLowerCase()`、`v.equals("x")`
- **集合/数组未判大小** — `.get(0)` / `list[0]` / `.getFirst()` / 未判 null 迭代
- **getter 链式穿透** — `a.getB().getC().getD()` 中间节点无判空
- **方法返回值信任** — 对 `findById()` / `findByXxx()` / `getXxx()` 直接解引用

```bash
git diff origin/main...<branch> -- backend/src/main/java | rg -nE '\.get\(\)|\.length\(\)|\.substring\(|\.getFirst\(|\.get\(0\)|if\s*\([a-zA-Z_$][\w$]*\)\s*\{'
```

---

## 审查结论模板

```
## Code Review 结论

### 状态快照（第 0 步）
- mergeable: true / false（冲突文件: ...）
- commits: N | 文件数: N | +N / -N
- git diff --check: 通过 / 异常（列出文件:行号）
- 生成物文件卫生: 通过 / 异常（列出）
- 跨语言契约检查: 通过 / 失败 / 不适用（未触及契约文件）
- 专项深度审计触发: §9.1 / §9.2 / §9.3 / 无触发（触发项必须给出穷举结果）
- 本轮新视角: <本轮看了哪些上轮没看的维度>

### 改动摘要
- 新增: N / 修改: N / 删除: N

### 严重问题（必须修复）
- [CRITICAL] ...（标注所属透镜 A/B/C 及 §9.x 触发项，如有）

### 重要问题（建议修复）
- [MAJOR] ...（标注所属透镜 A/B/C 及 §9.x 触发项，如有）

### 轻微问题（可选修复）
- [MINOR] ...（标注所属透镜 A/B/C 及 §9.x 触发项，如有）

### 自动化结论（命令证据）
- ArchUnit: PASS / FAIL（附输出）
- mvn test: PASS / FAIL（附输出）
- npm run build: PASS / FAIL（附输出）
- check-keyword-sync: PASS / FAIL / N/A
- git diff --check: PASS / FAIL（附输出）

### 判断性结论（附推理，不得用自动化结果顶替）
- 依赖方向: ...
- 影响面: ...
- 复杂度: ...
- 设计合理性: ...

### 重新设计建议（必填，允许"无"，不允许跳过——对抗补丁式收敛）
- ...

### 合入前必做清单（透镜 C）
- [ ] ...

### 最终结论
✅ 可合并 / ❌ 需修复后重审 / ⚠️ 需人工确认
```
