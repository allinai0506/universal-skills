---
name: blueprint-e2e
version: "2026.11.30-1"
synced-at: "2026-11-30T08:41:13"
description: "针对飞书产品蓝图小节（如 4.3.2）编写和执行 Playwright E2E 测试，验证实现与蓝图一致性。触发：E2E 测试蓝图书、做蓝图的 E2E、测试某小节、e2e 覆盖、blueprint E2E。"
---

# 蓝图书 E2E 测试工作流

> 与 `blueprint-driven-development` 配套：后者负责**实现**功能，本技能负责**验证**实现是否符合蓝图（测试即文档）。

## 快速命令

```bash
# 检测覆盖状态 / 生成骨架 / 运行指定小节 E2E / 检测端口数据库
node .claude/skills/blueprint-e2e/scripts/check-coverage.mjs --section 4.3.2
node .claude/skills/blueprint-e2e/scripts/generate-skeleton.mjs --section 4.3.2 --module brand-auth
node .claude/skills/blueprint-e2e/scripts/run-section.mjs --section 4.3.2
source scripts/dev-env.sh
```

## 测试即文档原则

| 蓝图内容 | E2E 表达 |
|---------|---------|
| 功能点 | 一个 `test()` |
| 权限矩阵 | 每个角色一个 `test()` |
| 状态流转 | 每个状态转换一个 `test()` |
| 边界情况 | `test()` 带 `test.skip()` 或 `test.fixme()` |
| 蓝图截图要求 | `expect(page.screenshot()).toMatchSnapshot()` |

## 工作流总览

`1. 读蓝图 → 2. 探现状 → 3. 析覆盖缺口 → 4. 写/补 E2E → 5. 运行验证 → 6. CI 门禁 → 7. 提交`

## 参考文档

- **第 1–5 步详细操作（读蓝图 / 探现状 / 缺口表 / 5 分组结构与权限断言 / 运行验证）**：见 [references/workflow-details.md](references/workflow-details.md)
- **第 6–7 步与 FAQ（Gate E1–E3 CI 门禁 / 提交规范 / 常见问题）**：见 [references/ci-and-faq.md](references/ci-and-faq.md)
- 测试模板：`.claude/skills/blueprint-e2e/references/test-template.md`
- 角色权限矩阵：`.claude/skills/blueprint-e2e/references/role-permissions.md`
- Playwright 配置：`playwright.config.js` | 认证辅助：`e2e/auth-helpers.js`
