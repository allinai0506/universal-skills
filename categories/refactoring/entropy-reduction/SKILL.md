---
name: entropy-reduction
description: "Design modular code with clear boundaries: one reason to change per module, no circular dependencies, and low complexity. Use when refactoring spaghetti code, fixing over-engineered systems, or deciding where logic belongs. Avoids '5 files for one function' pseudo-modularity. 模块化, 低复杂度, 循环依赖, 依赖倒置, SOLID"
---

# Entropy Reduction

## Overview

**Modularization = encapsulating cognitive load, not splitting files.**

A module is a black box: external callers know **WHAT** it does, not **HOW** it works. **The boundary is the interface.** If changing internal implementation affects external code, the boundary is wrong.

## When to Use

- 文件太长不知如何拆分 / 加一个功能需要改 5 个文件
- 不确定逻辑归属 / 出现循环依赖 / 代码过度设计需要简化
- 模块边界不清晰、职责划分混乱

**Don't use for:** 简单代码重构（直接重构）、性能优化（用 profiler）、学习设计模式（查阅文档）。

## Core Constraints ⚠️

这些是**硬规则**，违反会增加系统熵：

| 指标 | 阈值 | 原因 |
|------|------|------|
| **圈复杂度** | < 10/模块 | 更高 = 分支逻辑多，难测试 |
| **扇出** | ≤ 5 | 模块依赖太多其他模块 |
| **扇入** | 高 = 好 | 很多模块依赖此 = 稳定抽象 |
| **模块深度** | ≤ 4 层 | 更深 = 难追踪调用流 |
| **文件长度** | < 300 行 | 更长 = 做太多事情 |

`扇入 = 导入此模块的其他模块数量`；`扇出 = 此模块导入的其他模块数量`。

## 层边界（Layer Boundaries）

```
┌─────────────────────────────────────────────────────┐
│ Domain Layer     │ 业务规则，无 I/O（纯函数，实体）   │
├─────────────────────────────────────────────────────┤
│ Application Layer │ 编排，工作流（协调领域对象）       │
├─────────────────────────────────────────────────────┤
│ Infrastructure Layer │ 数据库，API，邮件，文件，外部系统 │
└─────────────────────────────────────────────────────┘
```

**依赖方向**：Infrastructure → Domain 禁止；Domain → Infrastructure 仅通过接口。

## 快速检查清单

- **结构：** 圈复杂度 < 10、扇出 ≤ 5、深度 ≤ 4 层、无循环依赖（`madge --circular` / `depcruise`）
- **边界：** Domain 无 I/O、Infrastructure 依赖 Domain 接口、每模块单一变更原因
- **依赖：** 具体依赖通过构造函数注入、接口隔离（无胖接口）、同层无直接耦合
- **红旗：** 无伪装成模块的包装函数、无过度模式堆砌、无 YAGNI"灵活性"

## References

- **[modularity-and-dependencies.md](references/modularity-and-dependencies.md)** — 内聚模块 vs 伪模块化示例、DIP/接口隔离示例、循环依赖检测、常见反模式与理性化反驳表。
