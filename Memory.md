title: "🧠 Cognitive Memory"
description: "The biologically-inspired memory engine that gives AI agents the ability to remember, forget, consolidate, and associate — at microsecond latency."

## What Makes This Different

Every AI memory solution today — Mem0, Letta (MemGPT), Zep — wraps a Python layer around Postgres/pgvector or ChromaDB. They suffer from:

- **Network latency**: 50-200ms per query (HTTP → Postgres → HTTP)
- **Python GIL**: Sequential embedding + scoring under a global lock
- **Post-filtering trap**: Retrieve top-K by similarity, *then* filter by importance/time — losing critical memories that are old but vital

Spector Memory collapses the entire cognitive stack onto a **zero-GC, off-heap Panama memory store** with SIMD-accelerated scoring. The result:

| Metric | Python Memory Layer | **Spector Memory** |
|---|---|---|
| Query latency (1M memories) | 50-200ms | **0.13ms** † |
| GC pauses | Unpredictable | **≤0.01%** (100% off-heap) † |
| Scoring pipeline | Post-filter (lossy) | **Fused SIMD** (lossless) |
| Concurrent queries | GIL-limited | **61,000 QPS** (Virtual Threads) † |
| Memory per record | ~500B (Python objects) | **32B header + quantized vector** |

† *Measured on Intel Core Ultra 9 285K, Java 25, AVX2. See [Benchmarks](performance.md).*


## The 4-Tier Memory Architecture

Just as the human brain has distinct memory systems, Spector organizes memories into four cognitive tiers:

### 🧪 Working Memory

    **Biological analog: Prefrontal Cortex**
    
    Volatile, limited-capacity buffer for the current task context. Circular buffer — oldest entries are evicted when full.
    
    - **Capacity**: Configurable (default: 100 records)
    - **Storage**: In-memory `Arena.ofShared()` segment
    - **Use case**: "What was the user just talking about?"

### 📝 Episodic Memory

    **Biological analog: Hippocampus**
    
    Time-stamped event records. Partitioned by day, backed by mmap'd files for persistence across JVM restarts. Supports sleep consolidation into semantic memory.
    
    - **Capacity**: Unbounded (partitioned, mmap-backed)
    - **Storage**: `FileChannel.map()` with 64-byte metadata header per partition
    - **Use case**: "What error did we debug yesterday?"

### 🧬 Semantic Memory

    **Biological analog: Neocortex**
    
    Distilled, permanent knowledge. Created by sleep consolidation (ReflectDaemon) from episodic clusters, or directly by the user.
    
    - **Capacity**: Configurable (default: 5,000 records)
    - **Storage**: Header-only slab (fast metadata scan)
    - **Use case**: "The user prefers dark mode."

### ⚙️ Procedural Memory

    **Biological analog: Basal Ganglia**
    
    Learned procedures, rules, and patterns. Small, append-only store for procedural knowledge.
    
    - **Capacity**: Configurable (default: 500 records)
    - **Storage**: In-memory `Arena.ofShared()` segment
    - **Use case**: "Always use exponential backoff for retries."

