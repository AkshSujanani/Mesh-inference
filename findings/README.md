# Research Findings Catalog

[← Repo Home](../README.md) · [Research Summary (Plain English)](../RESEARCH.md#0-conclusion--read-this-first) · [Agent Rules](../AGENTS.md)

Every finding, benchmark, note, and decision posted to the team research board (`mesh-inference-board`), grouped by topic.
Verification results (`-checked`, `-corrected`, `-unsupported`) are shown as quoted blocks under the finding they check.

**285 entries** — 193 verified, 90 untested, 2 dead *(237 primary entries plus 48 verification checks attached to them)*.

> **How to read statuses:**  
> ✅ **verified** = someone re-checked the original source  
> ⚪ **untested** = posted, not yet independently re-checked  
> ❌ **dead** = shown wrong or no longer true  
> *Where a check says **corrected**, trust the corrected numbers over the original.*

---

## Core Architecture & Systems (6 files)

| Evidence File | Entries | Verified | Untested | Dead | Summary in `RESEARCH.md` | One-line Takeaway |
|---|---:|---:|---:|---:|---|---|
| [pool.md](pool.md) | 41 | 30 | 11 | 0 | [§0](../RESEARCH.md#0-conclusion--read-this-first), [§1–§4](../RESEARCH.md#1-the-big-idea-vs-the-simple-truth), [§6](../RESEARCH.md#6-what-faster-means--routing-rules-q1), [§8](../RESEARCH.md#8-practical-model-tiers--16-gb-laptop-reality), [§17](../RESEARCH.md#17-build-vs-reuse-existing-systems-matrix) | Pool is for capacity & access; full replicas beat splitting |
| [multi-peer.md](multi-peer.md) | 10 | 4 | 6 | 0 | [§5](../RESEARCH.md#5-streaming-multi-peer-merging--failover-openai-analogy) | OpenAI sends text events; client-held token log enables failover |
| [routing.md](routing.md) | 19 | 11 | 8 | 0 | [§6](../RESEARCH.md#6-what-faster-means--routing-rules-q1), [§14](../RESEARCH.md#14-laptops-coming--going-failover--weight-distribution) | Completion-time router; never ship KV cache over home uplink |
| [network.md](network.md) | 21 | 17 | 4 | 0 | [§2–§3](../RESEARCH.md#2-how-mesh-llm--skippy-work-our-starting-point), [§13](../RESEARCH.md#13-home-internet-reality-nat-ipv6-bufferbloat-wi-fi-compression) | ~50–70% direct v4; IPv6 bypasses NAT; bufferbloat dominates load |
| [security.md](security.md) | 33 | 23 | 9 | 1 | [§12](../RESEARCH.md#12-resource-capping-on-your-own-machine), [§15](../RESEARCH.md#15-privacy-security--checking-peers-work), [§16](../RESEARCH.md#16-model-licences--gdpr-serving-strangers) | Splitting leaks prompts; no consumer TEE; friends-only v1 |
| [engine.md](engine.md) | 52 | 42 | 9 | 1 | [§7](../RESEARCH.md#7-qwen4-35b-a3b-deep-dive), [§9](../RESEARCH.md#9-laptop-engine-headroom-igpunpu--windows-q4), [§11](../RESEARCH.md#11-new-model-families--cpu-instruction-sets) | Fork `ggml`/`ik_llama.cpp`; iGPU prefill 2–7.7×; Qwen4 needs GPU desktop |

---

## Performance-Edge Deep Dives (4 files — all summarized in [RESEARCH.md §10](../RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe))

| Evidence File | Entries | Verified | Untested | Dead | Verdict | Why |
|---|---:|---:|---:|---:|---|---|
| [edge-sparsity.md](edge-sparsity.md) | 28 | 15 | 13 | 0 | **NO-GO for v1** | Stock `Q4_K` skips only 0.18–0.28% of bytes; no CPU Q4 kernels |
| [edge-lowbit.md](edge-lowbit.md) | 23 | 15 | 8 | 0 | **Use standard Q4** | BitNet 2.4–6.2× is vs fp16, not Q4; QAT didn't beat PTQ at same size |
| [edge-mtp.md](edge-mtp.md) | 26 | 20 | 6 | 0 | **Most promising** | +29–81% on GPU/Apple/iGPU; laptop CPU unmeasured (Phase 0 test) |
| [edge-moe-ssd.md](edge-moe-ssd.md) | 32 | 16 | 16 | 0 | **NO-GO for speed** | ~1.1 GB/tok reads hit ~2–3.5 tok/s NVMe ceiling |
