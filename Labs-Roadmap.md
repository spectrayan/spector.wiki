title: "Labs — Experimental Features"
description: "Research roadmap for Spector's experimental cognitive features: Neuromodulatory Gain Control, Executive Dysfunction Profile, Two-Factor Memory Strength, and Dynamic Quantization Stepping."

## Neuromodulatory Gain Control

### Concept

Dynamic retrieval tuning via simulated neurotransmitter modulation. Rather than using static cognitive profiles, the system would maintain a **runtime neuromodulatory state** that continuously adjusts retrieval parameters based on the agent's recent activity, outcomes, and context.

### Biological Basis

The brain's retrieval characteristics aren't fixed — they shift moment-to-moment based on neuromodulatory tone. A developer who just encountered a production outage has elevated norepinephrine, which sharpens recency bias and narrows attention. A developer brainstorming during a design review has elevated serotonin, which broadens associative scope.

Currently, Spector models this via discrete [Cognitive Profiles](../memory/cognitive-profiles.md) (DEBUGGING, EXPLORING, etc.). Neuromodulatory Gain Control would replace discrete switching with **continuous, gradient modulation**.

### Proposed Architecture

```mermaid
flowchart TD
    subgraph "Neuromodulatory State"
        ACh["Acetylcholine<br/>attention sharpness"]
        5HT["Serotonin<br/>retrieval breadth"]
        DA["Dopamine<br/>novelty seeking"]
        NE["Norepinephrine<br/>urgency bias"]
    end

    subgraph "Retrieval Modulation"
        TM["Tag Match Strictness"]
        LS["Lateral Scope"]
        NW["Novelty Weight"]
        RB["Recency Bias"]
    end

    ACh --> TM
    5HT --> LS
    DA --> NW
    NE --> RB

    subgraph "Inputs"
        O["Outcome Feedback<br/>(reinforce calls)"]
        C["Context Signals<br/>(tags, valence)"]
        T["Temporal Patterns<br/>(query rate, errors)"]
    end

    O --> DA
    O --> NE
    C --> ACh
    C --> 5HT
    T --> NE
    T --> DA
```

### Modulation Parameters

| Neurotransmitter | Parameter Affected | Low Level Effect | High Level Effect |
|:---|:---|:---|:---|
| Acetylcholine (ACh) | `tagMatchStrictness` | Loose tag gating (any overlap passes) | Strict tag gating (all bits must match) |
| Serotonin (5-HT) | `lateralDistanceThreshold` | Narrow scope (close matches only) | Wide scope (cross-domain retrieval active) |
| Dopamine (DA) | `noveltyWeight` in ICNU | Familiar memories preferred | Novel/surprising memories preferred |
| Norepinephrine (NE) | `recencyBias` | All ages equal | Strong recency bias (last hour dominates) |

### State Update Model

Each neurotransmitter level $n_i(t)$ follows an exponential decay toward a baseline, with spikes driven by events:

$$
n_i(t + \Delta t) = n_i^{\text{base}} + \left(n_i(t) - n_i^{\text{base}}\right) \cdot e^{-\Delta t / \tau_i} + \sum_{\text{events}} \Delta n_i
$$

Where:

- $n_i^{\text{base}}$ — resting level for neurotransmitter $i$ (profile-dependent)
- $\tau_i$ — decay constant (how quickly it returns to baseline after a spike)
- $\Delta n_i$ — event-driven spike (e.g., negative reinforcement → +NE, +ACh)

**Example decay constants:**

| Neurotransmitter | $\tau$ | Rationale |
|:---|:---|:---|
| ACh | 5 minutes | Attention shifts are fast |
| 5-HT | 30 minutes | Mood/scope changes are slow |
| DA | 10 minutes | Novelty-seeking is moderate |
| NE | 2 minutes | Urgency is very transient |

### Event-to-Spike Mapping

| Event | ACh | 5-HT | DA | NE |
|:---|:---:|:---:|:---:|:---:|
| Negative reinforcement (bug found) | +0.3 | -0.1 | — | +0.5 |
| Positive reinforcement (solution worked) | — | +0.2 | +0.3 | -0.2 |
| High recall latency (slow query) | +0.1 | — | — | +0.2 |
| Lateral result selected by agent | — | +0.3 | +0.2 | — |
| Repeated query (same topic, 3rd time) | +0.4 | -0.2 | -0.1 | — |
| No results found | — | +0.2 | +0.4 | +0.1 |

### Implementation Sketch

```java
public final class NeuromodulatoryState {
    
    private volatile float acetylcholine = 0.5f;  // baseline
    private volatile float serotonin = 0.5f;
    private volatile float dopamine = 0.5f;
    private volatile float norepinephrine = 0.3f;
    
    private volatile long lastUpdateMs = System.currentTimeMillis();
    
    /**
     * Applies exponential decay toward baseline, then adds event spikes.
     */
    public synchronized void update(NeuroEvent... events) {
        long now = System.currentTimeMillis();
        float dtSeconds = (now - lastUpdateMs) / 1000f;
        
        // Exponential decay toward baseline
        acetylcholine = decayToward(acetylcholine, 0.5f, dtSeconds, TAU_ACH);
        serotonin = decayToward(serotonin, 0.5f, dtSeconds, TAU_5HT);
        dopamine = decayToward(dopamine, 0.5f, dtSeconds, TAU_DA);
        norepinephrine = decayToward(norepinephrine, 0.3f, dtSeconds, TAU_NE);
        
        // Apply event spikes
        for (var event : events) {
            acetylcholine = clamp(acetylcholine + event.deltaACh());
            serotonin = clamp(serotonin + event.delta5HT());
            dopamine = clamp(dopamine + event.deltaDA());
            norepinephrine = clamp(norepinephrine + event.deltaNE());
        }
        
        lastUpdateMs = now;
    }
    
    /**
     * Modulates RecallOptions based on current neuromodulatory state.
     */
    public RecallOptions modulate(RecallOptions base) {
        return base.toBuilder()
            .lateralDistanceThreshold(base.lateralDistanceThreshold() * (2.0f * serotonin))
            .hyperfocusBoost(base.hyperfocusBoost() * (1.0f + acetylcholine))
            // ... other modulations
            .build();
    }
}
```

### Dependencies & Complexity

- **Dependencies:** CognitiveProfile extensions, configurable ICNU weights
- **Complexity:** High — requires runtime state management, thread-safe neuromodulatory state, and careful calibration of decay constants and spike magnitudes
- **Risk:** Over-tuning can create oscillatory behavior (agent flip-flops between modes)


## Two-Factor Memory Strength (Bjork & Bjork, 1992)

### Concept

Separate **retrieval strength** R(t) from **storage strength** S(t). Currently, Spector uses a single decay curve based on age. The Two-Factor model captures a deeper truth: a memory's *accessibility* (can I recall it now?) and its *durability* (will it survive long-term?) are independent dimensions.

### Biological Basis

The New Theory of Disuse (Bjork & Bjork, 1992) explains several well-known memory phenomena:

| Phenomenon | Explanation via R(t) and S(t) |
|:---|:---|
| **Spacing effect** | Spaced retrieval at low R(t) produces higher ΔS than massed retrieval at high R(t) |
| **Testing effect** | Active retrieval (low R(t)) boosts S(t) more than passive re-study |
| **Savings in relearning** | High S(t) memory with low R(t) relearns faster than a genuinely new memory |
| **Tip-of-the-tongue** | High S(t), very low R(t) — the memory is stored but temporarily inaccessible |

### Mathematical Model

**Retrieval strength** decays with time since last access:

$$
R(t) = e^{-\lambda / S(t) \cdot (t - t_{\text{last}})}
$$

Where $\lambda$ is the base decay rate (currently modeled by `DecayStrategy.ageToBucket()`).

**Storage strength** increases at each retrieval, with the boost inversely proportional to R(t):

$$
\Delta S = S_{\text{gain}} \times (1 - R(t))
$$

This creates the spacing effect: when R(t) is near 0 (memory is hard to retrieve), the storage boost is maximal. When R(t) is near 1 (memory is easily retrieved), the storage boost is minimal.

### Visual Model

```mermaid
graph LR
    subgraph "Easy Retrieval (High R)"
        E1["R(t) = 0.9"] --> E2["ΔS = 0.1 × S_gain"]
        E2 --> E3["Low storage boost"]
    end
    
    subgraph "Hard Retrieval (Low R)"
        H1["R(t) = 0.1"] --> H2["ΔS = 0.9 × S_gain"]
        H2 --> H3["High storage boost"]
    end

    style E3 fill:#f39c12,color:white
    style H3 fill:#27ae60,color:white
```

### Integration with Existing Header Layout

The `storage_strength` field is already present in the V2 (48B) and V3 (64B) header layouts:

```
V2 Header Layout (48 bytes):
  [32B core]                     — shared with V1
  [1B  arousal]        Offset 32 — emotional intensity
  [3B  padding]        Offset 33 — alignment
  [4B  storage_str]    Offset 36 — S(t) ← THIS FIELD
  [8B  reserved]       Offset 40 — future use
```

**Current default:** `storage_strength = 1.0f` for all new memories. The field is written and read but not yet used in scoring.

### Proposed Scoring Integration

The current scoring formula:

$$
\text{score} = \alpha \cdot \text{similarity} + \beta \cdot \text{importance} \cdot \text{decay}(t)
$$

Would become:

$$
\text{score} = \alpha \cdot \text{similarity} + \beta \cdot \text{importance} \cdot R(t) \cdot S(t)^{0.3}
$$

Where $S(t)^{0.3}$ provides a gentle boost for well-stored memories without dominating the score.

### Wiring into `reinforce()`

The `reinforce()` path in `DefaultSpectorMemory` already updates valence and recall count. The Two-Factor update would add:

```java
public void reinforce(String memoryId, byte valence) {
    MemoryLocation loc = index.lookup(memoryId);
    MemorySegment segment = tierRouter.segmentFor(loc.type());
    long offset = loc.offset();
    
    // Existing: update valence
    segment.set(LAYOUT_VALENCE, offset + OFFSET_VALENCE, valence);
    
    // Existing: increment recall count (atomic CAS)
    int recallCount = incrementRecallCount(segment, offset);
    
    // NEW: Two-Factor update
    if (layout.headerLayout().headerBytes() >= 48) {  // V2+
        long timestamp = segment.get(LAYOUT_TIMESTAMP, offset + OFFSET_TIMESTAMP);
        float currentS = segment.get(LAYOUT_STORAGE_STRENGTH, offset + OFFSET_STORAGE_STRENGTH);
        
        // Compute current R(t)
        float ageFraction = DecayStrategy.decay(
            DecayStrategy.ageToBucket(timestamp, System.currentTimeMillis()));
        
        // ΔS = S_gain × (1 - R(t)) — maximum boost when retrieval is hard
        float deltaS = S_GAIN * (1.0f - ageFraction);
        float newS = Math.min(currentS + deltaS, MAX_STORAGE_STRENGTH);
        
        segment.set(LAYOUT_STORAGE_STRENGTH, offset + OFFSET_STORAGE_STRENGTH, newS);
    }
}
```

### Calibration Challenges

| Parameter | Proposed Default | Notes |
|:---|:---|:---|
| $S_{\text{gain}}$ | 0.1 | Per-retrieval storage increment |
| $S_{\text{max}}$ | 5.0 | Cap to prevent runaway storage strength |
| $\lambda$ | 0.1 | Base decay rate |
| S(t) exponent in scoring | 0.3 | Gentle boost, prevents S domination |

These need empirical calibration with real agent workloads. The key question: how quickly should storage strength accumulate to produce meaningful behavioral differences?

### Dependencies & Complexity

- **Dependencies:** V2+ header layout (`storage_strength` field) ✅ **Ready** — field exists and is read/written
- **Complexity:** Medium — formula is simple, calibration is the hard part
- **Risk:** Miscalibrated S_gain can cause "immortal" memories that never decay


## Priority Matrix

| Feature | Value | Complexity | Dependencies Ready? | Estimated Effort |
|:---|:---:|:---:|:---:|:---|
| Two-Factor Memory (R+S) | 🟢 High | Medium | ✅ | 1-2 weeks |
| Executive Dysfunction | 🟡 Medium | Medium | ✅ | 1-2 weeks |
| Neuromodulatory Gain | 🟡 Medium | High | ⏳ | 3-4 weeks |
| Dynamic Quantization | 🟡 Medium | High | ⏳ | 4-6 weeks |

