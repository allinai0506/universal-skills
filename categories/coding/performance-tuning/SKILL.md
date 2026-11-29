---
name: performance-tuning
version: "2026.11.28-2"
synced-at: "2026-11-28T23:05:40"
description: "Use when optimizing code for speed, memory, or throughput - high CPU usage, GC pressure, slow hot paths, lock contention, excessive object allocation, or when designing performance-critical Java/backend code. Covers estimation, measurement (JMH/profiling), GC optimization, API design, concurrency, and serialization. Scope: JVM/Java backends — Node.js/miniprogram projects skip this skill."
---

# Code Performance Tuning

## Overview

Core principle: **算法领先、减少浪费（内存/计算）、精准测量。**

Performance is not an afterthought — it's a discipline of estimation, measurement, and targeted optimization. Don't waste time on micro-optimizations, but never miss the critical 3% that defines system quality.

## When to Activate

- Writing or reviewing performance-critical code (hot paths, high-throughput services)
- Diagnosing high CPU usage, GC pressure, slow latency, or memory bloat
- Designing APIs or data structures for high-concurrency scenarios
- Choosing between serialization formats or concurrency strategies
- Planning capacity or evaluating architectural trade-offs
- Profiling shows "flat profile" (no obvious hotspot — means losses are scattered)

**When NOT to use:** Premature optimization without measurement data; cosmetic micro-tuning of cold paths.

## Quick Reference & Guides

| Area | Key Technique | Core Rule | Detailed Guide |
|------|--------------|-----------|----------------|
| Mindset | Back-of-envelope calc | Estimate before coding | [estimation-and-measurement.md](references/estimation-and-measurement.md#1-estimation--mindset) |
| Measurement | JMH + profiler | Never guess — measure | [estimation-and-measurement.md](references/estimation-and-measurement.md#2-measurement--analysis-tools) |
| Memory | Reduce allocation | Fewer objects = less GC | [memory-and-api.md](references/memory-and-api.md#3-java-memory-management--gc-optimization) |
| API/Logic | Batch + fast path | Amortize per-call overhead | [memory-and-api.md](references/memory-and-api.md#4-efficient-api--logic-design) |
| Concurrency | Sharding + short critical sections | Minimize lock contention | [concurrency-and-serialization.md](references/concurrency-and-serialization.md#5-concurrency--synchronization) |
| Serialization | Primitive > Protobuf (in-memory) | Match format to use case | [concurrency-and-serialization.md](references/concurrency-and-serialization.md#6-data-format--serialization) |

## Performance Tuning Workflow

```
1. ESTIMATE    → Back-of-envelope calc to rule out bad designs
2. MEASURE     → JMH benchmark + profiler (Async-profiler/JFR)
3. IDENTIFY    → Find the critical 3% (hot path, allocation, contention)
4. OPTIMIZE    → Reduce allocation → shorten critical sections → fast paths
5. RE-MEASURE  → Verify improvement, check for regressions
6. MONITOR     → Production monitoring with sampling on hot paths
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Optimizing without measuring | Always profile first — intuition is often wrong |
| Micro-optimizing cold paths | Focus on the critical 3%, ignore the rest |
| Ignoring allocation in loops | Hoist/reuse objects, pre-size containers |
| I/O inside synchronized blocks | Move I/O outside, keep critical sections minimal |
| Using Protobuf for in-memory data | Use native POJOs; convert at boundaries only |
| Benchmarking with `System.nanoTime()` | Use JMH — it handles JIT/warmup/dead-code |
| Logging with string concat on hot paths | Guard with `isDebugEnabled()` or use parameterized |
| Default HashMap/ArrayList capacity | Pre-size when data volume is known |
| Single lock for high-contention data | Shard into segments with independent locks |
| Flat profile (no hotspot) | Design with performance awareness from the start |
