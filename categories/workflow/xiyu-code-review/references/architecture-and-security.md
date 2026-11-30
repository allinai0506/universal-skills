## 1. 架构边界（ArchUnit — CI 红线）

运行 `ArchitectureTest.java` 中对应的 11 条规则，禁止只看文件 diff 而不跑测试。

### 1.1 Controller ↔ Repository 隔离

- **CRITICAL** 新模块（calendar, collaboration, competitionintel, scoreanalysis, roi, versionhistory, documenteditor, documentexport, documents, settings, fees, projectworkflow, resources, casework, analytics）的 Controller 是否直接依赖了 `..repository..`？
- **CRITICAL** auth/tender/batch/export/bidresult/approval 的 Controller 是否直接依赖了 `..repository..`？

```bash
cd backend && mvn test -Dtest=ArchitectureTest -q
# 或只看特定规则：
mvn test -Dtest=ArchitectureTest#strict_module_controller_should_not_depend_on_repository -q
```

### 1.2 Entity 纯净性

- **CRITICAL** 所有 Entity（带 `@Entity` / `@MappedSuperclass` 注解）是否依赖了 `..service..` 或 `..controller..`？
- **CRITICAL** JPA Entity 是否放置在 `domain/application/controller/service/repository` 包下？（必须在 `..entity..` 或 `..persistence.entity..`）

### 1.3 DTO 边界

- **CRITICAL** 新模块 Controller 是否直接返回了 Entity 类型？
- **CRITICAL** DTO 是否依赖了 `..service..`？
- **CRITICAL** 已完成 DTO 收口的模块（historyproject, settings, projectworkflow, analytics）的 DTO 是否继续依赖了 Entity？

### 1.4 Config 隔离

- **CRITICAL** `..config..` 包是否依赖了 `..service..`？（RULE 9）

### 1.5 循环依赖

- **CRITICAL** 新模块之间（calendar|collaboration|competitionintel|scoreanalysis|roi|versionhistory|documenteditor|documents）是否存在循环依赖？
- **CRITICAL** 任意两个模块 slice 之间是否存在循环？（排除 admin, ai, demo, platform, service, settings, batch, changetracking, mention, notification, casework, config, integration, tender, task, project, projectworkflow）

### 1.6 模块间依赖边界

- **MAJOR** `documentexport` 是否直接依赖了 `historyproject.repository` 或 `historyproject.entity`？（必须通过 `historyproject.application` / `dto` 访问）
- **MAJOR** `historyproject` 是否反向依赖了 `casework` / `documenteditor` / `documentexport` 内部实现？
- **MAJOR** `documenteditor` 是否依赖了 `historyproject` / `casework` / `documentexport`？

### 1.7 Util 工具类

- **MINOR** 带 `Util` / `Helper` 后缀的类是否依赖了 `..service..` 或 `..repository..`？

---

## 2. 安全配置

### 2.1 权限放大

- **CRITICAL** `SecurityConfig` 是否新增了放行路径（`/api/auth/sessions`、`/actuator/info`、`/h2-console/**`）？
- **CRITICAL** 新增的 `@GetMapping` / `@PostMapping` 端点是否都有权限注解？

### 2.2 密钥管理

- **CRITICAL** 生产代码中是否有硬编码的 JWT Secret、数据库密码、API Key？
- **CRITICAL** `.properties` / `.yml` 中是否有明文密码而非引用环境变量？

### 2.3 跨域与请求

- **MAJOR** CORS 配置是否指定了明确的 allowedOrigins（而非 `*`）？
- **MAJOR** 文件上传接口是否有大小限制和类型校验？

### 2.4 通用安全

通用检查参考 `security-review` 技能，重点检查：
- 输入校验（`@Valid`、`@NotNull`、`@Size` 等）
- SQL 注入（JPA `?` 参数化，禁止字符串拼接）
- XSS（用户输入写入响应前是否转义）
- 日志脱敏（用户敏感信息是否在日志中脱敏）
