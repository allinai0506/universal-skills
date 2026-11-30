---
name: test-driven-development
description: Use when implementing any feature or bugfix, before writing implementation code
---

# Test-Driven Development (TDD)

## Overview

Write the test first. Watch it fail. Write minimal code to pass.

**Core principle:** If you didn't watch the test fail, you don't know if it tests the right thing.

**Violating the letter of the rules is violating the spirit of the rules.**

## When to Use

**Always:** New features, bug fixes, refactoring, behavior changes.
**Exceptions (ask your human partner):** Throwaway prototypes, generated code, configuration files.

Thinking "skip TDD just this once"? Stop. That's rationalization.

## The Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Write code before the test? Delete it. Start over — don't keep it as "reference", don't "adapt" it while writing tests, don't look at it. Implement fresh from tests.

## Red-Green-Refactor

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\nWrite failing test", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="Verify fails\ncorrectly", shape=diamond];
    green [label="GREEN\nMinimal code", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="Verify passes\nAll green", shape=diamond];
    refactor [label="REFACTOR\nClean up", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="Next", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="yes"];
    verify_red -> red [label="wrong\nfailure"];
    green -> verify_green;
    verify_green -> refactor [label="yes"];
    verify_green -> green [label="no"];
    refactor -> verify_green [label="stay\ngreen"];
    verify_green -> next;
    next -> red;
}
```

1. **RED:** Write one minimal test for one behavior using real code (no mocks unless unavoidable).
2. **Verify RED (MANDATORY):** Run the test; confirm it fails (not errors) for the expected missing feature.
3. **GREEN:** Write the simplest code to pass the test — no extra features or premature refactoring.
4. **Verify GREEN (MANDATORY):** Run tests; confirm all pass with pristine output.
5. **REFACTOR:** Clean up duplication, names, and helpers while staying green.

## Verification Checklist

- [ ] Every new function/method has a test
- [ ] Watched each test fail before implementing
- [ ] Each test failed for expected reason (feature missing, not typo)
- [ ] Wrote minimal code to pass each test
- [ ] All tests pass with pristine output (no errors, warnings)
- [ ] Tests use real code (mocks only if unavoidable); edge cases and errors covered

Can't check all boxes? You skipped TDD. Start over.

## References

- **[writing-good-tests.md](writing-good-tests.md)** — Rules that keep tests honest (name the production change that breaks the test, assert on real behavior, keep test-only code out of production).
- **[cycle-and-examples.md](references/cycle-and-examples.md)** — Detailed RED/GREEN/REFACTOR examples, bug fix walkthrough, when stuck, and debugging integration.
- **[rationalizations-and-red-flags.md](references/rationalizations-and-red-flags.md)** — Common excuses vs. reality and red flags requiring a fresh start.

## Final Rule

```
Production code → test exists and failed first
Otherwise → not TDD
```

No exceptions without your human partner's permission.
