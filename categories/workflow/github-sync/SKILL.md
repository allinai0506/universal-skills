---
name: github-sync
metadata:
  version: "2026.11.22-1"
synced-at: "2026-11-22T10:27:29"
description: 同步西域数智化投标管理平台的 Gitee 主仓库和 GitHub 镜像。用于将 Gitee main 同步到 GitHub，或取回 GitHub 分支供审查。
---

# 西域 GitHub 同步

| 用途 | 仓库 | Remote |
|---|---|---|
| 主仓库，负责 PR 和合并 | `git@gitee.com:allinai888/bid-xiyu.git` | `origin` |
| GitHub 镜像 | `git@github-allinai:allinai0506/bid-xiyu.git` | `github` |

## 同步到 GitHub

1. 用 `git remote get-url origin`、`git remote get-url github` 和 `git remote get-url --push --all github` 核对仓库归属。GitHub 的拉取和所有推送地址都须指向 `allinai0506/bid-xiyu`。地址不符时停止推送。
2. 分别 fetch 两端的 `main`。用 `git rev-list --left-right --count github/main...origin/main` 核对差异。如果 GitHub 有独有提交，报告差异并保留其历史。
3. 两端 SHA 相同时无需推送。确认 `github/main` 是 `origin/main` 的祖先后，使用 `git push github refs/remotes/origin/main:refs/heads/main` 快进同步。保留仓库推送门禁。
4. 分别用 `git ls-remote origin refs/heads/main` 和 `git ls-remote github refs/heads/main` 核对两端实际提交。

## 从 GitHub 取回改动

核对仓库身份后 fetch 指定分支。对比 `origin/main`，在独立分支审查和验证，再走 Gitee PR 流程。
