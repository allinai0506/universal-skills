# Deep Module Design — Review Reference

This reference provides a repeatable review method. Load it when designing or reviewing a module boundary.

## A. Complexity evidence

| Signal | Evidence to collect | Typical implication |
|---|---|---|
| Change amplification | One requirement changes several modules for the same reason | A decision or invariant may be duplicated |
| Cognitive load | Caller must read implementation or coordinate many operations | Interface may be shallow or incomplete |
| Obscurity | Correct use depends on undocumented ordering or hidden state | Contract is incomplete |
| Information leakage | Multiple modules encode the same format, policy, or lifecycle fact | Knowledge is not owned by one boundary |
| Over-specialization | Lower-level API names reflect one screen, workflow, or caller | Caller-specific concepts may have leaked downward |
| False abstraction | Interface hides a detail callers must routinely rediscover | The abstraction conceals information that should be explicit |

Do not treat a signal as proof. Trace actual call paths and inspect the code.

## B. Interface review questions

1. What is the smallest useful set of operations that covers all current use cases?
2. Can several narrow operations become one capability-level operation without creating a confusing parameter matrix?
3. Does each public operation provide meaningful functionality, or merely forward work?
4. What must callers know about internal state, ordering, storage, formats, or error handling?
5. Which details are genuinely important to callers and therefore should remain explicit?
6. Is the interface general enough to avoid binding itself to one caller's incidental workflow?
7. Does generality make current use harder? If so, simplify it.
8. Are special cases evidence of a poor representation that can be removed safely?
9. Is the module boundary based on knowledge ownership or merely execution sequence?

## C. Split-versus-join decision

Split when:
- responsibilities change for independent reasons;
- one part has a distinct owner, lifecycle, or invariant;
- callers need one capability without understanding the other;
- separation reduces dependencies and does not create a pass-through layer.

Join when:
- pieces must always be understood and changed together;
- their separation creates coordination overhead;
- the boundary exposes many tiny methods with no independent value;
- joining improves information hiding without mixing unrelated policies.

Do not use line count or class count as the deciding metric.

## D. Evidence format

For each finding, record:

- Location: file, symbol, and relevant call sites.
- Observed behavior: what the code currently requires.
- Complexity category: one or more categories from section A.
- Concrete example: a real change or use case affected.
- Proposed boundary: responsibility and public operations.
- Trade-off: what becomes simpler and what becomes harder.
- Verification: tests, static checks, call-site inspection, and diff evidence.
- Confidence: VERIFIED / PARTIALLY VERIFIED / UNVERIFIED.

## E. Anti-patterns

- Classitis: creating classes for the sake of small classes.
- Pass-through layers: forwarding methods that add no useful abstraction.
- Temporal decomposition: dividing modules only according to the order in which work happens.
- Interface leakage: exposing internal representation or caller-specific workflow details.
- Speculative generality: building features for imagined future use cases.
- False information hiding: concealing details that callers need to reason correctly.
- Parameter explosion: reducing method count while making each call difficult to understand.
