title: "Sync — Persistence & Replication"
description: "Write-Ahead Log for durability and CRDT merge strategy for distributed memory synchronization."

## MemoryWal — Write-Ahead Log

The `MemoryWal` provides crash-safe durability for cognitive memory operations:

```java
public final class MemoryWal implements AutoCloseable {

    /**
     * Appends a REMEMBER event to the WAL.
     */
    public void appendRemember(String id, MemoryType type, byte[] quantizedVec,
                                CognitiveHeader header, String text,
                                MemorySource source, String[] tags) { ... }

    /**
     * Appends a FORGET event to the WAL.
     */
    public void appendForget(String id) { ... }

    /**
     * Replays all WAL events to rebuild memory state after restart.
     */
    public void replay(WalEventHandler handler) { ... }

    /**
     * Returns the number of events in the WAL.
     */
    public long eventCount() { ... }

    /**
     * Returns the high-water mark (latest event offset).
     */
    public long highWaterMark() { ... }
}
```

**Two modes**:

| Mode | Storage | Use Case |
|---|---|---|
| **File-backed** | Append-only log file | Production — survives JVM restarts |
| **In-memory** | `ArrayList<WalEvent>` | Testing — fast, no disk I/O |


## Next Steps

- :material-memory: [**Off-Heap Panama Design**](panama-design.md) — how persistence interacts with mmap
- :material-brain: [**Architecture**](architecture.md) — system overview
