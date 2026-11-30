---
name: subagent-driven-development
version: "2026.09.14-1"
synced-at: "2026-09-14T07:43:18"
description: Use when executing implementation plans with independent tasks in the current session
---

# Subagent-Driven Development

Execute plan by dispatching a fresh implementer subagent per task, a task review (spec compliance + code quality) after each, and a broad whole-branch review at the end.

**Why subagents:** You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

**Core principle:** Fresh subagent per task + task review (spec + quality) + broad final review = high quality, fast iteration

**Narration:** between tool calls, narrate at most one short line — the
ledger and the tool results carry the record.

**Continuous execution:** Do not pause to check in with your human partner between tasks. Execute all tasks from the plan without stopping. The only reasons to stop are: BLOCKED status you cannot resolve, ambiguity that genuinely prevents progress, or all tasks complete. "Should I continue?" prompts and progress summaries waste their time — they asked you to execute the plan, so execute it.

## When to Use

```dot
digraph when_to_use {
    "Have implementation plan?" [shape=diamond];
    "Tasks mostly independent?" [shape=diamond];
    "Stay in this session?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "Manual execution or brainstorm first" [shape=box];

    "Have implementation plan?" -> "Tasks mostly independent?" [label="yes"];
    "Have implementation plan?" -> "Manual execution or brainstorm first" [label="no"];
    "Tasks mostly independent?" -> "Stay in this session?" [label="yes"];
    "Tasks mostly independent?" -> "Manual execution or brainstorm first" [label="no - tightly coupled"];
    "Stay in this session?" -> "subagent-driven-development" [label="yes"];
    "Stay in this session?" -> "executing-plans" [label="no - parallel session"];
}
```

**vs. Executing Plans (parallel session):**
- Same session (no context switch)
- Fresh subagent per task (no context pollution)
- Review after each task (spec compliance + code quality), broad review at the end
- Faster iteration (no human-in-loop between tasks)

## The Process (overview)

Per task: dispatch implementer (task brief handed over as a file) → task review (spec + quality) → fix loop → ledger completion line.

- **Fix loop:** 5 rounds max per task. Rounds 1-3 resume the original implementer; rounds 4-5 dispatch a fresh implementer on a more capable model. At the cap, adjudicate each open finding — park with a ruling, or STOP and report BLOCKED on load-bearing ones. Never silently discard a finding.
- **Minor findings** go to the ledger as deferred; they never enter the loop.
- **After all tasks:** one final whole-branch review on the most capable model, then ONE fix dispatch + one scoped re-review, workspace cleanup, and the project's finish process.

Full flow graph: [references/process-graph.md](references/process-graph.md)

## Hard rules (apply in every phase)

- Fresh subagent per task; never dispatch multiple implementation subagents in parallel.
- Hand artifacts over as files (briefs, review packages, reports) — anything pasted into a dispatch stays resident in your context for the rest of the session.
- Track progress in the ledger file (`scripts/sdd-workspace PLAN_FILE`); it survives compaction — trust it and `git log` over recollection.
- Never fix findings yourself in the controller session; resume or dispatch the implementer.
- Every review needs a diff file: `scripts/review-package PLAN_FILE BASE HEAD` (run from this skill's directory); record BASE before dispatching the implementer.

## References (load on demand)

| Phase | File |
|---|---|
| Setup, workspace & ledger, pre-flight conflict scan, model selection | [setup-and-models.md](references/setup-and-models.md) |
| Task loop: dispatch implementer, handle report, task review, fix loop, completion | [task-loop.md](references/task-loop.md) |
| Final review, finish, common rationalizations, example session | [final-review-and-rationalizations.md](references/final-review-and-rationalizations.md) |

Prompt templates: [implementer-prompt.md](implementer-prompt.md) · [task-reviewer-prompt.md](task-reviewer-prompt.md) · [re-review-prompt.md](re-review-prompt.md)
