# Execution Handoff（writing-plans 按需加载）

计划写完后的交接方式按运行环境二选一。

## Orchestrator Handoff (HAFlow / Pipeline Mode)

When executing inside an orchestrator (such as HAFlow `software-development-v1` plan stage):
- The plan is delivered directly back to HAFlow;
- Do NOT prompt the user to choose an execution sub-skill (`subagent-driven-development` or `executing-plans`);
- Do NOT include the `REQUIRED SUB-SKILL` header demanding downstream workers run a second controller loop;
- Save the plan to the designated location or shared notes and conclude the stage.

## Interactive Execution Handoff (Standalone Mode)

After saving the plan, offer execution choice:

**"Plan complete and saved to `docs/superpowers/plans/<filename>.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

**Which approach?"**

**If Subagent-Driven chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:subagent-driven-development
- Fresh subagent per task + two-stage review

**If Inline Execution chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:executing-plans
- Batch execution with checkpoints for review
