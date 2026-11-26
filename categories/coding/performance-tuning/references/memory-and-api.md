# Memory Management & Efficient API Design

## 3. Java Memory Management & GC Optimization

### Reduce Object Allocation

This is the core of Java optimization. Fewer allocations = less allocator time + less GC pressure.

```java
// ❌ BAD: Creates a new object per iteration
List<String> results = new ArrayList<>();
for (Item item : items) {
    String formatted = String.format("prefix-%s-suffix", item.getName());
    results.add(formatted);
}

// ✅ GOOD: Reuse, avoid String.format overhead
List<String> results = new ArrayList<>(items.size());  // pre-size!
StringBuilder sb = new StringBuilder(64);
for (Item item : items) {
    sb.setLength(0);  // reuse StringBuilder
    sb.append("prefix-").append(item.getName()).append("-suffix");
    results.add(sb.toString());
}
```

### Container Pre-sizing

When data size is known, preset capacity to avoid array resizing and copying.

```java
// ❌ BAD: Default capacity 10, triggers multiple resizes
List<User> users = new ArrayList<>();
for (UserId id : allIds) {
    users.add(fetchUser(id));
}

// ✅ GOOD: Pre-size to avoid resize/copy overhead
List<User> users = new ArrayList<>(allIds.size());

// HashMap: capacity = expected_size / 0.75 + 1
Map<String, Order> orders = new HashMap<>((int)(expectedSize / 0.75f) + 1);
```

### Object Reuse & Hoisting

Move temporary objects out of loops and reuse them.

```java
// ❌ BAD: New StringBuilder per iteration
for (Record r : records) {
    StringBuilder sb = new StringBuilder();
    sb.append(r.getField1()).append(",").append(r.getField2());
    write(sb.toString());
}

// ✅ GOOD: Hoist and reuse
StringBuilder sb = new StringBuilder(128);
for (Record r : records) {
    sb.setLength(0);
    sb.append(r.getField1()).append(",").append(r.getField2());
    write(sb.toString());
}
```

### Index Over Object Reference

In pointer-dense data structures, use primitive arrays + integer indices instead of many small objects. Better memory efficiency and cache locality.

```java
// ❌ BAD: Many small objects, poor cache locality
class Edge { int target; double weight; }
List<Edge>[] graph = new List[nodeCount];

// ✅ GOOD: Primitive arrays, compact memory layout
int[] edgeTargets = new int[edgeCount];
double[] edgeWeights = new double[edgeCount];
int[] edgeOffsets = new int[nodeCount + 1];  // CSR format
```

---

## 4. Efficient API & Logic Design

### Bulk APIs

Process multiple elements in one call to amortize per-call overhead (lock acquisition, network, syscalls).

```java
// ❌ BAD: N separate calls, N lock acquisitions
for (Key key : keys) {
    cache.put(key, getValue(key));
}

// ✅ GOOD: Single batch call, one lock acquisition
Map<Key, Value> batch = new HashMap<>();
for (Key key : keys) {
    batch.put(key, getValue(key));
}
cache.putAll(batch);
```

### Fast Paths

Design shortcut logic for the most common simple case, avoiding expensive general processing.

```java
// ❌ BAD: Every request goes through full validation pipeline
Response handle(Request req) {
    return fullValidationPipeline(req);
}

// ✅ GOOD: Fast path for common case, slow path for edge cases
Response handle(Request req) {
    if (req.isSimpleRequest()) {
        return fastHandle(req);  // 99% of traffic
    }
    return fullValidationPipeline(req);  // 1% edge cases
}
```

### Lazy Evaluation

Defer expensive computation until the result is actually needed.

```java
// ❌ BAD: Eagerly computes even if unused
class Service {
    private final ExpensiveResult cached = computeExpensiveResult();
}

// ✅ GOOD: Lazy initialization
class Service {
    private volatile ExpensiveResult cached;
    ExpensiveResult getResult() {
        if (cached == null) {
            synchronized (this) {
                if (cached == null) {
                    cached = computeExpensiveResult();
                }
            }
        }
        return cached;
    }
}
```

### Avoid Logging on Hot Paths

Even disabled `LOG.debug()` can incur cost from argument construction.

```java
// ❌ BAD: String concatenation always executes
LOG.debug("Processing " + request.getId() + " with " + request.getItems().size() + " items");

// ✅ GOOD: Guard check, or use parameterized logging
if (LOG.isDebugEnabled()) {
    LOG.debug("Processing {} with {} items", request.getId(), request.getItems().size());
}
```
