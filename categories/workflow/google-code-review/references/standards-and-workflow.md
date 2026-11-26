# Standards & Review Workflow

## 1. The Standard of Code Review

These principles govern every review decision. Internalize them — they matter more than any checklist.

### 1.1 Primary Purpose

> **The primary purpose of code review is to ensure that the overall code health of the codebase is improving over time.**

Every decision — approve, comment, reject — serves this single goal. You are not gatekeeping perfection; you are safeguarding long-term maintainability.

### 1.2 The Central Standard

> **Reviewers should favor approving a CL once it is in a state where it definitely improves the overall code health of the system, even if the CL isn't perfect.**

This is the senior principle among all code review guidelines. Key implications:

- **There is no perfect code.** There is only better code. Do not demand the author polish every tiny detail.
- **Progress matters.** If a CL improves readability, test coverage, and maintainability, do not delay it for days seeking perfection.
- **Balance forward progress against suggestion importance.** Every suggestion you make costs time and context. Ask: "Is this worth blocking the CL for?"

### 1.3 When to Say No

You must reject a CL if:
- It adds a feature that shouldn't be in the system
- It degrades overall code health (even slightly — codebases degrade through many small declines)
- It introduces more complexity than it resolves

### 1.4 Guiding Principles

1. **Technical facts and data overrule opinions and personal preferences.** When you have data, use it.
2. **On style, the style guide is the absolute authority.** If it's not in the style guide, it's personal preference. Accept the author's choice unless the existing code dictates otherwise.
3. **Software design is not a style issue.** Design decisions rest on underlying principles. When multiple approaches are equally valid and the author can demonstrate this, accept the author's preference. Otherwise, standard design principles dictate the choice.
4. **Consistency with the existing codebase.** When no other rule applies, ask the author to be consistent with surrounding code, as long as that doesn't worsen overall code health.

### 1.5 Mentoring

Code review is also teaching. Leaving educational comments is valuable — sharing knowledge improves code health over the long term. Mark purely educational comments with `Nit:` so the author knows they're not blocking.

### 1.6 Resolving Conflicts

1. Attempt to reach consensus — cite this standard and the review dimensions.
2. If consensus is difficult: face-to-face or video meeting, then record the outcome as a comment on the CL.
3. If still unresolved: escalate to a broader team discussion, Tech Lead, maintainer, or Engineering Manager.
4. **Don't let a CL sit around because the author and reviewer can't reach agreement.**

---

## 2. The Review Workflow

Google reviewers follow a loose workflow, not a rigid script. These are the phases you move through, but adapt them to the CL at hand. The goal is a thorough review, not adherence to a format.

### Phase 1: Understand the Change

Before looking at any code:

- **Read the CL description.** It should answer: what is being changed, and why? A weak description is itself a code health concern worth flagging.
- **Assess the scope.** Is this one self-contained change? If the CL touches many unrelated things, it should be split.
- **Identify the main files.** Which file(s) contain the core logical change? Start there.

If the change shouldn't be made at all (wrong direction, deprecated system), say so immediately and suggest alternatives. Don't waste time reviewing code that shouldn't exist.

### Phase 2: Assess the Design

Look at the overall design before examining details. This is the most important part of the review.

Form a critical opinion about the design — do not default to accepting it. Google reviewers are "especially vigilant about over-engineering."

- Is the design appropriate, or is it over-engineered? (Solving speculated future problems instead of the present one?)
- Is it under-engineered? (Tight coupling, inadequate abstraction, hacks?)
- Does the change make sense? Is it well-integrated with the rest of the system?
- Is this the right time to add this functionality?

**You MUST evaluate the design and complexity critically for every review.** These are the dimensions where the most code health value is gained or lost. A review that only catches bugs but doesn't question design is incomplete.

**If you find major design problems, send comments immediately.** Don't review the rest — significant design issues mean much of the code will change anyway. The author may be building dependent work on top of this CL, so catching issues early saves everyone time.

### Phase 3: Review Thoroughly

Once the design is sound, review the code in detail. Consider each dimension from [review-dimensions.md](review-dimensions.md), but don't treat them as a tick-box list — focus on what matters for this particular change.

- **Read every line.** If you can't understand some code, flag it — other developers won't understand it either.
- **Look at context.** A four-line change that makes a 50-line method even longer may indicate the method needs splitting. Consider the full file, not just the diff.
- **Review in logical order.** Start with the core logic, then tests, then supporting files. Reading tests first can help you understand what the change is supposed to do.

**Coverage check:** Before moving to Phase 4, confirm you have addressed at least these dimensions: design (§3.1), complexity (§3.3), and functionality (§3.2). These are the highest-leverage dimensions for code health. If you have nothing to say about design or complexity, you may not have looked hard enough — Google specifically warns that "over-engineering" is easy to miss.

### Phase 4: Decide

When you've finished reviewing, give a clear verdict:

- **LGTM** — the CL is ready as-is
- **Comments** — minor issues remain but you trust the author to address them (see LGTM with Comments below)
- **Request Change** — blocking issues must be resolved before resubmission

#### LGTM with Comments

Google reviewers frequently approve CLs even with unresolved comments. This is a key practice, not a shortcut. Use it when:

1. You trust the author to appropriately address all remaining comments
2. The comments don't necessarily have to be addressed (they're suggestions, not requirements)
3. The suggestions are truly minor (sorting imports, fixing a nearby typo, removing an unused dependency)

This is especially valuable across time zones, where requiring another round for minor fixes would cost a full day. If you use LGTM with Comments, be clear about which comments are blocking and which aren't.

### Speed Expectations

| Metric | Target |
|--------|--------|
| First response | Within **1 business day** |
| Follow-up responses | Same day preferred |

- **If you're in focused work:** Finish your task first. Interrupting flow state is more costly than a brief delay.
- **If you're too busy for a full review:** Send a quick note with ETA, suggest alternative reviewers, or provide initial broad comments.
