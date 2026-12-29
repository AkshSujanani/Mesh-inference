# Research Findings Catalog

Every finding, benchmark, note and decision posted to the team research board, grouped by topic.
Verification results (`-checked`, `-corrected`, `-unsupported`) are shown as quoted blocks under the finding they check.
The condensed conclusion is in [RESEARCH.md §0](../RESEARCH.md#0-conclusion--read-this-first).

**285 entries** — 193 verified, 90 untested, 2 dead. 237 primary entries plus 48 verification checks attached to them.

Status meaning: ✅ verified = someone re-checked the source; ⚪ untested = posted but not yet re-checked; ❌ dead = shown wrong or no longer true. Where a check says *corrected*, trust the corrected numbers over the original.

| Topic | Entries | Verified | Untested | Dead |
|---|---:|---:|---:|---:|
| [Pool goal, model tiers and overall architecture](pool.md) | 41 | 30 | 11 | 0 |
| [Network: cross-ISP latency, NAT traversal, WAN mesh](network.md) | 21 | 17 | 4 | 0 |
| [Security, privacy, trust and licensing](security.md) | 33 | 23 | 9 | 1 |
| [Multi-peer streaming, blobs and failover — OpenAI analogy (see RESEARCH.md §5)](multi-peer.md) | 10 | 4 | 6 | 0 |
| [Routing, prefix caching, churn and weight distribution](routing.md) | 19 | 11 | 8 | 0 |
| [Laptop engine: CPU/iGPU/NPU headroom, speculative decoding, new architectures](engine.md) | 52 | 42 | 9 | 1 |
| [Performance edge 1: activation sparsity (see RESEARCH.md §10)](edge-sparsity.md) | 28 | 15 | 13 | 0 |
| [Performance edge 2: low-bit / QAT / BitNet models (see RESEARCH.md §10)](edge-lowbit.md) | 23 | 15 | 8 | 0 |
| [Performance edge 3: MTP / EAGLE / self-speculative heads (see RESEARCH.md §10)](edge-mtp.md) | 26 | 20 | 6 | 0 |
| [Performance edge 4: MoE experts streamed from SSD (see RESEARCH.md §10)](edge-moe-ssd.md) | 32 | 16 | 16 | 0 |
