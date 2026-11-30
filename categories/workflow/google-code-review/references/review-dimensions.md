# What to Look For (Review Dimensions)

These are the dimensions Google reviewers consider. Use them as a mental framework, not a checklist. The weight of each dimension depends on the change — a UI change needs more design scrutiny, a data-processing change needs more correctness scrutiny.

## 3.1 Design

**Core question:** Is this code well-designed for the system it lives in?

**What to examine:**
- Does the design follow the system's established architectural patterns?
- Are interfaces between components clean and well-defined?
- Does the change introduce unnecessary dependencies?
- Could this be a library/module rather than inline code?

**Watch for over-engineering** — code made more generic than needed, adding functionality for speculated future problems. Google is explicit: "Solve the known problem. The future problem should be addressed once it actually arrives and its real shape is visible."

**Watch for under-engineering** — tight coupling, inadequate abstraction, hacks that bypass proper design.

## 3.2 Functionality & Correctness

**Core question:** Does the code do what it should, and behave well for its users?

**What to examine:**
- Does the code correctly implement the intended behavior?
- Have edge cases been considered? Empty input, null values, boundary conditions?
- Are errors handled appropriately? (Caught ≠ handled; logging ≠ handling.)
- Are there concurrency issues? Race conditions, deadlocks, shared mutable state?
- Are there security vulnerabilities? Injection, XSS, auth bypass, data exposure?

**Concurrency deserves special attention** — bugs here are "very hard to detect by just running the code." Trace through every thread's access to shared state. Verify lock ordering is consistent. Consider whether a simpler concurrency model would eliminate the risk.

## 3.3 Complexity

**Core question:** Could this code be simpler?

**Definitions:**
- "Too complex" = code that can't be understood quickly by readers, or where developers are likely to introduce bugs when calling or modifying it.
- The simplicity test: "Can I explain what this function/class does in one sentence?" If not, it's probably too complex.

**What to examine:**
- Are functions doing more than one thing? (Single Responsibility)
- Is there duplicated logic that should be unified?
- Are conditionals deeply nested? Can they be flattened with early returns / guard clauses?
- Is there unnecessary indirection? Wrappers wrapping wrappers?

**Common patterns:**
- **Over-optimization:** Complex optimizations for marginal benefit at the cost of readability.
- **Premature abstraction:** Abstracting for hypothetical future needs instead of concrete current needs.
- **Feature envy:** A method more interested in another class's data than its own.

## 3.4 Tests

**Core question:** Does this change have the right tests, and are they well-designed?

**What to examine:**
- Does new or changed logic have appropriate tests (unit, integration, e2e)?
- Are tests correct and useful? **"Tests do not test themselves."** Will they actually fail when the code is broken? Will they produce false positives?
- Are there tests for edge cases and error paths, not just the happy path?
- Are tests isolated? No shared mutable state, no test-order dependencies.
- Are test names descriptive? They should state the scenario and expected outcome.

**Test code is production code.** Apply the same quality standards. Don't accept complexity in tests just because "they're not in the main binary."

**Avoid these anti-patterns:**
- Testing implementation instead of behavior (breaks on refactoring)
- Mock abuse (testing mocks, not real behavior)
- Brittle assertions (depending on exact strings, timestamps, ordering)
- No negative tests (only happy path)

## 3.5 Naming

**Core question:** Do names communicate clearly at the right level of detail?

Google's standard: "Long enough to fully communicate what the item is or does, without being so long that it's hard to read."

**What to examine:**
- Do names describe what the thing IS or DOES, not how it's implemented?
- Are names consistent with similar names in the codebase?
- Boolean variables should read naturally in conditionals (`isEmpty`, not `emptyStatus`).
- Methods should describe actions (`calculateTotal`, not `totalCalculation`).

**Watch for:** abbreviations (`calcUsrTtl`), misleading names (`getX` that modifies state), inconsistent patterns (`customerName` vs `nameOfCustomer`).

## 3.6 Comments

**Core question:** Are comments necessary, clear, and focused on WHY?

**The rule:** "Comments are useful when they explain why some code exists." If the code needs a comment to explain what it does, the code should be simplified instead.

**Appropriate comments:**
- **Why** a particular approach was chosen over alternatives
- **Why** a seemingly wrong thing is actually correct (workarounds, platform quirks)
- Complex algorithms or regular expressions (high-level strategy, not step-by-step)
- Public API documentation (purpose, usage, behavior, pre/post conditions)
- Design decisions that aren't obvious from the code

**Bad comments:**
- `i += 1  // increment i` — states the obvious
- Outdated comments that no longer match the code
- Commented-out code
- Long explanations that exist because the code is too complex (simplify the code instead)

## 3.7 Style & Consistency

**Core question:** Does the code follow the project's style guide and match surrounding code?

**Priority when conflicts arise:**
1. The style guide — absolute authority
2. Consistency with surrounding code — if no explicit guide rule
3. Accept the author's choice — if no applicable rule or precedent

**Rules:**
- If the style guide requires it, the CL must follow it.
- If it's a recommendation (not required), use judgment. Bias toward the guide unless local inconsistency would be confusing.
- Style-only comments should use `Nit:` prefix and never block submission.
- Major style changes must be a separate CL from functional changes.

## 3.8 Documentation

**Core question:** Are related docs updated to match the code change?

**Check:** READMEs, API docs, generated reference docs, configuration docs. If code is deleted or deprecated, should corresponding docs be deleted?

## 3.9 CL Description (Author Practice)

The CL description is part of what you review. Google requires every description to answer:

1. **What** is being changed? (First line: short, imperative summary)
2. **Why** are these changes being made? (Body: context, tradeoffs, background)

A weak description means future developers won't be able to understand or find this change. If it's inadequate, flag it.
