## 第 1 步：读蓝图

用 `lark-doc` 读取飞书产品蓝图的指定小节，提取功能点列表、权限矩阵、状态流转定义、表单字段要求、边界情况与错误提示要求：

```bash
lark-cli docs +fetch --api-version v2 \
  --doc "https://my.feishu.cn/docx/FgLAdRmFho4QhwxncgAcfxKJn0d" \
  --scope outline --max-depth 5

lark-cli docs +fetch --api-version v2 \
  --doc "https://my.feishu.cn/docx/FgLAdRmFho4QhwxncgAcfxKJn0d" \
  --scope section --start-block-id <章节的block-id> \
  --detail full --format pretty
```

将读取结果记录到 `e2e-coverage/<section>.md`（含蓝图功能点、权限矩阵、状态流转、需测试的边界情况）。

---

## 第 2 步：探现状

```bash
# 搜索与该小节相关的现有 spec 文件
grep -rl "4.3.2\|brand-auth" e2e/ --include="*.spec.js" || echo "未找到"
ls e2e/*.spec.js | sort

# 运行覆盖检测脚本
node .claude/skills/blueprint-e2e/scripts/check-coverage.mjs --section 4.3.2 --verbose
```

---

## 第 3 步：析覆盖缺口

基于第 1 步蓝图分析 + 第 2 步探现状结果，在 `e2e-coverage/<section>.md` 生成缺口表（缺口 ID / 蓝图功能点 / 测试文件 / 现状 / 修复方式）与覆盖率目标（目标 100%）。

---

## 第 4 步：写 / 补 E2E

### 4.1 命名规范与标准结构

- 命名：`e2e/<模块>-<功能>-<场景>.spec.js`（如 `e2e/brand-auth-manufacturer-flow.spec.js`）
- 每个 `*.spec.js` 必须包含 5 个 `test.describe` 分组：
  1. **【正向流程】** — 主功能流程（新增/编辑/作废/详情）
  2. **【权限验证】** — 角色视角检查（每个角色可见/可操作什么）
  3. **【表单校验】** — 字段校验（必填、格式、唯一性）
  4. **【状态流转】** — 状态机验证
  5. **【边界情况】** — 异常与错误处理

### 4.2 辅助函数与骨架生成

```javascript
import { ensureApiSession, injectSession } from './auth-helpers.js'
```

```bash
node .claude/skills/blueprint-e2e/scripts/generate-skeleton.mjs \
  --section 4.3.2 \
  --module brand-auth \
  --out e2e/brand-auth-manufacturer-flow.spec.js
```

### 4.3 注意事项与权限验证标准模式

- **每个测试使用独立用户名**（带时间戳 suffix）避免会话冲突
- **重试策略**：`playwright.config.js` 中 `retries: CI ? 1 : 0`；**截图**：`screenshot: 'only-on-failure'`
- **依赖外部 AI Provider**：用 `test.skip()` 标记并注明原因；**未实现功能**：用 `test.fixme()` 标记
- **路由守卫拦截**：权限不足角色直接访问 URL 时应被拦截
- **权限验证**：用 `await expect(btn).toHaveCount(0)` 检查按钮不存在，不要用 `not.toBeVisible()`（可能误报）

---

## 第 5 步：运行验证

```bash
export XIYU_DEV_CONFIRMED=1
source scripts/dev-env.sh
curl -s http://127.0.0.1:${BACKEND_PORT}/actuator/health
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:${FRONTEND_PORT}

PLAYWRIGHT_BASE_URL=http://127.0.0.1:${FRONTEND_PORT} \
PLAYWRIGHT_API_BASE_URL=http://127.0.0.1:${BACKEND_PORT} \
npx playwright test e2e/brand-auth-manufacturer-flow.spec.js --config playwright.config.js

node .claude/skills/blueprint-e2e/scripts/run-section.mjs --section 4.3.2
npm run test:e2e  # 全量 E2E（仅 CI）
```

| 结果 | 含义 | 行动 |
|------|------|------|
| `passed` | 测试通过（实现符合蓝图） | 完成 |
| `failed` | 功能未实现或行为不对齐 | 修复代码后重跑 |
| `skipped` | `test.skip()` 标记，功能未实现 | 后续实现后移除 skip |
| `fixme` | `test.fixme()` 标记，待修复 | 跟踪记录 |
| `timed-out` | 页面加载超时 | 检查网络或后端响应 |
