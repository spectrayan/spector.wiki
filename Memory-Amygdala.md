title: "Amygdala — Emotional Valence"
description: "How ValenceTracker adds emotional coloring to memories — enabling agents to recall by mood, sentiment, and outcome quality."

## The Concept

Every memory in Spector carries a **valence score** — a single byte (`-128` to `+127`) representing its emotional coloring:

| Range | Meaning | Examples |
|---|---|---|
| `-128` to `-50` | **Strongly negative** | Critical errors, data loss, security breaches |
| `-50` to `-10` | **Mildly negative** | Warnings, slow performance, minor bugs |
| `-10` to `+10` | **Neutral** | Factual information, routine operations |
| `+10` to `+50` | **Mildly positive** | Successful deployments, optimizations |
| `+50` to `+127` | **Strongly positive** | Major breakthroughs, user praise, goals achieved |


## Valence-Filtered Recall

The most powerful use of valence is in **recall filtering**. The `RecallOptions` builder supports valence range filtering:

```java
// Recall only negative-outcome memories (for debugging)
List<CognitiveResult> errors = memory.recall("database connection",
    RecallOptions.builder()
        .topK(10)
        .maxValence((byte) -10)     // Only negative memories
        .build());

// Recall only positive outcomes (for best practices)
List<CognitiveResult> successes = memory.recall("deployment strategy",
    RecallOptions.builder()
        .topK(5)
        .minValence((byte) 10)      // Only positive memories
        .build());
```

### Phase 3 — Valence Filter in CognitiveScorer

Valence filtering happens at **Phase 3** of the scoring pipeline — before the expensive SIMD vector math:

```java
// Phase 3: Valence Filter (~2 cycles)
byte valence = segment.get(LAYOUT_VALENCE, offset + OFFSET_VALENCE);
if (valence < minValence || valence > maxValence) continue;
```

**Cost**: 2 CPU cycles — a single byte read and two comparisons. Records outside the valence range are eliminated before Phase 5's ~200-cycle SIMD computation.


## Storage

Valence is stored in the 32-byte synaptic header at **offset 30** as a single signed byte:

```
Offset 30: [1B valence] — signed byte [-128 to +127]
```

This costs exactly **1 byte per memory** — negligible overhead for a powerful filtering dimension.

