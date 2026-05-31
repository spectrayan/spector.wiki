title: "Biological Systems — Overview"
description: "How Spector Memory maps neuroscience concepts to code — a guided tour of the 12 cognitive subsystems and their biological foundations."

## The Brain–Code Mapping

```mermaid
graph TB
    subgraph "Encoding & Storage"
        STE["🧩 Synapse<br/>Synaptic Tags & Scoring<br/><i>Bloom filter + binary layout</i>"]
        CT["🧠 Cortex<br/>4-Tier Memory Stores<br/><i>Working → Episodic → Semantic → Procedural</i>"]
    end

    subgraph "Emotional & Importance Modulation"
        DA["⚡ Dopamine<br/>Surprise Detection<br/><i>Welford Z-score → importance</i>"]
        AM["❤️ Amygdala<br/>Emotional Valence<br/><i>-128 to +127 coloring</i>"]
    end

    subgraph "Retrieval Dynamics"
        HB["🛑 Habituation<br/>Anti-Filter Bubble<br/><i>Repetition penalty</i>"]
        IN["🚫 Inhibition<br/>Suppression Set<br/><i>Inhibition of return</i>"]
        IF["🔀 Interference<br/>Deduplication<br/><i>Proactive/retroactive</i>"]
    end

    subgraph "Association & Learning"
        HE["🔗 3-Layer Cognitive Graph<br/>Hebbian + Entity + Temporal<br/><i>Off-heap graph structures</i>"]
    end

    subgraph "Consolidation & Planning"
        HP["💤 Hippocampus<br/>Sleep Consolidation<br/><i>ReflectDaemon cycle</i>"]
        PR["📋 Prospective<br/>Future Intents<br/><i>Scheduled reminders</i>"]
        MM["🔍 Metamemory<br/>Self-Reflection<br/><i>Confidence calibration</i>"]
    end

    DA --> STE
    AM --> STE
    STE --> CT
    CT --> HE
    HE --> HP

    style HE fill:#e74c3c,color:white
    style DA fill:#f39c12,color:white
    style HP fill:#9b59b6,color:white
```


## Key Mathematical Models

### Temporal Decay (Ebbinghaus Forgetting Curve)

Spector approximates the exponential forgetting curve using precomputed decay buckets — avoiding expensive `Math.exp()` calls in the hot loop:

$$R(t) = e^{-\lambda t / S}$$

Where $R(t)$ is retrieval strength, $\lambda$ is the decay rate, $t$ is time since encoding, and $S$ is storage strength. Spector discretizes this into 9 buckets (see [Scoring Pipeline](scoring-pipeline.md)).

> **Reference**: Ebbinghaus, H. (1885). *Über das Gedächtnis*[^13]

### Reconsolidation (Spacing Effect)

Each recall shifts the decay bucket backward, simulating how retrieved memories become more durable:

$$\text{adjustedBucket} = \text{rawBucket} - \lfloor \text{recallCount} / 3 \rfloor$$

> **Reference**: Bjork & Bjork (1992). *A New Theory of Disuse*[^14]

### Surprise Detection (Dopamine Prediction Error)

The importance signal uses a Z-score from Welford's online statistics:

$$\text{importance} = \alpha \cdot \sigma\left(\frac{x - \mu}{\sigma}\right) + \beta \cdot \text{temporalNovelty}$$

Where $\sigma()$ is the sigmoid function, $\alpha = 0.6$, $\beta = 0.4$.

> **Reference**: Schultz, W. (1997). *A neural substrate of prediction and reward*[^3]

### Hebbian Edge Strengthening

Co-ingested memories strengthen their bidirectional edge:

$$w_{ij}(t+1) = w_{ij}(t) + \Delta w$$

With decay during consolidation: $w_{ij}(t+1) = 0.9 \cdot w_{ij}(t)$

> **Reference**: Hebb, D.O. (1949). *The Organization of Behavior*[^5]

### STDP — Spike-Timing Dependent Plasticity

Directed causal edges are strengthened when tag A is recalled *before* tag B:

$$\Delta w = \begin{cases} A_+ \cdot e^{-\Delta t / \tau_+} & \text{if } \Delta t > 0 \text{ (causal)} \\ -A_- \cdot e^{\Delta t / \tau_-} & \text{if } \Delta t < 0 \text{ (anti-causal)} \end{cases}$$

> **Reference**: Bi & Poo (2001). *Synaptic modification by correlated activity*[^6]

### Habituation Penalty

Repeated recall of the same memory incurs an exponentially increasing penalty:

$$\text{penalty}(n) = 1 - e^{-\gamma \cdot n}$$

Where $n$ is the number of times the memory appeared in recent results and $\gamma$ controls penalty steepness.

> **Reference**: Thompson & Spencer (1966). *Habituation: A model phenomenon*[^7]


## Explore Each System

<div class="grid cards" markdown>

-   :material-brain:{ .lg .middle } **Cortex — Tier Stores**

    ---

    Working, Episodic, Semantic, and Procedural memory tiers

    [:octicons-arrow-right-24: Cortex](cortex.md)

-   :material-flash:{ .lg .middle } **Synapse — Tags & Scoring**

    ---

    Bloom filter encoding, binary layout, 6-phase scorer

    [:octicons-arrow-right-24: Synapse](synapse.md)

-   :material-head-lightning-bolt:{ .lg .middle } **Dopamine — Surprise**

    ---

    Welford Z-score, flashbulb encoding, importance scoring

    [:octicons-arrow-right-24: Dopamine](dopamine.md)

-   :material-heart:{ .lg .middle } **Amygdala — Valence**

    ---

    Emotional coloring, valence-based filtering

    [:octicons-arrow-right-24: Amygdala](amygdala.md)

-   :material-share-variant:{ .lg .middle } **3-Layer Cognitive Graph**

    ---

    Hebbian, Entity-Relationship, and Temporal Causal graphs

    [:octicons-arrow-right-24: Cognitive Graph](hebbian.md)

-   :material-sleep:{ .lg .middle } **Hippocampus — Consolidation**

    ---

    Sleep cycles, decay, episodic-to-semantic promotion

    [:octicons-arrow-right-24: Hippocampus](hippocampus.md)

</div>

