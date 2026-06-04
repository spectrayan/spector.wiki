# ⚡ Welcome to Spector

> **The Zero-Overhead, Agent-Ready AI Memory Backbone.**

Welcome to the Spector documentation. Whether you're connecting AI agents via MCP, building RAG pipelines, or need sub-millisecond search with zero infrastructure — you're in the right place.

---

## 🗺️ Choose Your Path

### 🚀 I want to use Spector

| Page | Description |
|------|-------------|
| [[Quick Start|Getting-Started--Quickstart]] | Build, run, and search in 5 minutes |
| [[Installation|Getting-Started--Installation]] | Prerequisites and setup options |
| [[MCP Server Guide|Sdk-Usage--Mcp-Server]] | Connect Claude Desktop, Cursor, or custom agents |
| [[Configuration|Configuration--Parameters]] | All parameters with tuning advice |
| [[REST API Reference|Api-Reference--Rest-Endpoints]] | All endpoints with curl examples |
| [[Cognitive Memory|Memory]] | Getting started with AI agent memory |

### 🧠 I want to understand how it works

| Page | Description |
|------|-------------|
| [[Architecture Overview|Architecture--Overview]] | Module diagram, data flow, threading model |
| [[Core Concepts|Architecture--Core-Concepts]] | HNSW, IVF-PQ, BM25, RRF, SIMD deep-dives |
| [[SVASQ Quantization|Deep-Dives--Svasq-Deep-Dive]] | Our proprietary SIMD-first quantization engine |
| [[Memory Internals|Memory--Architecture]] | How cognitive memory works under the hood |
| [[6-Phase Scoring Pipeline|Memory--Scoring-Pipeline]] | Fused SIMD scoring across memory tiers |
| [[Real-Embedding Benchmarks|Deep-Dives--Real-Embedding-Benchmarks]] | Empirical sweeps on 4096-dim embeddings |

### 🤝 I want to contribute

| Page | Description |
|------|-------------|
| [[Contributing Guide|Operations--Contributing]] | Development setup and PR process |
| [[JDK API Status|Getting-Started--Jdk-Api-Status]] | Vector API, Panama FFM compatibility |
| [[FAQ]] | Common questions answered |

---

## 🔥 Key Numbers

| Metric | Value |
|--------|-------|
| 🧠 Cognitive Recall | **0.13ms** p50 at 1M memories |
| ⚡ Vector Search | **88µs** p50 (10K docs, 128-dim) |
| 🚀 Peak QPS | **61,011** concurrent searches |
| 🤖 MCP Tools | **13 tools** (6 search + 7 cognitive memory) |
| 🗜️ Compression | **4×–32×** (SVASQ-8 to IVF-PQ) |
| ✅ Test Suite | **685+ tests**, all passing |
| 📦 Dependencies | **Zero** (JDK only) |

---

## 💡 How It Works

```mermaid
graph LR
    A["🤖 AI Agent"] --> B["📡 MCP Server"]
    B --> C["⚡ SpectorEngine"]
    C --> D["🧠 Hybrid Search"]
    D --> E["🎯 RRF Fusion"]
    E --> F["🤖 LLM Re-ranking"]
    F --> G["✨ Results"]
    
    H["📄 Document"] --> I["🧩 Chunking"]
    I --> J["🧬 Embedding"]
    J --> C
```

> [!TIP]
> New here? Start with [[Quick Start|Getting-Started--Quickstart]] to build and run your first search in under 5 minutes. Want to connect an AI agent? See the [[MCP Server Guide|Sdk-Usage--Mcp-Server]].

---

## 🌟 Project Stats

| | |
|---|---|
| **Language** | Java 25 |
| **License** | Apache 2.0 · [BSL 1.1](https://github.com/spectrayan/spector/blob/main/spector-memory/LICENSE) (memory module) |
| **Modules** | 25 Maven modules |
| **Dependencies** | Zero (JDK only) |
| **SIMD** | AVX2 / AVX-512 / NEON |
| **GPU** | CUDA via Panama FFM |
| **MCP** | Built-in, 13 agent-ready tools |
| **Distributed** | gRPC fan-out + consistent hashing |

---

**Built with ⚡ by [Spectrayan](https://www.spectrayan.com/)** · [GitHub](https://github.com/spectrayan/spector) · [Apache 2.0](https://github.com/spectrayan/spector/blob/main/LICENSE) · [BSL 1.1 (memory)](https://github.com/spectrayan/spector/blob/main/spector-memory/LICENSE)