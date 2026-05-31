title: "Performance & SIMD"
description: "Benchmark results, SIMD kernel throughput, and architecture decisions that enable microsecond-scale latency in Spector Memory."

## Benchmark Summary

Measured on **Intel Core Ultra 9 285K**, Java 25, AVX2 256-bit (8 float lanes), ZGC:

| Benchmark | Result | Notes |
|---|---|---|
| **SIMD L2 Distance (128-dim)** | 0.8 µs/vector | 1.2M vectors/sec |
| **SIMD L2 Distance (384-dim)** | 1.5 µs/vector | 2.6M vectors/sec |
| **SIMD L2 Distance (768-dim)** | 2.2 µs/vector | 1.4M vectors/sec |
| **SIMD L2 Distance (1024-dim)** | 3.0 µs/vector | 1.0M vectors/sec |
| **Reverse Index Lookup** | 180 ns/lookup | O(1) packed-key ConcurrentHashMap |
| **CognitiveScorer (10K × 128-dim)** | 2.9 ms total | Full 6-phase pipeline |
| **Batch Habituation (1K IDs)** | 101 µs total | 100 ns per penalty computation |
| **TierRouter.totalCount()** | 17 ms / 100K calls | 170 ns per call |
| **Full Pipeline (1K ingest + 100 recall)** | < 50 ms/query | End-to-end latency |
| **Real Embedding (qwen3-embedding 4096-dim)** | 31 ms/embed | Via Ollama (network bound) |


### SIMD Euclidean Distance

Quantized INT8 Euclidean distance uses the Java Vector API for hardware acceleration:

```java
// Vectorized dequantization + L2 in a single SIMD pass
FloatVector vQuery = FloatVector.fromArray(SPECIES, queryVector, i);
ByteVector vQuantized = ByteVector.fromMemorySegment(SPECIES_BYTE, segment, offset + i, NATIVE);
FloatVector vFloat = vQuantized.castShape(SPECIES, 0);  // INT8 → float32
FloatVector vDequant = vFloat.mul(vScale).add(vMin);    // Affine dequantization
FloatVector vDiff = vQuery.sub(vDequant);
vSum = vDiff.fma(vDiff, vSum);                          // Fused multiply-add
```

This achieves **2.2 µs/vector** at 768 dimensions (1.4M vectors/sec).


### Inline Header Capture

`ScoredRecord` captures the `CognitiveHeader` inline during scoring, eliminating N×8 off-heap re-reads per recall query.


## Parallel Tier Scanning

Each memory tier is scanned on a dedicated **Virtual Thread** via `ConcurrentTasks.forkJoinAll()`:

```mermaid
gantt
    title Parallel Recall: 5 concurrent scans
    dateFormat X
    axisFormat %L ms
    
    section Working (100 records)
    Scan     :a1, 0, 1
    section Episodic P1 (5K records)
    Scan     :a2, 0, 3
    section Episodic P2 (3K records)
    Scan     :a3, 0, 2
    section Semantic (200 headers)
    Scan     :a4, 0, 1
    section Procedural (50 records)
    Scan     :a5, 0, 1
    section Merge + Rank
    Top-K    :a6, 3, 4
```

**Key insight**: Episodic partitions use **disjoint memory segments** — each partition's mmap is a separate `MemorySegment`. This guarantees zero contention between virtual threads, enabling perfect parallel scaling.

**Fallback**: If parallel scanning fails (e.g., thread pool exhaustion), the pipeline falls back to sequential scanning with identical results.


## Test Suite

```
spector-core:   276 tests ✅   (includes 15 SIMD kernel verification tests)
spector-memory: 167 tests ✅   (includes performance benchmarks + index tests)
                + 10 Ollama real embedding E2E tests (gated by OLLAMA_LIVE=true)
Total: 443 tests, 0 failures
```

### Running Benchmarks

```bash
# Run all memory tests (includes benchmark assertions)
mvn test -pl spector-memory

# Run only performance benchmarks
mvn test -pl spector-memory -Dtest=PerformanceBenchmarkTest

# Run Ollama real embedding E2E tests
OLLAMA_LIVE=true mvn test -pl spector-memory -Dtest=OllamaRealEmbeddingTest
```

