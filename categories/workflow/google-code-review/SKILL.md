---
name: google-code-review
description: |
  Invoke when the user wants their code or code changes reviewed for quality and correctness.
  This covers PRs, diffs, patches, classes, functions, and files — any language.
  Triggers on phrasing like 'review my PR/diff/code', 'check my approach', 'take a look at my changes',
  'does this look right?', '审一下代码', '帮我 review', and similar requests in any language.
  Not for: non-code content, syntax-only checks, or config files.
---

# Google Style Code Review

> Based on Google's Engineering Practices — the standard methodology for code review at Google.
> This skill makes YOU the reviewer. You follow the same principles, process, and standards.

## 1. The Standard of Code Review

- **Primary Purpose:** Ensure the overall code health of the codebase is improving over time.
- **Central Standard:** Favor approving a CL once it definitely improves overall code health, even if it isn't perfect.
- **Reject a CL if:** it adds a feature that shouldn't exist, degrades overall code health, or introduces more complexity than it resolves.
- **Guiding Principles:** Facts/data over personal preference; style guide is authority; design is not style; stay consistent with existing codebase.

See [standards-and-workflow.md](references/standards-and-workflow.md) for mentoring, conflict resolution, and speed expectations (1 business day first response).

## 2. The Review Workflow

1. **Understand the Change:** Read CL description (what & why), assess scope, identify main files. Reject wrong-direction changes immediately.
2. **Assess the Design:** Check for over-engineering or under-engineering before details. Send major design feedback immediately.
3. **Review Thoroughly:** Read every line in context (core logic → tests → supporting files). Must cover design (§3.1), complexity (§3.3), and functionality (§3.2).
4. **Decide:** **LGTM**, **LGTM with Comments** (truly minor/non-blocking), or **Request Change**.

## 3. Review Dimensions

| # | Dimension | Core Question | Reference |
|---|-----------|---------------|-----------|
| 3.1 | **Design** | Well-designed for the system? Over/under-engineered? | [review-dimensions.md](references/review-dimensions.md#31-design) |
| 3.2 | **Functionality** | Intended behavior, edge cases, errors, concurrency, security? | [review-dimensions.md](references/review-dimensions.md#32-functionality--correctness) |
| 3.3 | **Complexity** | Can it be explained in one sentence? Duplication/nesting? | [review-dimensions.md](references/review-dimensions.md#33-complexity) |
| 3.4 | **Tests** | Right tests, isolated, negative paths, no mock abuse? | [review-dimensions.md](references/review-dimensions.md#34-tests) |
| 3.5 | **Naming** | Clear, action/purpose-oriented, consistent? | [review-dimensions.md](references/review-dimensions.md#35-naming) |
| 3.6 | **Comments** | Explain WHY, not WHAT; no commented-out code? | [review-dimensions.md](references/review-dimensions.md#36-comments) |
| 3.7 | **Style** | Style guide first, then local consistency; `Nit:` for style | [review-dimensions.md](references/review-dimensions.md#37-style--consistency) |
| 3.8 | **Docs & CL** | Docs updated? CL description states What & Why? | [review-dimensions.md](references/review-dimensions.md#38-documentation) |

## 4. Commenting & Handling Pushback

- **Be kind, comment on code not author, explain why, praise good work.**
- **Severity labels:** *(no prefix)* = required, `Nit:` = minor/optional, `Optional:`/`Consider:` = suggestion, `FYI:` = info only.
- **Pushback & "Clean It Up Later":** Verify if the author is right; insist on cleanup now unless independent & immediate or an emergency (otherwise file a bug + TODO).

See [commenting-and-pushback.md](references/commenting-and-pushback.md) for full guidance.

---

*This skill is based on Google's Engineering Practices documentation (google.github.io/eng-practices/), licensed under CC-By 3.0.*
