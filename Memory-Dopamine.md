title: "Dopamine — Surprise Detection"
description: "How SurpriseDetector uses Welford online statistics to automatically score memory importance based on novelty."

## The Problem

Without surprise detection, an AI agent treats all memories as equally important. A routine "code compiled successfully" gets the same importance as "production database corrupted." This leads to:

- Important memories drowning in noise
- Critical errors being forgotten as quickly as routine events
- No adaptive importance — every memory starts at the same baseline


## WelfordStats — Online Statistics

`WelfordStats` implements Welford's algorithm for numerically stable online mean and variance computation:

```java
public final class WelfordStats {
    private long count = 0;
    private double mean = 0.0;
    private double m2 = 0.0;  // Sum of squared differences
    
    public synchronized void update(double value) {
        count++;
        double delta = value - mean;
        mean += delta / count;
        double delta2 = value - mean;
        m2 += delta * delta2;
    }
    
    public double variance() {
        return count < 2 ? 0.0 : m2 / (count - 1);
    }
    
    public float zScore(double value) {
        double stdDev = Math.sqrt(variance());
        return stdDev < 1e-9 ? 0f : (float) ((value - mean) / stdDev);
    }
}
```

> **Tip:** Why Welford?
    Naive variance computation (`Σ(x-μ)²/n`) requires two passes or suffers from catastrophic cancellation with floating-point arithmetic. Welford's algorithm maintains numerical stability with a single pass — critical for an always-running system that processes millions of memories over its lifetime.


## Integration with Ingestion Pipeline

The surprise detection happens at **Step 3** of the ingestion pipeline:

```java
// In CognitiveIngestionTarget.ingestCognitive()

// Step 1: Embed
float[] vector = embeddingProvider.embed(text).vector();
float l2Norm = VectorOps.l2Norm(vector);

// Step 2: Encode tags
long synapticTags = SynapticTagEncoder.encode(tags);

// Step 3: Surprise detection
float importance = surpriseDetector.computeDualImportance(l2Norm, synapticTags);

// Step 4: Flashbulb check
FlashbulbDecision flashbulb = flashbulbPolicy.evaluate(
    surpriseDetector.lastZScore(), importance);
if (flashbulb.isFlashbulb()) {
    importance = 1.0f;
    flags |= FLAG_PINNED;
}
```

