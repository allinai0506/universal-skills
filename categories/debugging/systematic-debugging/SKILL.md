---
name: systematic-debugging
description: Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes. First-line debugging entry; escalate deep call-chain tracing to root-cause-hunter.
---

# Systematic Debugging

## Overview

**Core principle:** ALWAYS find root cause before attempting fixes. Symptom fixes are failure.

**Violating the letter of this process is violating the spirit of debugging.**

## The Iron Law

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

If you haven't completed Phase 1, you cannot propose fixes.

## When to Use

Use for ANY technical issue: test failures, production bugs, unexpected behavior, performance problems, build failures, integration issues.

**Especially when:** under time pressure, "just one quick fix" seems obvious, you've already tried multiple fixes, previous fix didn't work, or you don't fully understand the issue.

**Never skip when:** issue seems simple, you're in a hurry, or manager wants it fixed NOW.

## Quick Reference: The Four Phases

Complete each phase before proceeding to the next (details in [phases-detail.md](references/phases-detail.md)):

| Phase | Key Activities | Success Criteria |
|-------|---------------|------------------|
| **1. Root Cause** | Read errors, reproduce, check recent changes, instrument multi-component boundaries, trace data flow | Understand WHAT and WHY |
| **2. Pattern** | Find working examples, read references completely, list all differences, understand dependencies | Identify differences |
| **3. Hypothesis** | Form single specific hypothesis, test minimally (1 variable), verify before continuing | Confirmed or new hypothesis |
| **4. Implementation** | Create failing test (`test-driven-development`), implement single fix, verify (`verification-before-completion`) | Bug resolved, tests pass |

**3+ Fixes Failed?** STOP and question the architecture — do not attempt Fix #4 without discussing with your human partner.

## Red Flags & Rationalizations

- Any thought of "quick fix for now", "just try X", "skip the test", or "one more fix attempt" after 2+ failures → **STOP. Return to Phase 1.**
- Watch for partner signals ("Stop guessing", "Is that not happening?", "Ultra-think this").
- Full red-flag list and rationalization counter-arguments: [red-flags-and-rationalizations.md](references/red-flags-and-rationalizations.md).

## Supporting Techniques

Available in this directory:

- **`root-cause-tracing.md`** — Trace bugs backward through call stack to find original trigger
- **`defense-in-depth.md`** — Add validation at multiple layers after finding root cause
- **`condition-based-waiting.md`** — Replace arbitrary timeouts with condition polling
