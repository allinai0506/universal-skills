---
name: production-risk-review
description: "对已上线系统的 PR 执行生产风险审计（Production Risk Review v2.0），目标是证明不存在足以导致线上回归的风险，而非证明代码正确。触发词：生产风险审计、上线后 PR 审查、风险审计、PR 能不能上线、审计这个 PR。当项目已上线、用户要求审查 PR 是否可上线时必须使用，替代普通 Code Review。"
---

# Production Risk Review v2.0

> **目标不是证明代码正确。**
> **目标是证明：即使上线，也尽可能不会出现 Bug 回归。**

## 核心原则

1. **默认存在 Bug**，不要假设开发者是正确的
2. **不要停留在修改代码本身**，持续扩展分析所有依赖和影响范围
3. **任何"没有问题"都必须提供代码证据**（文件:行号），禁止无依据判断
4. **模拟真实生产环境**，包括高并发、异常、故障和边界数据
5. **只有当所有风险都被证伪后，才能给出 PASS；否则一律 FAIL**

## 前置：获取改动范围

```bash
# NexusArchive 基线分支是 dev（main 已删除）
git fetch origin
git log origin/dev..HEAD --oneline
git diff origin/dev..HEAD --stat
git diff origin/dev..HEAD
```

或通过 Gitee MCP 获取 PR diff：`get_pull_detail` + `get_diff_files`。

## 审计阶段总览

| 阶段 | 核心任务 | 详细指南 |
|------|----------|----------|
| **一、理解** | 输出 9 项改动表 + 完整调用链 | [phases-1-to-3.md](references/phases-1-to-3.md#第一阶段理解不要急着看代码) |
| **二、影响分析** | Dependency Expansion + NexusArchive 扩散点 | [phases-1-to-3.md](references/phases-1-to-3.md#第二阶段影响分析dependency-expansion) |
| **三、Bug 推演** | 至少 3 条独立故障推演链到根因 | [phases-1-to-3.md](references/phases-1-to-3.md#第三阶段bug-推演reverse-thinking) |
| **四、分类检查** | 13 类固定 Checklist 逐项取证 | [phase-4-checklist.md](references/phase-4-checklist.md) |
| **五、业务回归** | 受影响业务链逐环验证 | [phases-5-to-9-and-template.md](references/phases-5-to-9-and-template.md#第五阶段业务回归检查) |
| **六、极端场景** | 故障/高并发/异常数据推演与代码证据 | [phases-5-to-9-and-template.md](references/phases-5-to-9-and-template.md#第六阶段极端场景模拟) |
| **七、隐藏 Bug** | 反向排查 + 项目历史高频返工点 | [phases-5-to-9-and-template.md](references/phases-5-to-9-and-template.md#第七阶段反向寻找隐藏-bug) |
| **补充、部署回滚** | Flyway 回滚、前后端顺序、配置、静态路径 | [phases-5-to-9-and-template.md](references/phases-5-to-9-and-template.md#补充阶段部署与回滚风险评估上线前必查) |
| **八、证据驱动** | 每个 PASS 必须附 `文件:行号 + 代码片段` | [phases-5-to-9-and-template.md](references/phases-5-to-9-and-template.md#第八阶段证据驱动evidence-driven-review) |
| **九、最终裁决** | P0/P1/P2 分级 + `PASS`/`FAIL` + 输出模板 | [phases-5-to-9-and-template.md](references/phases-5-to-9-and-template.md#第九阶段最终裁决) |

## 执行纪律

- 全部阶段**顺序执行**，禁止跳过；时间紧也至少要完成第一、二、四、八、九阶段，且**跳过的阶段必须在报告"未审计声明"中显式披露残余风险**
- 第二阶段的依赖扩展与第四阶段的分类检查，可用多个 search agent 并行取证，但证据汇总与裁决必须由主审计完成
- 所有 grep/读代码必须真实执行，禁止凭印象写"未发现"
- 涉及 Flyway、权限、全宗隔离、归档 ID 类型的改动，自动升级为最高警惕级别
- 裁决为 PASS 时必须附"上线后验证清单"；裁决为 FAIL 时，明确列出阻断上线的 P0 项及修复路径
