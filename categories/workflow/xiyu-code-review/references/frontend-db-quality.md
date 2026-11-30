## 3. 前端规范（WeChat + Vue/React）

### 3.1 Design Token 一致性

- **MAJOR** CSS 中是否出现硬编码颜色（`#rgb`、`#rrggbb`）而未使用 CSS 变量（`var(--xxx)`）？
- **MAJOR** CSS 变量是否来自 `variables.css` / `tokens.css` 定义？
- **MINOR** 尺寸/间距是否使用 Design Token 而非硬编码数字？

```bash
# 颜色硬编码检测
rg '#([0-9a-fA-F]{3}){1,2}(?![[:alnum:]])' --type css -C 2 \
  | rg -v var\(
# 或在前端目录运行：
npm run lint:style
```

### 3.2 Mock / Demo 残留

- **MAJOR** 是否有 `isMockMode`、`demoPersistence`、`frontendDemo`、`USE_MOCK` 等标志导致生产代码走了 mock 分支？
- **MAJOR** `mock.js`、`mock-adapters/`、`__mocks__/` 是否还在被 import？
- **MINOR** `.env.mock` 或已删除配置的引用？

### 3.3 微信小程序特定

- **MAJOR** `wx.request` / `wx.connectSocket` 是否使用 HTTPS（生产环境）？
- **MAJOR** storage key 是否加项目前缀避免冲突？
- **MINOR** 是否在 `onShow` / `onLaunch` 中做了非必要的同步 storage 读写？

---

## 4. 数据库迁移（Flyway + MySQL 8.0）

### 4.1 版本与位置

- **CRITICAL** 迁移文件是否在 `src/main/resources/db/migration-mysql/` 目录？（不是废弃的 `migration/`）
- **CRITICAL** 版本号是否严格递增（大于当前最大版本）？
- **CRITICAL** 是否修改了已合入 main 的迁移文件？（已应用的迁移 checksum 不能变，修改 schema 必须创建新版本）

```bash
# 验证只有新文件被修改
git diff origin/main -- backend/src/main/resources/db/migration-mysql/ \
  | rg '^[+-][^-]' \
  | rg -v '^...' \
  | rg -v '^[+-]--' \
  | wc -l
# 如果 > 0，说明有旧文件被修改
```

### 4.2 MySQL 8.0 兼容性

- **CRITICAL** 是否使用了 H2 特有语法？（如 `VARCHAR_IGNORECASE`、`MODE=MySQL` 方言函数）
- **CRITICAL** 是否使用了 H2 保留关键字作为列名（`value`、`key`、`user`、`rank`、`groups` 等）？
- **CRITICAL** 多个 `VARCHAR(5000)` 以上的列是否会导致 MySQL 行大小超限（utf8mb4 下 65KB 上限）？超过时应使用 `TEXT` 类型。

### 4.3 增量字段

- **MAJOR** 新增 `@Version` 乐观锁字段时，迁移中是否包含 `ADD COLUMN version BIGINT NOT NULL DEFAULT 0`？
- **MAJOR** 新增非空字段时，迁移中是否有 `DEFAULT` 值或先允许 null 再 `UPDATE ... SET xxx = xxx DEFAULT` 再 `ALTER ... NOT NULL`？

### 4.4 锁表风险

- **MAJOR** `ALTER TABLE ... ADD COLUMN` 在 MySQL 8.0 online DDL 支持下通常安全，但涉及 `CHANGE COLUMN`、`DROP COLUMN`、添加有外键约束的列 时会锁表，是否评估过影响？
- **MINOR** 回滚脚本 `U{version}__{description}.sql` 是否存在且语法正确？

---

## 5. 代码质量

### 5.1 文件膨胀

- **MAJOR** 单文件行数是否超过 200 行（软上限）/ 300 行（硬上限）？
- **MAJOR** Controller / Application Service 中是否塞入了业务逻辑？（应下沉到 domain policy 或 service）

```bash
# 行数检查
rg '\.java$' --stats \
  | rg ':[0-9]{4,}' \
  | awk -F: '{print $1, $2}' \
  | sort -t' ' -k2 -rn \
  | head -20
```

### 5.2 返回值设计

- **MAJOR** `void` 方法是否隐藏了业务状态变化？（纯核心应返回值，void 只能在框架边界使用）
- **MINOR** `Optional` 是否正确使用（不用 `isPresent()` 判断后 `get()`，应用 `map()`/`flatMap()`/`orElseThrow()`）

### 5.3 日志规范

- **MINOR** 敏感字段（密码、token、手机号、身份证）是否在日志中脱敏？
- **MINOR** 错误日志是否包含足够上下文但不暴露内部实现细节？

### 5.4 测试覆盖

- **MAJOR** 新增的 service/policy 方法是否有对应的单元测试？
- **MINOR** 是否通过了 doc-governance 检查？

```bash
mvn test -q
# 或单独跑 doc-governance
npm run check:doc-governance
```

---

## 6. 构建验证

审查完成后，必须运行以下验证命令并截图结果（注：在 review-workflow 等自动化只读审查沙箱中，自动化构建与全量测试已由主执行器 verify 阶段执行并保证，只读沙箱内严禁重复运行会写入 target/ 等产物的编译/测试命令，亦不得据此报告阻塞或 ESCALATE）：

```bash
# 后端：编译 + 架构测试
cd backend && mvn compile -q && mvn test -Dtest=ArchitectureTest -q

# 后端：全量测试
cd backend && mvn test -q

# 前端：编译检查
cd wechat-miniprogram && npm run build 2>&1 | tail -20

# 前端：代码规范
npm run lint --if-present
```
