---
name: xiyu-code-review
version: "2026.11.30-1"
synced-at: "2026-11-30T08:41:14"
description: "按西域投标平台项目规范审查 PR 改动：三透镜审查（行为正确性/结构健康/交付就绪）、状态快照前置、架构边界（ArchUnit）、安全配置、Design Token 一致性、Mock 残留检查、迁移合规性。当用户要求代码审查或 PR 审查时使用。"
---

# xiyu-code-review

按西域数智化投标管理平台项目规范审查代码改动。适用于 PR 审查或提交前的自审。

> 源自 PR !2399 四轮审查复盘：强制三透镜全覆盖，且任何一轮（含修复轮/复审轮）都从 `origin/main...branch` 全量 diff 起步。

## 审查原则

1. **证据优先** — 每个 issue 都要给出具体 `文件:行号`，不允许"可能有问题"。
2. **分级处理** — Critical/Major 必须修复，Minor 建议修复，Info 供参考。
3. **命令验证** — 优先跑自动化验证命令再读代码；**但自动化结果不得替代判断性结论**（见原则 8）。
4. **架构先行** — ArchUnit 违规是 CI 红线；**ArchUnit 全绿 ≠ 架构合理**（见 §7.1）。
5. **全量 diff 原则** — 任何一轮必须从全量 diff 起步；前轮 findings 只作附件，防止清单继承盲区。
6. **三透镜独立否决** — A 行为正确性 / B 结构健康（§7）/ C 交付就绪（§8）。各透镜有独立否决权；每轮报告必须声明"本轮新视角"。
7. **审查独立性契约** — 派发子代理时，prompt 禁止包含修复意图、"本轮修了什么"或"验证已通过"等作者解释；只给 diff 范围 + 项目标准 + 要回答的问题。
8. **判据分离** — "自动化结论"（命令证据）与"判断性结论"（推理文字）必须分栏陈述。
9. **触发式专项审计（§9）** — 命中 diff 特征即强制穷举，不得以"测试全绿"跳过：
   - 核心 Record/DTO 字段增改 → §9.1 构造器穷举 + 字段透传断言
   - 新增 Spring Bean / 策略 → §9.2 主链路挂载 + 三态降级测试
   - 新增/修改入参或 getter 返回值 → §9.3 逐行 Nullability 逆向攻击

## 输出格式

```text
[CRITICAL/Major/Minor/Info] <文件>:<行号>
  问题: <描述>
  原因: <为何违规>
  修复: <具体操作>
  命令: <验证命令（如果有）>
```

## 第 0 步：状态快照与改动范围

先拍 PR 状态快照再进入代码审查，任一项异常即为透镜 C 阻塞项：

```bash
# 1. mergeable / 冲突状态（无 token 时用 git merge-tree 等价检测）
curl -s "https://gitee.com/api/v5/repos/<owner>/<repo>/pulls/<num>?access_token=$GITEE_TOKEN" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print('mergeable:', d.get('mergeable'), '| head:', d['head']['sha'])"
git merge-tree $(git merge-base origin/main <branch>) origin/main <branch> | grep -A3 "changed in both"

# 2. commit 结构、空白行/格式异常、产物卫生
git log origin/main..HEAD --oneline
git diff origin/main...HEAD --stat
git diff --check origin/main...<branch>
git diff --name-only origin/main...<branch> | grep -E '^(implementation-notes\.html|ui_mvp_preview\.html)$' || true

# 3. 跨语言关键词契约（触及契约两侧时执行）
node scripts/check-keyword-sync.mjs
```

## 分域检查清单（按需加载）

- **§1 架构边界（ArchUnit）与 §2 安全配置**：见 [references/architecture-and-security.md](references/architecture-and-security.md)
- **§3 前端规范（Design Token/Mock/小程序）、§4 Flyway 迁移、§5 代码质量、§6 构建验证**：见 [references/frontend-db-quality.md](references/frontend-db-quality.md)
- **§7 结构健康（透镜 B）、§8 交付就绪（透镜 C）、§9 专项深度审计与审查结论模板**：见 [references/structural-delivery-audit.md](references/structural-delivery-audit.md)
