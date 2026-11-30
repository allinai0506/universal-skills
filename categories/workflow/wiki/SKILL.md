---
name: wiki
version: "2026.11.30-1"
synced-at: "2026-11-30T08:41:14"
description: 项目知识库（存储于当前项目 .omc/wiki/，git 不入库）。全部操作 = 直接文件读写（Read/Write/Edit/Glob/Grep），不依赖任何专用工具。用于沉淀会话知识、回答"当时怎么定的"、维护页面与索引。
metadata:
  triggers: ["wiki", "wiki this", "wiki add", "wiki lint", "wiki query"]
---

# Wiki（直接文件版）

持久化 markdown 知识库，存储于**当前项目** `.omc/wiki/`。所有操作用普通文件工具完成；不假设存在 wiki_* 专用工具（原工具版流程已随 omc 宿主退役，本版为等价的文件操作形态）。

## 页面格式

```markdown
---
title: 页面标题
category: architecture | decision | pattern | debugging | environment | session-log
tags: [kebab, case]
updated: YYYY-MM-DD
---

# 标题
正文。引用其他页面：[[page-slug]]。
```

## 操作

| 操作 | 做法 |
|---|---|
| Ingest / Quick Add | Write `.omc/wiki/<slug>.md`（slug 用 kebab-case）→ 在 `index.md` 对应分类表加一行（[页面](页面.md)｜一句话｜更新日期）→ `log.md` 追加一段 |
| Query | 先读 `index.md` 定位 → Grep 关键词/标签于 `*.md` → 读命中页原文并引用出处 |
| List / Read | `index.md` 是唯一目录；按需读单页 |
| Delete | 删文件 + 删 index 行 + log 记录；**decision 页不删**（过期标注即可） |
| Lint | ① index 每行 ↔ 文件一一对应 ② 正文 [[slug]] 均有目标页 ③ 单页 >150 行考虑拆分 ④ `updated` 与内容一致 |

## Log 约定

`log.md` append-only：`## YYYY-MM-DD（当日序号）` 段 + `- [类型] 一句话`（类型：ingest / update / decision / docs）。序号 = 当日已有段落数 + 1。

## 硬约束

- **NO vector embeddings**——检索只用关键词 + 标签
- 一页一个主题；改代码后同步更新对应页并 bump `updated`
- 同类问题出现 ≥2 次 → 必须沉淀为 pattern 页（防重复踩坑）
- 沉淀前先查 index 去重；session-log 只记结论不记过程

## 会话收尾

任务收尾（含 six-step-finish 步骤 1）**手动**执行 Ingest：把本次的决策/坑/新知识写入对应页；没有新知识则不写。
