title: "Interference — Deduplication"
description: "SemanticDeduplicator detects near-duplicate memories and merges them to prevent proactive interference."

## The Problem

Without deduplication, an agent remembering the same fact repeatedly creates redundant entries:

```
memory[0]: "User prefers dark mode"     importance=0.8
memory[1]: "User prefers dark mode"     importance=0.7
memory[2]: "The user likes dark mode"   importance=0.9  ← near-duplicate
```

These compete during recall, waste storage, and dilute the Hebbian co-activation signal.


## Integration

Deduplication runs during the ingestion pipeline **after embedding but before writing**. If a merge occurs, no new record is created — the existing record is updated in-place.

