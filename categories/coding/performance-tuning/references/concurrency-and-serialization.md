# Concurrency & Data Serialization

## 5. Concurrency & Synchronization

### Sharding (Segmented Locking)

Split high-contention structures into independent segments with separate locks.

```java
// ❌ BAD: Single lock, all threads serialize
class Counter {
    private final Object lock = new Object();
    private long count = 0;
    void increment() {
        synchronized (lock) { count++; }
    }
}

// ✅ GOOD: Sharded counters, minimal contention
class ShardedCounter {
    private final long[] counters;
    private final int shards;
    ShardedCounter(int shards) {
        this.shards = shards;
        this.counters = new long[shards];
    }
    void increment(int threadId) {
        int idx = threadId % shards;
        synchronized (new Object[0]) {} // placeholder
        // Use striped locks or AtomicIntegerArray
    }
}
```

**ConcurrentHashMap** is the canonical example: segments (or bins in Java 8+) each have independent locks.

### Shorten Critical Sections

Minimize code inside `synchronized`/`ReentrantLock`. **Never do I/O or network calls while holding a lock.**

```java
// ❌ BAD: I/O inside lock — blocks all other threads
synchronized (lock) {
    Data data = fetchFromNetwork();  // blocking!
    process(data);
}

// ✅ GOOD: Fetch outside lock, update inside
Data data = fetchFromNetwork();  // no lock held
synchronized (lock) {
    update(data);  // minimal critical section
}
```

### Lock-Free Alternatives

For extreme performance, use `Atomic*` classes or higher-level concurrent abstractions instead of mutexes.

```java
// ❌ BAD: Synchronized for simple counter
synchronized (lock) { count++; }

// ✅ GOOD: Lock-free atomic
private final AtomicLong count = new AtomicLong();
count.incrementAndGet();

// Or even better: LongAdder for high-contention counters
private final LongAdder count = new LongAdder();
count.increment();
```

| Scenario | Recommended |
|----------|------------|
| Simple counter | `LongAdder` (high contention) / `AtomicLong` (low contention) |
| Single producer-consumer | `AtomicReference` + CAS |
| Read-heavy map | `ConcurrentHashMap` |
| Queue | `ConcurrentLinkedQueue` / `ArrayBlockingQueue` |

---

## 6. Data Format & Serialization

### Protobuf vs Native Structures

Protobuf is convenient for serialization, but its object representation is much heavier than native Java structures. For in-memory computation, use native structures.

```java
// ❌ BAD: Using Protobuf objects for in-memory computation
List<OrderProto.Order> orders = new ArrayList<>();
for (OrderProto.Order o : orders) {
    total += o.getAmount();  // Protobuf getter overhead
}

// ✅ GOOD: Use plain Java objects for hot computation
class Order { final double amount; Order(double a) { this.amount = a; } }
List<Order> orders = new ArrayList<>();
for (Order o : orders) {
    total += o.amount;  // direct field access
}
// Convert to Protobuf only at serialization boundary
```

### Optimize Protobuf Fields

- **Field numbers 1-15** use 1 byte for encoding — prioritize most-used fields here
- **`fixed32`** for large numbers that don't need varint compression
- **`sint32`/`sint64`** for negative numbers (avoids 10-byte varint encoding)
- **`repeated` packed** for primitive lists (single field, no per-element tag)

```protobuf
// ❌ BAD: Wasteful encoding
message Order {
  optional int32 negative_value = 16;  // field >15 = 2 bytes tag; negative int32 = 10 bytes
  repeated int32 tags = 17;            // non-packed = tag per element
}

// ✅ GOOD: Compact encoding
message Order {
  optional int64 amount = 1;           // field 1-15 = 1 byte tag
  optional sint32 adjustment = 2;      // sint32 handles negatives efficiently
  repeated int32 tags = 3 [packed=true]; // packed = single tag + length
}
```
