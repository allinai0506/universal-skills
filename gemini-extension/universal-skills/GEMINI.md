# Universal Skills

You have access to a curated set of Universal Skills stored in `~/universal-skills/categories/`.
When the user invokes a skill by name (e.g. "use tdd-workflow", "用 security-review"), read the full `SKILL.md` from the path below and follow its instructions precisely.

**Skills root:** `~/universal-skills/categories/`
**File to read per skill:** `<root>/<category>/<skill-name>/SKILL.md`

---

## Available Skills
### 🛠️ .system
_元工具（创建 / 安装技能）_

| 技能 | 用途 |
| --- | --- |
| `skill-creator` | 创建或更新 AI 技能文件夹以扩展工具能力 |

### 🏗️ architecture
_架构模式_

| 技能 | 用途 |
| --- | --- |
| `access-pattern-driven-data-modeling` | 依据访问模式设计数据库表、索引与查询路径 |
| `cog-4d-audit` | 对已通过 CI 的代码做四维深度审查揪出隐藏缺陷 |

### 💻 coding
_编码规范与模式_

| 技能 | 用途 |
| --- | --- |
| `ai-release-engineer` | Use when AI-generated code is ready for validation, merge, release, or production deployment; before PR merge verification, test/UAT/production promotion, canary or full rollout, or post-release rollback decisions. |
| `api-design` | 设计生产级 REST API 并规范命名、状态码与分页 |
| `chrome-extensions` | Build and publish Chrome Extensions using Manifest V3 best practices. Use this skill whenever the user asks to create, modify, debug, or understand Chrome browser extensions, add-ons, or anything involving the Chrome Extensions API. Trigger on mentions of: 'Chrome extension', 'browser extension', 'manifest.json', 'content script', 'service worker' (in browser context), 'popup' (in browser extension context), 'side panel', 'chrome.* API', 'declarativeNetRequest', 'omnibox', 'context menu' (in extension context), 'userScripts', 'user script', 'script manager', or any request to build functionality that integrates with the Chrome browser UI. Also trigger for publishing to the Chrome Web Store: 'publish extension', preparing an extension for publishing, responding to a review rejection, writing permission justifications, or drafting a privacy policy. |
| `clean-code-behavior-preserving-refactoring` | 行为保持重构：删减优先、合并重复并证明行为未变（含原极简重构策略） |
| `deep-module-design` | Review or design a software module so that it provides substantial, cohesive functionality through the smallest clear interface that serves current use cases. Use when creating, refactoring, splitting, merging, or reviewing classes, packages, services, libraries, or APIs; especially when callers must understand implementation details, many narrow methods expose one workflow, or changes propagate across module boundaries. Do not use for purely local formatting or algorithm-only optimization. |
| `performance-tuning` | 针对高 CPU、内存与锁竞争场景做性能优化 |
| `self-verifying-tests` | 编写跨层自验证测试核对 UI、数据库与代码一致性 |
| `test-driven-development` | 实现功能前先写失败测试并遵循 TDD 方法论 |
| `typesafe-ai` | 基于 TypeSafe System One 模型（Jev）将自然语言与应用状态转换为类型化判断与概率决策原语 |

### 🐛 debugging
_调试方法论_

| 技能 | 用途 |
| --- | --- |
| `paranoid-debugging` | 对生产关键代码做证据驱动的高强度再验证 |
| `root-cause-debugging` | Diagnose and close software bugs with causal proof, bounded prevention, and anti-regression gates. Use when dealing with repeated regressions, shallow patches (治标不治本), multi-cause defects, incident postmortems, or reviewing claimed root-cause fixes. Not for routine feature code, simple single-step bugs (use systematic-debugging), or deep stack peeling without test harnesses (use root-cause-hunter). |
| `root-cause-hunter` | 逆向追踪调用链定位问题源头并证明 bug 必然发生 |
| `systematic-debugging` | 遇到 bug 或异常时先系统诊断再提出修复方案 |

### 🚀 deployment
_部署模式_

| 技能 | 用途 |
| --- | --- |
| `database-migrations` | 跨数据库的迁移、回滚与零停机部署最佳实践 |
| `deployment-patterns` | CI/CD、Docker 容器化与生产就绪检查的部署流程 |
| `xiyu-server-deploy` | 西域投标平台服务器部署、健康检查与回滚预案 |

### 🧩 engineering
_mattpocock 工程技能_

| 技能 | 用途 |
| --- | --- |
| `code-review` | 按规范与需求双轴并行审查分支改动并对比报告 |
| `domain-modeling` | 沉淀领域术语并记录架构决策以构建统一语言 |
| `enterprise-ontology-as-code` | Build and continuously evolve a versioned, validated, executable ontology/ asset layer for enterprise software. Use for greenfield bootstrap on new repos, READ_ONLY brownfield discovery on existing repos, cross-system capabilities needing objects/relations/states/actions/policies contracts, fixing semantic drift across frontend/backend/database, establishing a shared semantic layer for multi-agent systems with context projections, or proposing evidence-based ontology evolution (OEP) with diff, golden tests and human review. Do NOT trigger when the target repo's ontology layer is frozen or archived by an explicit recorded decision (e.g. docs/archive/ontology/ plus a wiki note): treat it as read-only history and follow the project's own docs instead. |
| `prototype` | 构建一次性原型验证设计方案与逻辑是否合理 |
| `to-spec` | 把当前对话综合成规格并发布到问题跟踪器 |

### 🧙 gstack
_gstack 发行版定制技能_

| 技能 | 用途 |
| --- | --- |
| `browse` | Fast headless browser for QA testing and site dogfooding. (gstack) |
| `canary` | Post-deploy canary monitoring. (gstack) |
| `context-restore` | Restore working context saved earlier by /context-save. (gstack) |
| `context-save` | Save working context. (gstack) |
| `cso` | Chief Security Officer mode. (gstack) |
| `health` | Code quality dashboard. (gstack) |
| `investigate` | Systematic debugging with root cause investigation. (gstack) |
| `plan-eng-review` | Eng manager-mode plan review. (gstack) |
| `ship` | Ship workflow: detect + merge base branch, run tests, review diff, bump VERSION, update CHANGELOG, commit, push, create PR. (gstack) |
| `spec` | Turn vague intent into a precise, executable spec in five phases. (gstack) |

### 🔧 misc
_其他_

| 技能 | 用途 |
| --- | --- |
| `strategic-compact` | 在合理节点手动压缩上下文以保留信息 |

### 🧭 pstack
_poteto 工程方法论_

| 技能 | 用途 |
| --- | --- |
| `architect` | 先勾勒类型与模块结构再进入实现 |
| `figure-it-out` | 为大型迁移设计可审计的执行剧本 |
| `interrogate` | 多模型从独立角度挑战代码并寻找盲点 |
| `show-me-your-work` | 用 TSV 日志保留可审阅的决策轨迹 |
| `swarm` | 并行派出多个工作者并汇总为一份报告 |
| `technical-writing` | 符合作者文档风格的分层技术写作标准 |

### 🔧 refactoring
_重构实践_

| 技能 | 用途 |
| --- | --- |
| `ai-slop-cleaner` | Clean AI-generated code slop with a regression-safe, deletion-first workflow and optional reviewer-only mode |
| `entropy-reduction` | 设计边界清晰且低复杂度的模块化代码 |

### 📦 security

| 技能 | 用途 |
| --- | --- |
| `security-review` | Use this skill when adding authentication, handling user input, working with secrets, creating API endpoints, or implementing payment/sensitive features. Provides comprehensive security checklist and patterns. |

### 📦 spec-kit
_Spec Kit 需求规范与工单套件_

| 技能 | 用途 |
| --- | --- |
| `speckit-agent-context-update` | Refresh the managed Spec Kit section in coding agent context file(s) |
| `speckit-analyze` | Perform a non-destructive cross-artifact consistency and quality analysis across spec.md, plan.md, and tasks.md after task generation. |
| `speckit-checklist` | Generate a custom checklist for the current feature based on user requirements. |
| `speckit-clarify` | Identify underspecified areas in the current feature spec by asking up to 5 highly targeted clarification questions and encoding answers back into the spec. |
| `speckit-constitution` | Create or update the project constitution from interactive or provided principle inputs. |
| `speckit-converge` | Assess the current codebase against the feature's spec, plan, and tasks, then append any remaining unbuilt work as new tasks to tasks.md so implement can complete it. |
| `speckit-git-commit` | Auto-commit changes after a Spec Kit command completes |
| `speckit-git-feature` | Create a feature branch with sequential or timestamp numbering |
| `speckit-git-initialize` | Initialize a Git repository with an initial commit |
| `speckit-git-remote` | Detect Git remote URL for GitHub integration |
| `speckit-git-validate` | Validate current branch follows feature branch naming conventions |
| `speckit-implement` | Execute the implementation plan by processing and executing all tasks defined in tasks.md |
| `speckit-plan` | Execute the implementation planning workflow using the plan template to generate design artifacts. |
| `speckit-specify` | Create or update the feature specification from a natural language feature description. |
| `speckit-tasks` | Generate an actionable, dependency-ordered tasks.md for the feature based on available design artifacts. |
| `speckit-taskstoissues` | Deprecated: Convert existing tasks into actionable, dependency-ordered GitHub issues for the feature based on available design artifacts. |

### 🧪 testing
_测试_

| 技能 | 用途 |
| --- | --- |
| `acceptance-evidence-gate` | 按来源可溯的验收标准卡住「已完成」声明：绑定当前 Git HEAD、执行真实验收检查、生成内容可复验且可查出误改的证据回执 |
| `e2e-testing` | Playwright 端到端测试与页面对象模型实践 |

### 🎨 ui-ux
_前端设计_

| 技能 | 用途 |
| --- | --- |
| `frontend-design` | 打造高质量且有辨识度的前端界面 |
| `modern-web-guidance` | Search tool for modern web development best practices. MANDATORY: Execute FIRST for HTML/CSS and clientside JS tasks that touch raw web APIs. Do NOT skip — web APIs evolve rapidly and training weights contain obsolete patterns. Trigger immediately for: modals/dialogs/popovers, tables, dark mode, anchor positioning, container queries, view transitions, scroll-driven animations, parallax/reveals, forms, validation, autofill, accessibility, custom selects, scrollbars, CWV (LCP, INP, CLS), content-visibility, fetch priority, image optimization, security, passkeys, HTML sanitization, web components, dates/timezones, built-in AI, WebAssembly, standard HTML/CSS/DOM in frameworks, etc. DO NOT trigger for: backend (SQL, ORMs, API routes), infra/scripts (CI/CD, Docker, Actions, Python/Go, Git), or tooling/trivial (Vite, tsconfig, ESLint, tests, copy/renames, 3P docs), etc. Scope: raw web-API surface work (vanilla or framework code). Skip routine framework component/style work with no new web-API. |
| `motion-design` | Applies motion design principles to create emotionally-driven, technically sound animations and transitions. Provides timing, easing, choreography, and Disney animation principles adapted for UI. Use when creating animations, transitions, micro-interactions, loading states, page transitions, scroll-triggered effects, or any motion work. Works with CSS, Framer Motion, GSAP, Lottie, Spring, or any animation system. |
| `snapping-ui-to-grid` | Use when building, modifying, or reviewing any page-level UI layout — list pages, form pages, dashboards, drawers, or modal content. Triggers include new page scaffolds, UI/UX polish passes, review comments about misaligned edges, uneven toolbar control heights, ragged number columns, misplaced primary buttons, or arbitrary spacing values. |
| `ui-ux-pro-max` | 覆盖多风格多栈的 UI/UX 设计智能库 |

### 📋 workflow
_开发流程_

| 技能 | 用途 |
| --- | --- |
| `blueprint-driven-development` | 按飞书产品蓝图逐小节实现标讯功能 |
| `blueprint-e2e` | 针对飞书产品蓝图的每一个小节（小节粒度，如 4.2.1、4.3.2），独立编写和执行 Playwright E2E 测试， 验证功能实现是否符合蓝图需求。测试即文档——E2E 测试是对蓝图需求的机器可执行描述。 触发场景：用户提到"E2E 测试蓝图书"、"做蓝图的 E2E"、"测试某小节"、"e2e 覆盖"、"推进 E2E"、 "验证蓝图测试覆盖"、"blueprint E2E"、"蓝图书 e2e"、"补充测试覆盖"、"测试即文档"。 与 blueprint-driven-development 的区别：后者负责"实现"功能，本技能负责"验证"实现是否符合蓝图。 核心原则：每个蓝图小节必须有对应 E2E spec，不存在 = 未完成。 含测试覆盖缺口检测、Playwright 脚本自动生成辅助、CI 门禁绑定。 |
| `brainstorming` | 创造性工作前探索用户意图、需求与设计 |
| `cow-sandbox` | Use when starting non-trivial coding tasks that require workspace isolation without the overhead, branch locks, or residue of git worktrees. Uses macOS APFS (cp -cR) / Linux reflink copy-on-write snapshots for instant, zero-cost sandbox isolation. |
| `create-migration` | 创建 Flyway 数据库迁移脚本（MySQL 8.0），自动检测下一版本号、生成迁移 SQL 和回滚脚本、执行格式校验。仅适用于 Flyway 工程（backend/src/main/resources/db/migration-mysql/ 布局）；采用其他迁移范式的仓库（如 Node migrate-*.js、schema.sql 全量自足）不适用，遵循项目自身迁移约定。 |
| `dispatching-parallel-agents` | 并行派发相互独立的任务给多个代理 |
| `executing-plans` | 在独立会话按检查点执行书面实现计划 |
| `github-sync` | 同步西域数智化投标管理平台的 Gitee 主仓库和 GitHub 镜像。用于将 Gitee main 同步到 GitHub，或取回 GitHub 分支供审查。 |
| `google-code-review` | 执行 Google 风格的代码审查流程 |
| `html-first-workflow` | 以 HTML 优先的工作流开发前端 |
| `knowledge-capture` | 将 session 中的开发/改 bug/架构/需求确认结果按类型沉淀到 docs/。 写 docs/ 不写 .wiki/，严格遵循现有格式，每条知识有明确归属。 |
| `linear-task-creator` | 创建或更新 Linear 任务并套用项目模板 |
| `parse-prd` | 解析飞书 PRD 文档：提取正文、画板、截图、HTML 片段和注释，合并为结构化需求简报。当用户提供飞书 PRD 链接时自动触发。 |
| `production-risk-review` | 对上线系统 PR 做生产风险审计 |
| `pseo` | 执行产品搜索优化相关的流程 |
| `receiving-code-review` | 收到审查反馈时严谨验证而非盲从 |
| `six-step-finish` | 通用六步任务收尾：知识沉淀、Wiki 检查、合并确认（可选 forge）、锚点同步、分支核对与卫生清理 |
| `subagent-driven-development` | 用子代理执行相互独立的实现计划 |
| `ultrawork` | Parallel execution engine for high-throughput task completion |
| `unified-dev-flow` | 当开始非简单的功能开发、修 bug、重构或迁移，需要决定走哪些阶段、调用哪些技能、走多深时使用。当用户问该用什么流程或技能时使用。触发词：统一流程 / 标准流程 / 开发流程 / 完整流程 / 走流程 / 端到端开发 / 该用什么技能 / 帮我选流程 / 怎么推进这个需求 / 规范流程。Use when deciding which dev workflow/skills to use for a non-trivial coding task. |
| `using-git-worktrees` | 用 git worktree 创建隔离的开发工作区 |
| `verification-before-completion` | 声明完成前先运行验证命令并确认结果 |
| `wiki` | 项目知识库（存储于当前项目 .omc/wiki/，git 不入库）。全部操作 = 直接文件读写（Read/Write/Edit/Glob/Grep），不依赖任何专用工具。用于沉淀会话知识、回答"当时怎么定的"、维护页面与索引。 |
| `writing-plans` | 动代码前为多步任务编写实现计划 |
| `xiyu-code-review` | 按西域投标平台规范审查 PR 的架构与安全 |
| `xiyu-mode` | 西域投标管理平台专属模式（质疑复用优先+SpecKit流程+FP-Java+多Agent收尾） |
---

## How to Use a Skill

When the user references a skill by name:
1. Read `~/universal-skills/categories/<category>/<skill-name>/SKILL.md`
2. Follow its instructions as if they were part of your system prompt
3. If the skill references scripts in `scripts/` or data in `data/`, load them as needed

If you are unsure which category a skill is in, search:
```bash
find ~/universal-skills/categories -name "SKILL.md" | xargs grep -l "name: <skill-name>"
```
