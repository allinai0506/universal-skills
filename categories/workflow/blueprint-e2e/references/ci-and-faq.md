## 第 6 步：CI 门禁绑定

- **Gate E1（覆盖率门禁）**：存在 `e2e-coverage/<section>.md` 但无对应 `.spec.js` 时拦截 commit：
  ```bash
  node .claude/skills/blueprint-e2e/scripts/check-coverage.mjs --section 4.3.2 --strict
  ```
- **Gate E2（测试通过门禁）**：存在 `.spec.js` 但有 `failed` 测试时不允许合入 main：
  ```bash
  PLAYWRIGHT_BASE_URL=http://127.0.0.1:1314 \
  PLAYWRIGHT_API_BASE_URL=http://127.0.0.1:18080 \
  npx playwright test e2e/ --config playwright.config.js
  ```
- **Gate E3（覆盖率趋势门禁）**：每次 PR 覆盖率不得低于上一版本 90%：
  ```bash
  node .claude/skills/blueprint-e2e/scripts/check-coverage.mjs --section 4.3.2 --trend --baseline iteration-1
  ```

---

## 第 7 步：提交

```bash
git add e2e/ e2e-coverage/
git commit -m "test(e2e): 小节 4.3.2 — 补充 E2E 测试覆盖"
git push origin <branch-name>
```

> `[skip e2e-scope]` 用于纯测试更新的 PR，标记不涉及功能实现。

---

## 常见问题

- **功能未实现但想先写测试**：用 `test.skip()` 或 `test.fixme()` 标记，骨架进入版本控制，CI 跟踪进度。
- **多个蓝图小节共用页面**：按页面组织 spec，在 `describe` 标题标注涉及的小节（如 `4.2.1 + 4.2.2`）。
- **CI 只跑受影响的 spec**：使用 `node .claude/skills/blueprint-e2e/scripts/run-section.mjs --section 4.3.2`。
- **测试偶发失败（flaky）**：检查后端日志；用 `waitForResponse` 代替固定等待。
- **蓝图与实现不一致**：以蓝图为准，记录在 gap table 并在 PR 描述说明差异。
