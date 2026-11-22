---
name: deep-module-design
version: "2026.11.22-1"
synced-at: "2026-11-22T10:27:29"
description: Review or design a software module so that it provides substantial, cohesive functionality through the smallest clear interface that serves current use cases. Use when creating, refactoring, splitting, merging, or reviewing classes, packages, services, libraries, or APIs; especially when callers must understand implementation details, many narrow methods expose one workflow, or changes propagate across module boundaries. Do not use for purely local formatting or algorithm-only optimization.
---

# Purpose

Design modules that reduce the amount of system complexity every caller must understand. A successful module provides useful functionality behind a clear interface, hides implementation decisions that callers do not need, and avoids leaking caller-specific concepts into lower-level abstractions.

The objective is not minimum line count, minimum method count, or maximum generality. The objective is a deep, usable abstraction that reduces total cognitive load and change propagation.

# When to Use

Invoke this skill when:
- introducing a class, package, service, library, or public API;
- deciding whether several methods or classes should be combined or separated;
- reviewing an abstraction whose callers frequently inspect its implementation;
- adding a feature that requires changes in several modules;
- lower-level modules contain UI, workflow, or business-use-case-specific methods;
- a module exposes many narrow operations that callers must coordinate.

# When NOT to Use

Do not invoke for:
- formatting, naming-only, or mechanical refactoring with no boundary decision;
- optimizing a local algorithm without changing its interface or dependencies;
- choosing a distributed-system architecture when the module boundary is not the problem;
- speculative framework or platform redesign without concrete use cases;
- making an abstraction general for hypothetical future requirements.

# Scope

Universal. Applies across languages, runtimes, frameworks, databases, and deployment platforms. Language-specific interface conventions remain subject to the repository's established standards.

# Inputs

Collect the following before proposing a design:
1. The module's responsibility and its current callers.
2. The concrete use cases that must be supported now.
3. The current public interface and relevant implementation.
4. The information callers must know to use the module correctly.
5. Recent or expected changes that cross the module boundary.
6. Existing tests and compatibility constraints.

If essential inputs are unavailable, inspect the repository. If they still cannot be established, report the missing evidence rather than inventing requirements.

# Procedure

## 1. Establish the current boundary

- Identify the module's public interface, implementation, and direct callers.
- Trace representative call paths from caller to implementation.
- Record which caller concepts appear in the module's interface or implementation.
- Identify duplicated knowledge: formats, policies, ordering constraints, state transitions, or business rules understood independently by multiple modules.

Do not infer a boundary from directory names alone.

## 2. Identify the complexity being exposed

For each representative use case, determine:
- What must the caller know before invoking the module?
- Which implementation details must the caller inspect or duplicate?
- Does a small change require edits in multiple modules?
- Are there hidden assumptions or ordering constraints?
- Does the interface force callers to coordinate several low-level operations?

Classify findings as:
- Change amplification
- Excessive cognitive load
- Obscurity / unknown unknowns
- Information leakage
- Shallow interface
- Over-specialization

Use `references/design-review.md` for the review questions and evidence format.

## 3. Design the interface around stable capabilities

- Start from concrete current use cases, not imagined future features.
- Find the smallest interface that supports those use cases without forcing repetitive caller-side orchestration.
- Prefer capability-level operations over methods named after one caller's UI gesture or workflow step.
- Keep caller-specific policy in the caller or application layer when lower-level modules do not need to understand it.
- Keep implementation decisions inside the module when callers do not need them.
- Make important behavior explicit when hiding it would make correct use obscure.
- Use sensible defaults only when they are safe, unsurprising, and compatible with existing behavior.

Do not reduce method count by creating a parameter-heavy, mode-driven API that is harder to understand.

## 4. Check whether the abstraction is deep and usable

Evaluate both sides:
- Depth: how much useful functionality does the module provide relative to the knowledge and coordination required by callers?
- Usability: can current callers express their use cases directly and clearly?

Reject both extremes:
- Shallow wrappers that merely rename or forward calls.
- Over-generalized abstractions that make ordinary use cases awkward or obscure.

## 5. Separate general mechanism from specialization

Where both exist:
- Keep reusable mechanism in a general-purpose module.
- Keep application-specific policy and behavior at the appropriate higher layer.
- Where hardware, protocol, or vendor variation must be isolated, place specialization behind a stable interface at the boundary.
- Do not force unrelated mechanisms into one module merely because they share a general concept.

## 6. Compare alternatives before changing code

Produce at least:
- Current design and its observed costs.
- Proposed design and what knowledge it hides or makes explicit.
- A credible alternative, including the cost of not changing the boundary.

Choose the design that reduces total system complexity for actual use cases, not the design with the fewest files, classes, methods, or lines.

## 7. Implement incrementally

- Preserve externally observable behavior unless the task explicitly authorizes a behavior change.
- Update callers and tests alongside the interface change.
- Avoid unrelated cleanup.
- Keep compatibility adapters only when there is a real migration requirement; document their removal condition.
- Do not leave duplicate sources of truth for the same design decision.

# Rules

1. Design the interface from the caller's required knowledge, not from the implementation's internal steps.
2. A module is not deep merely because its implementation is large; it must provide substantial value through a simple interface.
3. Do not split code solely to make methods or classes shorter.
4. Do not merge code solely to reduce file or class count.
5. Avoid leaking caller-specific concepts into reusable lower-level modules.
6. Avoid hidden dependencies where multiple modules independently encode the same format, policy, or invariant.
7. Prefer general-purpose interfaces when they simplify current use and do not compromise current needs.
8. Do not build speculative generality. “Could be reused” is not sufficient evidence.
9. Do not hide details that callers genuinely need to make correct decisions.
10. Evaluate total caller coordination and system change cost, not only the local module.
11. Preserve repository conventions and public compatibility constraints.
12. Treat all design conclusions as hypotheses until supported by code evidence and verification.

# Verification

A design review passes only when the evidence supports all applicable checks:

- [ ] The module has a clearly stated responsibility.
- [ ] The public interface supports the identified current use cases.
- [ ] Callers no longer need unnecessary implementation knowledge.
- [ ] Caller-specific policy has not leaked into a reusable lower-level interface.
- [ ] The design does not introduce speculative generality or parameter-heavy indirection.
- [ ] Relevant call sites have been migrated consistently.
- [ ] Existing tests pass.
- [ ] New or changed behavior has focused tests.
- [ ] Static analysis, type checking, and formatting checks pass where available.
- [ ] The diff does not contain unrelated changes.

Use code inspection and call-site evidence to verify information hiding. Use tests to verify behavior and compatibility. A test suite passing does not, by itself, prove that a module is deep.

Record the review in `assets/module-design-review-report.md`, and report before/after evidence where possible:
- public method/operation surface;
- number and type of callers that must coordinate;
- duplicated policy or knowledge removed;
- files/modules affected by a representative change;
- test and static-analysis results.

# Failure / Escalation

Stop and report `UNVERIFIED` when:
- callers or compatibility requirements cannot be identified;
- the intended responsibility is ambiguous;
- evidence conflicts about ownership of a policy or invariant;
- the proposed interface cannot support current use cases without awkward workarounds;
- behavior changes cannot be tested;
- required tests or tooling are unavailable.

The report must include:
1. The unresolved question.
2. Evidence inspected.
3. Competing interpretations or designs.
4. The specific information or decision needed to proceed.

Do not silently invent requirements or claim that complexity has been reduced without evidence.

# Examples

## Example A: Replace caller-specific methods with capability operations

A text module exposes `backspace(cursor)`, `delete(cursor)`, and `deleteSelection(selection)`. These methods encode editor UI concepts in a lower-level text abstraction.

A candidate redesign exposes operations such as `insert(position, text)` and `delete(start, end)`. The editor translates its gestures into these capability-level operations.

Accept the redesign only if it supports the editor's real use cases clearly, preserves required semantics, and reduces coupling. Do not copy this API mechanically into unrelated domains.

## Example B: Reject a shallow wrapper

A new class exposes one method that forwards every argument unchanged to another class and adds no policy, invariant, lifecycle, or meaningful abstraction.

Do not introduce the wrapper merely to create another layer. Keep it only if it establishes a valuable boundary, hides a volatile implementation, or provides a real contract.

## Example C: Avoid speculative generality

A module is used by one current workflow. A proposed API adds numerous modes and configuration flags for hypothetical future consumers.

Do not accept the extra generality without concrete use cases. Design for current needs while avoiding interfaces tied unnecessarily to one caller's incidental workflow.
