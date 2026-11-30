# Estimation & Measurement

## 1. Estimation & Mindset

### Back-of-Envelope Calculation

Before implementing, estimate resource costs with simple math to eliminate bad designs early.

```
磁盘寻道:     ~10ms      (HDD)
SSD 随机读:   ~100μs
内存访问:     ~100ns
网络往返(同机房): ~0.5ms
网络往返(跨域):   ~30-150ms
1Gbps 网络传输 1MB: ~8ms
```

**Example:** Reading 1000 small files from HDD vs one batched read:
- 1000 files × 10ms seek = 10s (unacceptable)
- 1 batched read = 10ms + transfer time

### The Critical 3%

Don't waste time on meaningless micro-optimizations. But never miss the 3% of code that determines system quality. Focus energy on:
- Hot paths executed millions of times
- Latency-critical request handlers
- Memory allocation in tight loops

### Prevent Flat Profiles

A "flat profile" means performance losses are scattered everywhere — no single hotspot to optimize. This happens when performance is completely ignored during initial development.

**Prevention:** Keep performance in mind during design. Even light awareness (choosing the right data structure, avoiding obvious waste) prevents scattered losses that are impossible to fix later.

---

## 2. Measurement & Analysis Tools

### Microbenchmarking with JMH

Never use `System.nanoTime()` loops for benchmarking — JIT compilation, dead code elimination, and JVM warmup produce misleading results.

```java
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.MILLISECONDS)
@State(Scope.Thread)
@Warmup(iterations = 5, time = 1)
@Measurement(iterations = 10, time = 1)
@Fork(2)
public class StringConcatBenchmark {

    @Benchmark
    public String concatBuilder() {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 100; i++) {
            sb.append("item").append(i);
        }
        return sb.toString();
    }
}
```

**Key JMH rules:**
- Always use `@State` for shared state
- Return values to prevent dead code elimination
- Use `@Fork` to catch JVM-level optimizations
- Never benchmark inside a plain `main()` method

### Profiling

| Tool | Use Case |
|------|----------|
| Async-profiler | Low-overhead CPU + allocation profiling (production-safe) |
| JFR (Java Flight Recorder) | Built-in continuous monitoring |
| pprof | Go/C++ profiling |
| VisualVM | Quick local analysis |

**Workflow:** Profile → identify top CPU consumers → check allocation hotspots → optimize → re-measure.

### Stats Collection Cost

Recording statistics (counters, timers, histograms) has a cost. On hot paths:
- Use **sampling** instead of recording every event
- Lower stats frequency on non-critical paths
- Avoid expensive string formatting in metrics collection

```java
// ❌ BAD: Every call constructs a metric string
void process(Request req) {
    metrics.record("request." + req.getType() + ".duration", elapsed);
}

// ✅ GOOD: Sample or use pre-computed keys
private static final MetricKey REQUEST_DURATION = MetricKey.of("request.duration");
void process(Request req) {
    if (ThreadLocalRandom.current().nextInt(100) < SAMPLE_RATE) {
        metrics.record(REQUEST_DURATION, elapsed);
    }
}
```
