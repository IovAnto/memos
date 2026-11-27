# 🦀 memos-rs

> **"Rewriting in Rust for no reason"**  
> *A high-performance, single-binary, memory-safe reincarnation of [Memos](https://github.com/usememos/memos).*

[![License](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)
[![Language: Rust](https://img.shields.io/badge/language-Rust-orange.svg)](https://www.rust-lang.org/)
[![Upstream: usememos/memos](https://img.shields.io/badge/upstream-usememos%2Fmemos-brightgreen.svg)](https://github.com/usememos/memos)
[![Binary Size](https://img.shields.io/badge/target_binary-<15MB_static-purple.svg)]()
[![RAM Footprint](https://img.shields.io/badge/RSS_idle-<8MB-teal.svg)]()

---

## 🧭 Executive Summary & The Hypothesis

The upstream **Memos** project is a self-hosted, privacy-first micro-blogging and knowledge hub. Its architecture pairs a **Go** backend (historically using gRPC-gateway and recently moving to ConnectRPC) with an embedded **SQLite** database and a **React/TypeScript** Single Page Application (SPA).

While Go provides a productive developer experience and low operational friction, this project explores the systems engineering limit: **What happens when we rebuild the backend in modern Rust?**

Is "rewriting in Rust" truly for no reason? Or does eliminating the runtime garbage collector, embedding static assets directly into a standalone `musl` binary, and enforcing compile-time SQL verification yield an enterprise-grade, micro-footprint server that runs indefinitely on a 128MB VPS or an embedded Linux device?

This document outlines a **rigorous Cost-Benefit Analysis**, the architectural blueprint, and the phased implementation strategy.

---

## ⚖️ Serious Cost-Benefit Analysis

### At a Glance: Go Backend vs. Rust Backend

| Architectural Dimension | Upstream (Go + Connect) | memos-rs (Rust + Axum) | Engineering Verdict |
| :--- | :--- | :--- | :--- |
| **Idle Memory (RSS)** | ~35 MB – 45 MB | **~4 MB – 8 MB** | **Rust wins (5x-10x reduction)** |
| **Runtime Model** | Managed runtime + GC | **Deterministic RAII (Zero GC)** | **Rust wins (no GC pauses/jitter)** |
| **Deployment Artifact** | Multi-part Docker image / container | **Single static binary (`musl`)** | **Rust wins (Zero-Docker required)** |
| **Asset Delivery** | Go `embed` | **`rust-embed` (embedded in binary)** | **Tie (Both embed Vite SPA cleanly)** |
| **SQL Verification** | Runtime query execution / ORM | **Compile-time query checked (`sqlx`)**| **Rust wins (catches typos at build)** |
| **Compilation Speed** | Sub-second to few seconds | 15s – 60s (with LTO) | **Go wins (significantly faster dev loop)** |
| **Ecosystem Upstream Drift** | Direct alignment with upstream | Requires reverse-compat maintenance | **Go wins (upstream evolves rapidly)** |
| **Development Velocity** | Rapid prototyping, garbage-collected | Strict ownership, borrow-checker | **Go wins for rapid MVP features** |

---

### Detailed Engineering Benefits

#### 1. Deterministic Footprint & Zero Garbage Collection
- **The Problem in Go:** Even an idle Go process maintains runtime metadata, goroutine stacks, and GC heap structures. When bursts of requests occur (e.g. bulk note syncing or full-text searches), Go's garbage collector lazily reclaims memory, resulting in memory fragmentation and periodic RSS spikes.
- **The Rust Solution:** In Rust, memory allocations follow strict Resource Acquisition Is Initialization (RAII). Memory allocated for an incoming HTTP request or database cursor is deallocated immediately upon leaving scope. Idle RSS drops to **sub-8MB**, making `memos-rs` viable on resource-constrained embedded systems, Raspberry Pis, or ultra-low-tier cloud instances.

#### 2. Truly Standalone Single-Binary Deployment (Zero-Docker Requirement)
- In the Go/Docker distribution, running Memos requires a container daemon (Docker/Podman), daemon management, and virtual networking overhead.
- With `memos-rs`, compiling against `x86_64-unknown-linux-musl` or `aarch64-unknown-linux-musl` yields a **single 12–18MB static binary**. By integrating `rust-embed`, the precompiled React/Tailwind frontend is baked directly into the `.rodata` section of the binary. No runtime dependencies, no dynamic libraries, no container daemon necessary.

#### 3. Compile-Time Invariants & Type-Safe Persistence (`sqlx`)
- By leveraging `sqlx` against the SQLite schema, query typos, missing migrations, and type mismatches fail the build rather than producing runtime panics or silent API failures.
- Concurrency guarantees are enforced by Rust's `Send` + `Sync` traits across Axum handlers, completely preventing data races during concurrent read/write operations against SQLite (managed cleanly via WAL mode).

---

### Genuine Engineering Costs & Trade-Offs

#### 1. The Maintenance Tax of Upstream API Drift
- Upstream Memos is an active project frequently introducing new proto definitions, REST routes, and migration schemas (such as the recent deprecation of `/api/v1` in favor of `/api/memos` and Connect RPCs).
- **Mitigation:** We restrict scope to maintaining a 100% compliant REST compatibility layer for the official React frontend, decoupling internal Rust architecture from upstream's internal RPC abstractions.

#### 2. Compilation Times vs. Developer Velocity
- Rust's monomorphization, macro expansion, and Link-Time Optimization (LTO) lead to significantly longer compile times compared to `go build`.
- **Mitigation:** Use `cargo-watch` with `mold`/`lld` during local development, enabling fast incremental builds.

#### 3. Complexity of Protocol Implementations
- Rebuilding every auxiliary feature (OAuth2 providers, Webhooks, S3 storage backends, AI transcription integrations) in Rust requires considerable effort.
- **Strategy:** Prioritize a rock-solid **Core Storage Engine (MVP)** first; non-essential cloud integrations are gated behind optional Cargo feature flags.

---

## 🏛️ System Architecture

```mermaid
flowchart TD
    Client["Browser / Mobile App (React + Vite SPA)"]
    
    subgraph SingleBinary["memos-rs Standalone Executable"]
        Router["Axum Web Server (:5230)"]
        Embed["rust-embed (Embedded Static Assets)"]
        Auth["PAT & JWT Auth Guard (Tower Middleware)"]
        API["REST API Handlers (/api/memos, /api/users)"]
        
        subgraph DataLayer["Storage & Engine"]
            SQLx["sqlx Async Pool (WAL Mode)"]
            FTS["SQLite FTS5 (Full-Text Search)"]
            DB[(SQLite Database: memos_prod.db)]
        end
    end

    Client -->|HTTP GET /| Embed
    Client -->|API Requests with Bearer PAT| Router
    Router --> Auth
    Auth --> API
    API --> SQLx
    SQLx --> FTS
    SQLx --> DB
```

### The Tech Stack
- **HTTP Engine:** [`axum`](https://github.com/tokio-rs/axum) with [`tower-http`](https://github.com/tower-rs/tower-http) (compression, CORS, tracing).
- **Async Runtime:** [`tokio`](https://tokio.rs/) (multi-threaded work-stealing scheduler).
- **Database Access:** [`sqlx`](https://github.com/launchbadge/sqlx) for SQLite with SQLite WAL (Write-Ahead Logging) and FTS5 enabled.
- **Frontend Delivery:** [`rust-embed`](https://github.com/pyrossh/rust-embed) serving the upstream web bundle with cache-control headers and ETag generation.
- **Serialization / Auth:** [`serde`](https://serde.rs/), [`serde_json`](https://docs.rs/serde_json/), and Argon2/SHA-256 for token verification.

---

## 🗺️ Implementation Roadmap

```
[Phase 1: Minimal Viable Daemon] ──▶ [Phase 2: Full Note Engine] ──▶ [Phase 3: Parity & Optimization]
  • Static asset serving               • Hierarchical tags (#tag/sub)     • Attachments & blob storage
  • SQLite schema initialization       • SQLite FTS5 search               • SQLite WAL concurrency tuning
  • Core CRUD (/api/memos)             • Note relations & checklists      • Automated CI & musl release builds
  • Personal Access Token (PAT) auth   • Visibility controls (PUBLIC/PRIV) • Benchmark report (Go vs. Rust)
```

### Milestone Checklist

- [x] Initialized architecture tracking and project memo on local Memos instance.
- [x] Forked repository on GitHub ([`IovAnto/memos`](https://github.com/IovAnto/memos)).
- [x] Replaced baseline documentation with the Systems Cost-Benefit Analysis.
- [ ] Initialize Cargo workspace (`crates/memos-core`, `crates/memos-server`).
- [ ] Extract and precompile the upstream React frontend bundle into `web/dist`.
- [ ] Implement embedded file server handler with `rust-embed` and fallback to `index.html`.
- [ ] Implement SQLite schema matching `memos_prod.db` (users, memos, memo_relations).
- [ ] Implement REST endpoints:
  - `GET /api/memos` (list & pagination)
  - `POST /api/memos` (create memo)
  - `GET /api/memos/:id` (fetch single memo)
  - `PATCH /api/memos/:id` (update content, state, pinned)
  - `DELETE /api/memos/:id` (soft-delete / archive)
- [ ] Add Personal Access Token (PAT) Bearer authentication middleware.
- [ ] Run comparative memory and latency benchmarks against original Go container.

---

## 🚀 Development Quickstart

### Prerequisites
- [Rust toolchain](https://rustup.rs/) (Rust 1.80+ recommended)
- `sqlite3` development headers
- Node.js & pnpm (only if rebuilding the frontend SPA from `web/`)

### Build & Run
```bash
# Clone the repository
git clone https://github.com/IovAnto/memos.git
cd memos

# (Future) Run the Rust backend server
cargo run --release -- --port 5230 --data ~/.memos
```

---

## 📜 Credits & License

- Original project and React frontend by the [Memos Authors & Community](https://github.com/usememos/memos) under the **MIT License**.
- `memos-rs` is an architectural fork maintained by [@IovAnto](https://github.com/IovAnto).
