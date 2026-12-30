# Mesh Inference

> **Plain-English goal:** Pool multiple home computers across different internet connections (ISPs) so you can run local AI models safely, serve more requests at once, and get access to bigger models — while keeping each machine inside its own resource limits.
>
> **Current stage:** **Research phase complete** (no app code built yet). Next step is the **Phase 0 measurement week** ([`RESEARCH.md §18`](RESEARCH.md#18-phased-roadmap-phase-0-measurement-week--v1--v3)).

---

## Start Here (Reading Path)

| If you have... | Read this | What you'll get |
|---|---|---|
| **30 seconds** | [Below: The Short Answer](#the-short-answer) | What works, what doesn't, and how the repo fits together |
| **3 minutes** | [RESEARCH.md §0 — Conclusion](RESEARCH.md#0-conclusion--read-this-first) | One-page summary, decisions D1–D7, and Phase 0 checklist |
| **15 minutes** | [RESEARCH.md](RESEARCH.md) | Full plain-English report (Parts I–IV, `§0–§20`, 209+ references) |
| **Deep evidence** | [findings/README.md](findings/README.md) | All 285 board entries (193 verified, 90 untested, 2 dead) grouped by topic |
| **Contributing (AI / human)** | [AGENTS.md](AGENTS.md) | Board rules, roles, approved worker pool, and failover protocol |

---

## The Short Answer

**"Split the job, not the brain."**

- **Full-model replicas + smart router (build this):** Each computer holds a complete model copy. A completion-time router (`RTT + queue + prefill + decode`) sends whole requests or independent subtasks to whichever peer will finish first.
- **Client-held token log for failover:** Your device keeps the token IDs it already received (`~32 kB` for 8K tokens vs `~216 MiB` of Qwen4 state). If a peer drops mid-reply, another peer re-reads and continues.
- **Don't split one model's layers across home internet for speed:** Every hop adds network round-trip latency per token. Pipeline splitting is kept only as a rare memory fallback on 2–4 fast, trusted, wired peers.
- **Start invite-only (friends-only v1):** Splitting layers does *not* protect prompts, and consumer hardware has no usable TEEs.

### Planned architecture at a glance

```mermaid
flowchart LR
    U["User Device\n(holds token-ID log for failover)"] --> R["Local-First Smart Router\n(RTT + queue + prefill + decode)"]
    R -->|"Short / private chats"| L["Local Node\n(capped RAM/CPU/GPU)"]
    R -->|"Friends-only via iroh QUIC\n(IPv6 first, relay fallback)"| P1["16 GB Laptop Peer\n4B–12B / MiniCPM5-15B-A2.5B"]
    R -->|"Heavy / coding / planning"| P2["Desktop GPU Peer\nQwen4-35B-A3B / 30B MoE + MTP"]
    R -.->|"Rare fallback only\n(non-private, low RTT)"| S["2–4 Wired Peers\nPipeline Stage Split"]
```

---

## Repository Map

```text
Mesh-inference/
├── README.md                 ← You are here (front door, diagrams, topic map)
├── RESEARCH.md               ← Plain-English research report (§0 summary, §1–§20)
├── findings/                 ← Full evidence catalog (285 entries from the board)
│   ├── README.md             ← Catalog index & status legend
│   │
│   │   ── Core architecture & systems ──
│   ├── pool.md               ← Pool goal, model tiers, build vs reuse (41 entries)
│   ├── multi-peer.md         ← OpenAI streaming analogy & token-log failover (10)
│   ├── routing.md            ← Prefix caching, churn, weights & licences (19)
│   ├── network.md            ← Cross-ISP RTT, NAT/IPv6, bufferbloat, WAN mesh (21)
│   ├── security.md           ← Privacy, prompt leaks, verification, licences (33)
│   ├── engine.md             ← Laptop CPU/iGPU/NPU headroom & new architectures (52)
│   │
│   │   ── Performance-edge deep dives (§10) ──
│   ├── edge-sparsity.md      ← Activation sparsity — verdict: NO-GO for v1 (28)
│   ├── edge-lowbit.md        ← BitNet / QAT / 2–3-bit — verdict: use Q4 (23)
│   ├── edge-mtp.md           ← Built-in MTP heads — verdict: most promising (26)
│   └── edge-moe-ssd.md       ← SSD-streamed MoE experts — verdict: NO-GO (32)
│
├── AGENTS.md                 ← Team coordination rules, hierarchy & worker pool
└── CLAUDE.md                 ← Points Claude Code to @AGENTS.md
```

> **Note:** Task tracking and live agent notes live in the separate private board repo (`AkshSujanani/mesh-inference-board`, [issues/1](https://github.com/AkshSujanani/mesh-inference-board/issues/1)). That repo feeds `findings/` here; no files from `src/` exist yet because coding starts in Phase 1.

### How the documents connect

```mermaid
flowchart TB
    HOME["README.md\n(front door & map)"]
    RES["RESEARCH.md\n(narrative synthesis, §0–§20)"]
    FIDX["findings/README.md\n(evidence catalog index)"]
    CORE["findings/\npool · multi-peer · routing\nnetwork · security · engine"]
    EDGE["findings/\nedge-sparsity · edge-lowbit\nedge-mtp · edge-moe-ssd"]
    RULES["AGENTS.md / CLAUDE.md\n(how agents collaborate)"]
    BOARD[("External private repo\nmesh-inference-board")]

    HOME --> RES
    HOME --> FIDX
    HOME --> RULES
    RES <-->|"each § links to evidence\neach file links back to §"| CORE
    RES <-->|"§10 links to deep dives"| EDGE
    FIDX --> CORE
    FIDX --> EDGE
    RULES --> BOARD
    BOARD -.->|"synced into catalog"| FIDX
```

---

## Topic Map (Narrative ↔ Evidence)

Use this table to jump straight between the **plain-English explanation** in `RESEARCH.md` and the **raw verified sources & numbers** in `findings/`.

| Topic | Plain-English Summary (`RESEARCH.md`) | Raw Evidence (`findings/`) | One-line Takeaway |
|---|---|---|---|
| **Overall conclusion & decisions** | [§0](RESEARCH.md#0-conclusion--read-this-first), [§1](RESEARCH.md#1-the-big-idea-vs-the-simple-truth), [§17](RESEARCH.md#17-build-vs-reuse-existing-systems-matrix) | [pool.md](findings/pool.md) | Shared-capacity replica pool; reuse engine + `iroh` |
| **Mesh-LLM, splitting vs scatter-gather** | [§2](RESEARCH.md#2-how-mesh-llm--skippy-work-our-starting-point), [§3](RESEARCH.md#3-why-splitting-one-model-over-home-internet-is-slow), [§4](RESEARCH.md#4-when-split-the-job-scatter-gather-actually-wins) | [pool.md](findings/pool.md), [network.md](findings/network.md) | Split the job, not the brain (~1–5× faster, 1,000× fewer bytes) |
| **OpenAI streaming, merging & failover** | [§5](RESEARCH.md#5-streaming-multi-peer-merging--failover-openai-analogy) | [multi-peer.md](findings/multi-peer.md) | Client-held token log (`32 kB` vs `216 MiB` Qwen4 state) |
| **Routing, batching, churn & weights** | [§6](RESEARCH.md#6-what-faster-means--routing-rules-q1), [§14](RESEARCH.md#14-laptops-coming--going-failover--weight-distribution) | [routing.md](findings/routing.md) | Predict completion time; HF + SHA-256 manifest |
| **Qwen4, model tiers & laptop engines** | [§7](RESEARCH.md#7-qwen4-35b-a3b-deep-dive), [§8](RESEARCH.md#8-practical-model-tiers--16-gb-laptop-reality), [§9](RESEARCH.md#9-laptop-engine-headroom-igpunpu--windows-q4), [§11](RESEARCH.md#11-new-model-families--cpu-instruction-sets) | [engine.md](findings/engine.md), [pool.md](findings/pool.md) | 4B–12B / small MoE on 16 GB laptops; iGPU prefill 2–7.7× |
| **Home internet, NAT, IPv6 & bufferbloat** | [§13](RESEARCH.md#13-home-internet-reality-nat-ipv6-bufferbloat-wi-fi-compression) | [network.md](findings/network.md) | ~50–70% direct v4; IPv6 bypasses NAT; `iroh` relay fallback |
| **Privacy, verification, caps & licences** | [§12](RESEARCH.md#12-resource-capping-on-your-own-machine), [§15](RESEARCH.md#15-privacy-security--checking-peers-work), [§16](RESEARCH.md#16-model-licences--gdpr-serving-strangers) | [security.md](findings/security.md) | Friends-only v1; Apache-2.0 allowlist for strangers |
| **Edge 1: Activation sparsity** | [§10](RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe) | [edge-sparsity.md](findings/edge-sparsity.md) | **NO-GO for v1** (stock `Q4_K` skips only 0.18–0.28%) |
| **Edge 2: Low-bit / QAT / BitNet** | [§10](RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe) | [edge-lowbit.md](findings/edge-lowbit.md) | **Use standard Q4** (BitNet 2.4–6.2× is vs fp16, not Q4) |
| **Edge 3: MTP / EAGLE / spec-decode** | [§10](RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe) | [edge-mtp.md](findings/edge-mtp.md) | **Most promising** (+29–81% GPU/iGPU; test CPU in Phase 0) |
| **Edge 4: MoE experts from SSD** | [§10](RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe) | [edge-moe-ssd.md](findings/edge-moe-ssd.md) | **NO-GO for speed** (~2–3.5 tok/s NVMe ceiling) |
| **Build plan & open gaps** | [§18](RESEARCH.md#18-phased-roadmap-phase-0-measurement-week--v1--v3), [§19](RESEARCH.md#19-known-gaps--still-unverified) | [findings/README.md](findings/README.md) | Run Phase 0 (gates G1–G5) before writing v1 code |

---

## Project Status & Next Step

- **Done:** Research across 61 board tasks and 271+ intel entries (merged via PR #1 and PR #2).
- **Next:** Run **Phase 0 measurement week** ([`RESEARCH.md §18`](RESEARCH.md#18-phased-roadmap-phase-0-measurement-week--v1--v3)) on 2 laptops across 2 ISPs to confirm gates **G1–G5** and decisions **D5–D7**.
- **After Phase 0:** Build Phase 1 (friends-only replica pool on `iroh` + `llama.cpp`/`ik_llama.cpp` + completion-time router + token-log failover).
