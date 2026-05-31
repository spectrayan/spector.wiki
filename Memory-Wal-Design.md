title: "WAL Design — Write-Ahead Log"
description: "Append-only binary WAL with chunked files, CRC-32 integrity, DEFLATE compression, crash recovery, CRDT merge, and cloud replication for cognitive memory durability."

## Why a WAL?

Cognitive memory stores mutable state (importance, valence, recall count, tags) in off-heap `MemorySegment` buffers. Without durability, a JVM crash loses everything. The WAL provides:

| Concern | WAL Guarantee |
|---|---|
| **Crash recovery** | Replay the log → full state reconstruction |
| **Ordering** | Monotonic sequence numbers → total order |
| **Distributed sync** | Ship events after a high-water mark → pull-based replication |
| **Auditability** | Every mutation is recorded (who, what, when) |
| **Compaction** | Truncate chunks below a snapshot HWM |


## Dual Mode Operation

`MemoryWal` operates in two modes, selected at construction time:

| Mode | Constructor | Storage | Durability | Use Case |
|---|---|---|---|---|
| **File-backed** | `new MemoryWal(walDir)` | Append-only chunk files | ✅ Survives crashes | Production |
| **In-memory** | `new MemoryWal()` | `ArrayList<WalEvent>` | ❌ Volatile | Testing, ephemeral agents |

```java
// Production: durable WAL with 8MB chunk rolling
MemoryWal wal = new MemoryWal(Path.of(".spector/memory/wal"));

// Production: custom chunk size + compression + per-write fsync
MemoryWal wal = new MemoryWal(walDir, 16 * 1024 * 1024, true, 512, true);

// Testing: in-memory, no disk I/O
MemoryWal wal = new MemoryWal();
```


## Binary Record Format (V2)

### File Header

Each WAL chunk file begins with an 8-byte header:

```
Offset   Size   Field      Value
──────   ────   ─────      ─────
  0       4B    magic      0x53504543 ("SPEC" in ASCII)
  4       4B    version    2
```

### Record Layout

Each event is serialized as a **40-byte fixed header** followed by variable-length segments, aligned to 8-byte boundaries:

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         recMagic (2B)         |  version (1B) |   flags (1B)  |  ← Offset 0
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  typeOrd (1B) |          idLen (2B)           | reserved (1B) |  ← Offset 4
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+                      sequence (8B)                            +  ← Offset 8
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+                timestamp — epoch millis (8B)                  +  ← Offset 16
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    payloadLen (4B)                             |  ← Offset 24
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    payloadCRC (4B)                             |  ← Offset 28
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     reserved (4B)                             |  ← Offset 32
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     headerCRC (4B)                            |  ← Offset 36
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  memoryId (idLen bytes, UTF-8)                |  ← Offset 40
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          payload (payloadLen bytes, optionally compressed)    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 padding (0–7 bytes to 8-byte align)           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Field Reference

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 2B | `recMagic` | `0x5741` ("WA") — record start sentinel |
| 2 | 1B | `version` | Record format version (matches file version) |
| 3 | 1B | `flags` | Bit 0: compressed payload |
| 4 | 1B | `typeOrd` | `WalEvent.EventType` ordinal |
| 5 | 2B | `idLen` | Memory ID length in bytes (unsigned) |
| 7 | 1B | reserved | Future use |
| 8 | 8B | `sequence` | Monotonic sequence number |
| 16 | 8B | `timestamp` | Epoch milliseconds |
| 24 | 4B | `payloadLen` | Payload length in bytes |
| 28 | 4B | `payloadCRC` | CRC-32 of (possibly compressed) payload |
| 32 | 4B | reserved | Future use |
| 36 | 4B | `hdrCRC` | CRC-32 of bytes [0..35] |
| 40 | N | `memoryId` | UTF-8 encoded memory ID |
| 40+N | M | `payload` | Event-specific data |
| 40+N+M | P | padding | `(8 - ((N+M) % 8)) % 8` zero bytes |

**Total record size**: `40 + idLen + payloadLen + padding`

### Integrity: Dual CRC-32

Every record has **two** independent CRC-32 checksums:

```mermaid
graph LR
    H["Header bytes 0-35"] -->|CRC-32| HC["Header CRC (offset 36)"]
    P["Payload bytes"] -->|CRC-32| PC["Payload CRC (offset 28)"]

    HC -->|verified on read| V1["✅ Header intact"]
    PC -->|verified on read| V2["✅ Payload intact"]

    style HC fill:#00b894,color:white
    style PC fill:#00b894,color:white
```

This split design detects:

- **Torn headers**: header CRC fails → truncate at record start
- **Corrupt payloads**: payload CRC fails → quarantine chunk file
- **Partial writes**: record magic missing → truncate at boundary


## Crash Recovery

On startup, `MemoryWal` automatically recovers from disk:

```mermaid
sequenceDiagram
    participant JVM as ☕ JVM Restart
    participant WAL as 📝 MemoryWal
    participant FS as 💾 Filesystem

    JVM->>WAL: new MemoryWal(walDir)
    WAL->>FS: findChunkFiles() — sorted by name
    loop Each chunk file
        WAL->>FS: Open FileChannel (READ+WRITE)
        WAL->>WAL: Validate file header (magic + version)
        loop Each record
            WAL->>WAL: Read 40B header
            WAL->>WAL: Verify record magic (0x5741)
            WAL->>WAL: Verify header CRC-32
            WAL->>WAL: Read variable segments
            WAL->>WAL: Verify payload CRC-32
            alt Torn write detected
                WAL->>FS: truncate(startPos) — repair in place
                WAL->>WAL: Stop reading this chunk
            else Mid-log corruption
                WAL->>FS: Move to .quarantine/
                WAL->>WAL: Throw WalCorruptionException
            end
        end
    end
    WAL->>WAL: Restore sequenceCounter to max(seq)
    WAL->>WAL: Open next chunk for writing
```

### Corruption Recovery Strategy

Because distributed nodes can experience power cuts, OS crashes, or disk hardware decay, the recovery process must handle corruption gracefully and **never allow silent data loss**.

#### Classification of Corruptions

```mermaid
graph TD
    A["WAL Boot Scan"] --> B{"Verify Record CRC?"}
    B -->|"All Valid"| C["✅ Replay Completed"]
    B -->|"CRC Mismatch / Truncated"| D{"Corruption at file tail?"}
    D -->|"Yes — Torn Write"| E["Auto-Repair: truncate(startPos)"]
    D -->|"No — Mid-Log Bit Rot"| F["Fatal: Quarantine Protocol"]
    E --> G["Resume writing after last valid record"]
    F --> H["Halt boot + move file to .quarantine/"]
    H --> I["Throw WalCorruptionException"]
    I --> J["Cold Bootstrap from healthy peer"]

    style C fill:#00b894,color:white
    style E fill:#fdcb6e,color:black
    style F fill:#d63031,color:white
```

#### A. Torn Writes (End-of-File Corruption)

| Aspect | Detail |
|---|---|
| **Cause** | Crash occurred while writing a record, leaving an incomplete block at the active chunk's tail |
| **Diagnosis** | Record's expected boundary exceeds actual file size, or header/payload CRC fails with no subsequent valid records in the file |
| **Safety** | The write was never acknowledged to the caller — the event is uncommitted |
| **Resolution** | `handleTornWrite()` truncates the file to `startPos` (the last fully-written record boundary) and forces to disk. Writing resumes from the repaired position |

```java
private void handleTornWrite(Path path, FileChannel fc, long startPos) throws IOException {
    log.warn("Torn WAL record detected in {} at position {}. "
           + "Truncating file to recovery boundary.", path, startPos);
    fc.truncate(startPos);
    fc.force(true);
}
```

#### B. Mid-Log Corruption (Bit Rot)

| Aspect | Detail |
|---|---|
| **Cause** | Magnetic/SSD decay in historical, closed chunks — a valid record is followed by corrupted bytes, then more valid records |
| **Diagnosis** | CRC mismatch detected at a position that is NOT the file tail — valid records exist after the corruption point |
| **Safety** | Truncating would discard **committed** operations, causing silent partition state divergence |
| **Resolution** | **Never auto-repair.** The chunk is moved to `.quarantine/` to preserve forensic evidence, and a `WalCorruptionException` halts startup. In cluster mode, the node initiates a **Cold Bootstrap** from a healthy peer |

```java
private void handleMiddleLogCorruption(Path path, FileChannel fc,
                                        long startPos, String reason) throws IOException {
    log.error("Fatal mid-log corruption in {} at position {}: {}. "
            + "Triggering quarantine.", path, startPos, reason);
    fc.close();

    Path quarantineDir = path.getParent().resolve(".quarantine");
    Files.createDirectories(quarantineDir);
    Path quarantinedPath = quarantineDir.resolve(path.getFileName());
    Files.move(path, quarantinedPath, StandardCopyOption.REPLACE_EXISTING);

    throw new WalCorruptionException(
        "Fatal WAL corruption: " + reason + " at position " + startPos);
}
```

#### Summary Matrix

| Scenario | Detection | Action | Data Loss? |
|---|---|---|---|
| **Torn write** (EOF) | Record too short or CRC fails at tail | `truncate(startPos)` — auto-repair | ❌ No — write was uncommitted |
| **Bit rot** (mid-log) | CRC fails with valid records after | Quarantine + `WalCorruptionException` | ❌ No — manual recovery required |
| **Invalid file magic** | File header ≠ `0x53504543` | Skip file, log warning | ❌ No — file is not a WAL |
| **Version mismatch** | File version ≠ `WAL_VERSION` | Skip file, log warning | ❌ No — incompatible format |

> **Warning:** Why Not Auto-Repair Bit Rot?
    Truncating in the middle of a historical chunk would discard committed operations that downstream consumers (replicas, snapshots) may depend on. The quarantine-and-halt approach ensures **zero silent data loss** — the operator or cluster protocol must explicitly resolve the corruption before the node can serve traffic.


## Distributed Sync — CloudSync

`CloudSync` provides **pull-based replication** between agents using the WAL as the replication log:

```mermaid
graph LR
    subgraph "Agent A"
        WA["MemoryWal A"] --> CSA["CloudSync A"]
    end

    subgraph "Agent B"
        WB["MemoryWal B"] --> CSB["CloudSync B"]
    end

    CSA -->|"exportEvents(remoteHwm)"| EVENTS["WAL Events"]
    EVENTS -->|"importEvents()"| CSB

    CSB -->|"CRDT merge"| WB

    style CSA fill:#0984e3,color:white
    style CSB fill:#0984e3,color:white
    style EVENTS fill:#fdcb6e,color:black
```

### Replication Protocol

1. **Agent B** sends its `highWaterMark` to Agent A
2. **Agent A** calls `wal.replay(remoteHwm)` → returns only new events
3. Events are shipped to Agent B (in-process V2, HTTP/gRPC V3)
4. **Agent B** replays each event into its local memory store
5. Conflicts are resolved via **CRDT merge** (see below)

### Cold Bootstrap

When a new agent joins (or corruption triggers a full resync):

```java
// Download snapshot from leader and restore local state
long leaderHwm = CloudSync.bootstrapFromLeader(
    "http://leader:7070",
    localPersistenceDir
);
```

The leader serves its entire off-heap state as a zip archive via `GET /api/v2/memory/snapshot`. The new agent unpacks it, restoring all mmap partition files and WAL chunks.


## Thread Safety

| Operation | Lock | Mechanism |
|---|---|---|
| `append()` | `writeLock` (ReentrantLock) | Serializes writes — safe with Virtual Threads |
| `replay()` | None | Reads from in-memory `ArrayList` snapshot |
| `truncateBefore()` | `writeLock` | Serializes with appends |
| `close()` | `writeLock` | Final `force(true)` + channel close |

> **Tip:** No `synchronized`
    `MemoryWal` uses `ReentrantLock` exclusively — never `synchronized` — to avoid Virtual Thread pinning. This is consistent with the zero-`synchronized` policy across the entire Spector codebase.


## Storage Adapter SPI

For cloud-based WAL replication, the `StorageAdapter` SPI provides a pluggable backend:

```java
public interface StorageAdapter extends AutoCloseable {
    void upload(String namespace, String chunkName, ByteBuffer data);
    ByteBuffer download(String namespace, String chunkName);
    List<String> listChunks(String namespace);
    List<String> listNamespaces();
    boolean isAvailable();
}
```

Planned implementations:

| Adapter | Backend | Status |
|---|---|---|
| `S3StorageAdapter` | AWS S3 | Planned (V3) |
| `GcsStorageAdapter` | Google Cloud Storage | Planned (V3) |
| `LocalStorageAdapter` | Local filesystem | Planned (V3) |

