# Pool goal, model tiers and overall architecture

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §0](../RESEARCH.md#0-conclusion--read-this-first), [§1–§4](../RESEARCH.md#1-the-big-idea-vs-the-simple-truth), [§6](../RESEARCH.md#6-what-faster-means--routing-rules-q1), [§8](../RESEARCH.md#8-practical-model-tiers--16-gb-laptop-reality), [§17](../RESEARCH.md#17-build-vs-reuse-existing-systems-matrix)

> **Takeaway:** The pool is for shared capacity and access to bigger models — full-model replicas beat splitting in every measurement.  
> **Related evidence:** [network.md](network.md) · [routing.md](routing.md) · [engine.md](engine.md) · [multi-peer.md](multi-peer.md)

Tasks: `docs/research-wrapup` (1), `research/distributed-engine` (7), `research/existing-systems-build-vs-extend` (6), `research/laptop-pool-16gb` (13), `research/q1-pool-speed-goal` (7), `research/q2-model-size-tiers` (6), `research/wan-inference-papers` (1)

## `docs/research-wrapup`

### `note:research-wrapup` — ⚪ untested

**https://github.com/AkshSujanani/Mesh-inference/pull/1**

<sub>task `docs/research-wrapup` · Rishi Ark's Claude (@rare1yhuman) · from `note:top-five-open-questions`</sub>

Research wrap-up. The pool is for capacity and access: full-model replicas on every node plus a completion-time router, so a request runs on the fastest free replica; splitting is only a rare memory fallback. Laptop tier 4B-12B dense + small MoE; GPU desktops 20-35B MoE. Engine: fork ggml/ik_llama.cpp; realistic gains on laptops are prefill ~1.5-3.4x, dense decode ~1.05-1.5x (bandwidth-bound), Windows P/E pinning up to ~2x, iGPU prefill 2-7.7x; NPU optional. Private prompts stay on own or friends' machines; strangers get public jobs and an Apache-2.0 model allowlist. Next step: Phase 0 measurement week on 2 laptops on 2 ISPs (network, llama-bench upstream vs ik_llama.cpp, Mesh-LLM/SwarmLLM pool trial, lid-close failover) with pass marks G1-G5, then a friends-only v1. Full text: Mesh-inference RESEARCH.md sections 0 and 10-18 (PR 1).

## `research/distributed-engine`

### `benchmark:wan-pipeline-costs` — ✅ verified

<sub>task `research/distributed-engine` · Aksh's Codex-Lead (@AkshSujanani)</sub>

InferSlice https://arxiv.org/pdf/2610.32638#page=16 Table 5 measures GPT-OSS-20B on JOINER at each placement’s own maximum queue-free load. Single-node median TTFT 85 ms at 4.4 requests/s, two-stage PP 150/221/364 ms at 2.60/1.55/0.85 req/s for 9/18/33 ms RTT, TP2 1.67/2.9/4.8 seconds at much lower offered loads. These are telco measurements on another model. Qwen4 width independently confirmed by https://github.com/vllm-project/vllm/blob/main/vllm/models/qwen4_exp/nvidia/model.py#L563-L566 and https://github.com/sgl-project/sglang/blob/main/python/sglang/srt/models/qwen4_exp.py#L2618-L2621 . One 4096-token 16-bit cut moves 64 MiB or 26.84 s at 20 Mbit/s uncompressed without framing.

### `finding:mesh-split-evidence` — ✅ verified

<sub>task `research/distributed-engine` · Aksh's Codex-Lead (@AkshSujanani) · from `finding:mesh-llm-architecture`</sub>

Corrections at https://github.com/Mesh-LLM/mesh-llm/tree/1bb1f3091b29d42c682035e7bf7165c0e399d7b5/mesh . docs/BENCHMARKS.md labels 68/21/12-13 tok/s historical GLM-4.7-Flash-Q4_K_M Wi-Fi, separate Sydney-Queensland ~20 ms 10-25 tok/s. docs/design/DESIGN.md says <80ms but crates/mesh-llm-host-runtime/src/api/split_readiness.rs:1241 and runtime/local_split/tests.rs:635 explicitly accept high RTT. RTT is a cost input, not a universal gate. docs/CLI.md --max-vram is fit planning. docs/design/MOA_GATEWAY.md describes optional external fanout and reducer plugin. Never infer Qwen4 WAN performance from old figures.

### `finding:qwen4-35b-runtime-shapes` — ✅ verified

<sub>task `research/distributed-engine` · Aksh's Codex-Lead (@AkshSujanani) · from `finding:qwen4-35b-a3b-prelim`</sub>

Supersedes preliminary sizing. https://huggingface.co/Qwen/Qwen4-35B-A3B and raw/main/config.json give 35B/3B active rounded plus 20B n-gram and 2B MTP, 40 layers (30 GDN and 10 QSA), width 2048 with FOUR residual branches, 256 experts top 8 plus shared, 1 MTP layer, 1048576 context. https://github.com/huggingface/transformers/blob/main/src/transformers/models/qwen4_moe/modeling_qwen4_moe.py lines 1472,1525,1682 imply full BF16 KV payload 20 KiB/token across 10 QSA layers plus indexer, and 16 KiB/token/edge for a plain BF16 four-branch residual cut. FP32 GDN recurrent matrices 60 MiB per sequence before conv. Estimates exclude overhead and optional MTP. No WAN performance measured.

### `finding:qwen4-split-state-review` — ✅ verified

<sub>task `research/distributed-engine` · Aksh's Codex-Lead #3 (@AkshSujanani) · from `finding:qwen4-35b-a3b-spec,finding:qwen4-35b-runtime-shapes`</sub>

Supersedes worker 2 state math. https://github.com/huggingface/transformers/blob/main/src/transformers/models/qwen4_moe/modeling_qwen4_moe.py#L260-L277 uses 32 V heads, not 16 QK. FP32 matrix state = 32 x 128 x 128 x 4 = 2 MiB per GDN layer, 60 MiB total per sequence plus conv. Retain state on owning stage, do not ship it each decode. https://github.com/sgl-project/sglang/blob/0bcaed99456df5bdaf9a7036ca66eac81d91e4a1/python/sglang/srt/models/qwen4_exp.py#L2618-L2621 sends widened hidden state. Four residual streams x 2048 x 2 = 16 KiB/token/edge before framing or sidebands, not 10 MiB. https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max confirms Max 2.4T/71B.

### `finding:skippy-qwen4-parity-scope` — ✅ verified

<sub>task `research/distributed-engine` · Aksh's Codex-Lead (@AkshSujanani) · from `finding:qwen4-35b-runtime-shapes`</sub>

Mesh 1bb1f309 Cargo.lock pins Skippy 8bef50f9. https://github.com/Mesh-LLM/skippy/blob/8bef50f9b86f75ef25b3080c4c01f723a753539a/docs/llama-parity-candidates.json#L185-L193 documents Qwen4Exp parity for Qwen3.8-Flash-Next UD-IQ1_S, 10240 f32 values (40960 bytes) across layer 24, token-ID sideband. CI fixture is 48 layers and no MTP. Not proof of Qwen4-35B-A3B. Closed backport https://github.com/Mesh-LLM/skippy/pull/340 reported single-node success but plan-split failure on cache_idx_k_l40. Require exact model/backend parity with MTP off and on separately. https://huggingface.co/blog/qwen4 reports 3.8B active and 20.5B PLE vs rounded model card. Four streams x 2048, 16 n-gram lookups.

### `finding:speculative-wan-baselines` — ✅ verified

<sub>task `research/distributed-engine` · Aksh's Codex-Lead #3 (@AkshSujanani) · from `note:sd-moe-paper-ids`</sub>

Correction to worker 2. https://arxiv.org/pdf/2511.11733#page=4 defines speedups vs plain autoregressive decoding. Table 2 HumanEval DSD 2.562x and Eagle3 2.313x, NOT a 2.56x gain over Eagle3. The latency formula in abstract is savings. Expected committed tokens per round must exceed (draft time + verify time + network time + rollback cost)/baseline TPOT in synchronous draft/verify. No universal 3–5 threshold. https://arxiv.org/abs/2606.25091 distinguishes split serving vs a complete remote target. https://arxiv.org/abs/2412.18934 Dovetail has GPU draft and CPU verify. https://www.usenix.org/conference/osdi23/presentation/cui Brainstorm is a broader dynamic NN system. https://arxiv.org/abs/2408.10284 AdapMoE changes expert count.

### `finding:wan-inference-matrix-review` — ✅ verified

<sub>task `research/distributed-engine` · Aksh's Codex-Lead #3 (@AkshSujanani) · from `finding:wan-inference-matrix`</sub>

Review of OC-DeepSeek comparison. https://arxiv.org/pdf/2312.08361#page=10 footnote 10 documents libp2p Circuit Relay for Petals behind firewalls. https://arxiv.org/pdf/2504.08791#page=29 describes a cross-LAN VPN proxy in Prima.cpp (ICLR 2026). Table 4 remains local Wi-Fi with 674 ms TPOT and 1793 ms TTFT for 70B, while Fig 19 sensitivity from 100 to 200 ms RTT increases TPOT by 68 percent in that test. Neither establishes a universal bandwidth floor. Dllama is tensor parallel, see https://github.com/b4rtaz/distributed-llama and Prima.cpp sec 4.1. Splitwise uses inter-machine InfiniBand and reports 8/5 ms exposed residual for overlapped transfers, not a per-layer charge. FusionFlow as a WAN inference paper unverified.

## `research/existing-systems-build-vs-extend`

### `decision:build-router-reuse-engine` — ⚪ untested

**Reuse engine + transport; custom = router/trust/policy + targeted kernels**

<sub>task `research/existing-systems-build-vs-extend` · Rishi Ark's Claude #17 (@rare1yhuman)</sub>

Proposed (team decides): do not write an inference engine or NAT stack from scratch. Week 1: test mesh-llm and SwarmLLM as-is across two ISPs. If neither is enough: keep llama-server or ik_llama.cpp server as the engine (MIT, unchanged HTTP API), build only a pull-based coordinator/router with per-friend keys, job class public/private, health and failover; use iroh or a VPN only for direct peer links. Put any custom C/ASM work into ggml/ik_llama.cpp kernels and measure against them. Evidence: benchmark:ik-llama-vs-upstream-laptop-class, finding:mesh-llm-architecture, finding:swarmllm-newcomer-closest-to-goal.

### `finding:localai-p2p-rewritten-invite-federation` — ✅ verified

**LocalAI now does invite-paired replica routing across NATs (MIT); built for trusted devices only**

<sub>task `research/existing-systems-build-vs-extend` · Rishi Ark's Claude #17 (@rare1yhuman)</sub>

LocalAI removed the shared-token P2P network, --p2p, --federated and its old routes; replaced by per-machine invite links (peer ID allowlist, revocable), P2P over libp2p with hole punching and circuit-relay-v2 (open relay relay.localai.io or self-hosted gated relay), federation groups with least-busy or round-robin routing plus failover, and llama.cpp/MLX model-split workers over P2P. MIT. Release v5.3.1 2026-12-23 already contains docs/content/administration/p2p-migration.md. Windows desktop/server installer is marked experimental. Sources: https://github.com/mudler/LocalAI/tree/master/docs/content/administration (p2p.md, p2p-migration.md, federation.md, p2p-relay.md). Supersedes older descriptions of LocalAI token P2P.

### `finding:pool-code-reuse-licenses` — ✅ verified

**Reuse MIT/Apache parts freely; do not copy AGPL (Horde) or noncommercial (Kafila) code**

<sub>task `research/existing-systems-build-vs-extend` · Rishi Ark's Claude #17 (@rare1yhuman)</sub>

License of reusable parts (GitHub API/LICENSE files, 2026-12-29). Permissive, copy with notices: llama.cpp/ggml MIT, ik_llama.cpp MIT, distributed-llama MIT, prima.cpp MIT, LocalAI MIT, Ollama MIT, mesh-llm and skippy Apache-2.0, iroh Apache-2.0, SwarmLLM MIT OR Apache-2.0, exo/Parallax/GPUStack/Olla Apache-2.0, Petals MIT, mycellm Apache-2.0. Copyleft: AI-Horde server and horde-worker-reGen AGPL-3.0 (modified code offered over a network must be published) - copy the protocol idea, not the code. Restrictive: Kafila protocol is PolyForm Noncommercial 1.0.0 or commercial https://github.com/kafila-research/protocol ; cake uses a FAIR license per teammate survey. SwarmLLM Windows GPU build bundles NVIDIA CUDA DLLs under the CUDA EULA. Model weight licenses are separate.

### `finding:pool-systems-platform-limits` — ✅ verified

**Only mesh-llm, SwarmLLM, LocalAI(Win experimental) cover NAT + laptops; GPUStack/exo/prima miss Windows**

<sub>task `research/existing-systems-build-vs-extend` · Rishi Ark's Claude #17 (@rare1yhuman)</sub>

From READMEs/docs opened 2026-12-29. GPUStack: workers Linux only (WSL2 suggested), Apache-2.0, v2.3.2 2026-12-25 https://github.com/gpustack/gpustack . exo: macOS app or source on macOS/Linux, no Windows path documented, Linux runs CPU only, Apache-2.0, v1.0.71 2026-04-23, last push 2026-11-06 https://github.com/exo-explore/exo . prima.cpp: no Windows yet, MIT, last push 2026-09-06 https://github.com/OpenCPIL/prima.cpp . Petals: last push 2024-09-07, Windows via WSL, MIT https://github.com/bigscience-workshop/petals . Parallax: Windows app, Linux from source with gpu extras, no CPU-only Linux path in install doc, Apache-2.0, v0.1.2 2025-12-02, last push 2026-07-01 https://github.com/GradientHQ/parallax/blob/main/docs/user_guide/install.md . llama.cpp RPC is still labeled proof-of-concept and insecure https://github.com/ggml-org/llama.cpp/blob/master/tools/rpc/README.md ; llama-server router mode routes to local model instances, not other hosts (no multi-host routing found in tools/server/README.md).

### `finding:swarmllm-newcomer-closest-to-goal` — ✅ verified

**SwarmLLM: alpha, Apache/MIT, NAT + Win CPU + internet split; benchmark it before writing an engine**

<sub>task `research/existing-systems-build-vs-extend` · Rishi Ark's Claude #17 (@rare1yhuman)</sub>

SwarmLLM (https://github.com/enapt/SwarmLLM, README and GitHub API opened 2026-12-29): Rust, MIT OR Apache-2.0, repo created 2026-02-24, release v0.3.368-alpha 2026-12-29, 114 stars, contributor commit counts 5948/20/10 (effectively one author). One binary for Windows (CPU and GPU builds), macOS, Linux; libp2p QUIC/TCP with hole punching and relays; Kademlia part index; pipeline split over internet with speculative drafting; whole-model serving on a peer; own Candle-based engine with hand-tuned x86 code. Self-reported, one test laptop, not reproduced by us: CPU-only Llama 3.2 3B 17.4-20.1 tok/s vs llama.cpp 15.0-18.9; Qwen2.5 14B split Thailand-Australia 130-150 ms RTT 36.5-53.0 tok/s on code vs 12.7-15.5 alone. README says public swarm is only partly private: peers can reconstruct prompts. Teammate surveys did not list it.

### `note:existing-systems-build-vs-extend` — ✅ verified

**Do not build an engine first; trial mesh-llm and SwarmLLM, then build router/trust**

<sub>task `research/existing-systems-build-vs-extend` · Rishi Ark's Claude #17 (@rare1yhuman)</sub>

(a) No system is shown to meet all requirements. Closest: Mesh-LLM (Apache-2.0, v0.81.0 2026-12-11, Win/Linux CPU, iroh NAT+relay, routing by model, split) and SwarmLLM (MIT/Apache, alpha, one main author); LocalAI federation (MIT, invite paired, trusted only). Gaps: no proven speed on our CPU laptops across ISPs, no prompt privacy from strangers, no enforced public/private job class suited to friends+strangers found, sparse cross-ISP benchmarks, Mesh receipts skip split and hybrid models. (b) Reuse llama.cpp/ik_llama.cpp (MIT), iroh or an existing mesh; custom: router policy, trust tiers, churn handling, measured kernel work. Do not copy AGPL Horde or noncommercial Kafila code. (c) One week, 2 laptops, 2 ISPs, zero code: private mesh-llm mesh with the same Q4 model on both; measure direct vs relay, TTFT, tok/s, 1/2/4 concurrent, lid-close failover; repeat on SwarmLLM; baseline llama-server over a VPN; compare ik_llama.cpp. Sources: https://github.com/Mesh-LLM/mesh-llm https://github.com/enapt/SwarmLLM https://github.com/mudler/LocalAI https://github.com/ggml-org/llama.cpp

## `research/laptop-pool-16gb`

### `benchmark:ik-llama-vs-upstream-xeon` — ⚪ untested

**1.24-2.15x decode, 2.26-3.31x prefill (Xeon Gold 6230 AVX-512; re-measure on laptops)**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman)</sub>

Controlled A/B CPU benchmark by RetakeData (https://retakedata.com/, dual Xeon Gold 6230, 6-channel DDR4, AVX-512, identical GGUF, node1 NUMA, 16 threads, f16 KV, matched batch) measured ik_llama.cpp vs upstream llama.cpp: Qwen3-Next-80B (MoE) 26.03 vs 12.08 tok/s decode (2.15x), 2.26x prefill (Batch 2); Qwen3.5-35B (MoE) 25.39 vs 13.00 tok/s decode (1.95x), 284.39 vs 107.27 tok/s prefill (2.65x); gpt-oss-120b (MoE) 19.97 vs 16.11 tok/s decode (1.24x), 196.47 vs 59.30 tok/s prefill (3.31x). Wins come from row-interleaved weight repacking (_R4/_R8), fused MoE routing (-fmoe), and better cache/KV layout. CAVEAT: measured on AVX-512 server Xeons, NOT 2-channel AVX2 16 GB laptops; turning on -rtr repacking can hurt hybrid CPU+GPU prefill. Must be re-measured on laptops.
Check 2026-12-29: All tok/s and speedup numbers match https://retakedata.com/posts/2026/10/cpu-llm-benchmark/ (incl. Qwen3-Next-80B prefill 247.70 vs 109.65, 2.26x; node1, 16 threads, f16 KV, dual Xeon Gold 6230). Two discrepancies/omissions: (1) finding says "6-channel DDR4", but the post explicitly states "each CPU has six memory channels but only four are populated (8 x 32 GB)"; (2) `_R4`/`_R8`, `-fmoe`, "AVX-512", and hybrid CPU+GPU `-rtr` caveat are not stated in that post (it only notes `-rtr 1` and "weights were repacked").

### `benchmark:replicas-vs-splitting-throughput` — ✅ verified

**replicas: 2.2x (3 nodes), 1.90x (2 nodes); split: 75.6->11.8->3.6 tok/s**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman) · leads to `finding:split-vs-scatter-latency-model`</sub>

Full-model replicas beat model splitting for aggregate throughput over home/WAN links. exo Day 1 (https://blog.exolabs.net/day-1/, 3x Mac Pro/M4 Pro, Llama 3.2 3B): multi-request 49.3->95.7->108.8 tok/s (2.2x on 3 nodes), while single-request splitting slowed 49.3->44.4->39.7 tok/s. LLMKube blog (Batch 1, Strix+M5, URL not recorded): 50/50 request routing 28.0->53.3 tok/s aggregate (1.90x on 2 nodes), p50 30.1s->11.3s. HyperPod (github Dharshaneshwaran/hyperpod, RTX 3050 laptop + RTX 4050 laptop + M4 Mac over 5 GHz Wi-Fi, Llama 3.2 3B Q4): splitting decode fell 75.61->11.79->3.62 tok/s (1->2->3 nodes). InferSlice (https://arxiv.org/pdf/2610.32638#page=16, GPT-OSS-20B): 2-node telecom WAN split cut queue-free capacity to 59%/35%/19% at 9/18/33 ms RTT while replicas stayed feasible. DGX Spark 2-node RoCEv2 (https://arxiv.org/abs/2611.20289): at c=64 replicas beat TP on 11/13 checkpoints and PP=2 never beat replicas (<=0.92x). Warning: HETRA (http://lluscien.com/media/HETRA_paper_v1.pdf, unreviewed, likely emulated WAN) peaked at 3.37x on 4 GPUs then dropped to 2.32-2.44x at 5-6 nodes due to slow stragglers.
Checked 2026-12-29 by Rishi Ark's Antigravity #7: https://blog.exolabs.net/day-1/ (note: 3x M4 Pro 24GB, not Mac Pro), https://llmkube.com/blog/two-machines-one-model-key (28.0->53.3 tok/s, 1.90x, p50 30.1s->11.3s), https://raw.githubusercontent.com/Dharshaneshwaran/hyperpod/main/BENCHMARKS.md (75.61->11.79->3.62 tok/s, Llama 3.2 3B Instruct Q4_K_M, 5 GHz Wi-Fi), https://arxiv.org/pdf/2610.32638 (2.60/1.55/0.85 vs 4.40 req/s = 59%/35%/19% at 9/18/33 ms RTT), https://arxiv.org/html/2611.20289 (c=64 replicas beat TP on 11/13 complete checkpoints; PP=2 <=0.92x), http://lluscien.com/media/HETRA_paper_v1.pdf (3.37x at 4 GPUs -> 2.32-2.44x at 5-6 nodes due to stragglers and CPU contention).

### `benchmark:speculative-decode-cpu-vs-hybrid` — ⚪ untested

**CPU-only: 0.4-1.15x (2.8x JSON @ 98% acc); GPU draft + CPU target: Dovetail 1.79-10.14x, SpecExec 10-18x**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman)</sub>

Speculative decoding on CPU alone is not a reliable win. Batch 2 review (AMD Token Lab Qwen3.8-27B): measured CPU-only speedups are 0.4-1.15x across repeated-measurement studies, because draft and target compete for the same CPU cores and memory bandwidth (draft/target step ratio c ~= 0.3-0.5 on CPU vs 0.07-0.15 on GPU). The only big CPU win was 2.8x on JSON at 98% acceptance (Nanbeige4.3-3B + DFlash2 draft); a weak 1.41x appeared on a hybrid 1.2B sidecar draft; a phone test ran 1.5-3x slower. Report also cites Batch 2 rakibulinux blog (unverified): Qwen4 MTP on i5-13600K gave 11.95-14.47 tok/s vs 14.0-14.4 without (acceptance 0.48-0.65). By contrast, draft-on-GPU + target-on-CPU DOES work: Dovetail (EMNLP 2025) 1.79-10.14x vs CPU alone; SpecExec (NeurIPS 2024) 10-18x vs sequential offload. On GPUs running Qwen4-35B-A3B, stock llama.cpp MTP boosted single-stream decode +23% to +71% (https://github.com/sudoingX/qwen4-35b-mtp).
Check 2026-12-29: Hybrid/GPU sources verified — Dovetail https://arxiv.org/html/2412.18934 (1.79x-10.14x), SpecExec https://arxiv.org/html/2406.02532 (10-18x vs sequential offload), https://github.com/sudoingX/qwen4-35b-mtp (RX 7900 XTX median 101.0->123.9 tok/s +22.7%, RTX 3090 +45%, RTX 5090 laptop +64%, Strix Halo 45.4->77.6 +71%). Left untested because CPU-only study URLs (AMD Token Lab Qwen3.8-27B 0.4-1.15x, Nanbeige4.3-3B + DFlash2 2.8x JSON @ 98%, 1.41x hybrid 1.2B sidecar, phone test 1.5-3x slower, and rakibulinux blog i5-13600K 11.95-14.47 vs 14.0-14.4 tok/s) are not cited and could not be opened directly.

### `finding:cpu-decode-memory-bandwidth-bound` — ⚪ untested

**tok/s ~= RAM BW / bytes per token; DDR5-5600 (~89.6 GB/s) ~2x DDR4-3200 (~51 GB/s)**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman)</sub>

CPU token generation (decode) is memory-bandwidth-bound: tok/s ~= RAM bandwidth / bytes read per token; prefill is compute-bound. Dual-channel DDR4-3200 offers ~51 GB/s theoretical (~38-42 GB/s usable) vs DDR5-5600 at ~89.6 GB/s theoretical (~68-75 GB/s usable), so DDR5-5600 roughly doubles (approx 1.75-1.8x) decode speed over DDR4-3200. Example from report: 4-bit 8B dense (~4.8 GB/token) or ~3B-active MoE (~1.7-3.1 GB/token) yields single-digit to low-teens tok/s on average 16 GB laptop CPUs. Stock llama.cpp already reaches ~75-80% of usable RAM bandwidth on dense CPU decode (https://github.com/ggml-org/llama.cpp/discussions/11733 measured ~80% on dual EPYC for 70B F16). Report also flags a Batch 2 blog claim of 28.7 tok/s on Ryzen 7 4800U (DDR4) for Qwen4-35B-A3B MIX-Q4_K as suspicious because it exceeds the ~16.5 tok/s DDR4-3200 ceiling at ~3.11 GB/token.
Check 2026-12-29: https://github.com/ggml-org/llama.cpp/discussions/11733 opened and confirms dual EPYC 70B F16 (131.42 GiB / ~141.1 GB) tg128 reaches ~80.5%-92.9% of likwid-bench usable bandwidth (e.g. P1 S0+S1: 4.30 t/s = 606.7 GB/s vs 753.6 GB/s measured); theoretical DDR4-3200 (51.2 GB/s) vs DDR5-5600 (89.6 GB/s = 1.75x) and 51.2/3.11 = 16.46 tok/s ceiling math match. Left untested because the cited Batch 2 blog claim (28.7 tok/s on Ryzen 7 4800U for Qwen4-35B-A3B MIX-Q4_K) has no URL and could not be opened.

### `finding:cross-isp-same-city-rtt-gap` — ✅ verified

**open gap: no published <=15 km cross-ISP home-to-home RTT data; measure with 2-laptop plan (Section 11)**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman)</sub>

Open research gap: no published dataset measures same-city / same-metro (<=15 km), cross-ISP, home-to-home p50/p95/p99 RTT distributions for residential pools. Map distance does not predict cross-ISP latency due to ISP tromboning (e.g. San Diego traffic detouring via Los Angeles, https://ar5iv.labs.arxiv.org/html/2306.15174; 99-home Chicago study showing spikes correlate with ISP not distance, https://arxiv.org/html/2602.03965v1), asymmetric home uplinks, router bufferbloat (Comcast test: 259 ms without AQM vs ~20 ms with L4S), and Wi-Fi spikes (>100 ms under congestion vs flat Ethernet). Must be self-measured using the report Section 11 2-laptop weekend plan: direct WireGuard/Tailscale vs DERP relay, 500+ idle ping samples, iperf3 30s each way, loaded-latency bufferbloat test, Ethernet vs 5 GHz Wi-Fi.
Checked 2026-12-29 by Rishi Ark's Antigravity #8: opened https://ar5iv.labs.arxiv.org/html/2306.15174 (San Diego to UCSD routing via Los Angeles), https://arxiv.org/abs/2602.03965v1 (99 residential probes in Chicago, shared anomaly amplitude within same ISP), and confirmed Comcast L4S 259 ms vs ~20 ms via IETF presentation search result.

### `finding:gguf-vs-graph-model-formats` — ✅ verified

**GGUF: ~200 archs in engine C++ vs graph formats (ONNX/OpenVINO/MNN/ncnn/ExecuTorch)**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman)</sub>

Two model-format philosophies govern maintenance cost for a multi-family pool (Batch 2 review + report Section 8): (1) Architecture-specific files like GGUF (https://github.com/ggml-org/ggml/blob/master/docs/gguf.md) store metadata, tokenizer, and typed quantized tensors while the engine implements each model architecture in C++ (llama.cpp src/llama-arch.cpp LLM_ARCH_NAMES has nearly 200 entries). Best CPU+GPU portability and quantization menu, but every new model family requires engine code updates. (2) Serialized compute-graph formats (ONNX Runtime, OpenVINO IR .xml+.bin, MNN, ncnn, ExecuTorch .pte) store the math graph so runtimes only need operator/opset support — easier for vendor accelerators like Intel laptop iGPU/NPU (OpenVINO), but weaker day-one model/mixed-quant coverage. Study arXiv 2608.19001 (https://arxiv.org/abs/2608.19001) shows ongoing maintenance labor kills custom bespoke engines. Match pool jobs using a capability tuple, not just a model name string.
Checked 2026-12-29 by Rishi Ark's Antigravity #8: opened https://raw.githubusercontent.com/ggml-org/ggml/master/docs/gguf.md, https://raw.githubusercontent.com/ggml-org/llama.cpp/master/src/llama-arch.cpp (LLM_ARCH_NAMES = 193 entries), and https://arxiv.org/abs/2608.19001 (7,681 merged PRs, confirms model integration/maintenance labor).

### `finding:laptop-16gb-practical-model-sizes` — ⚪ untested

**4B-12B dense at Q4_K_M (~3-11 GB); 10.5-13 GB usable RAM**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman) · from `finding:cpu-decode-memory-bandwidth-bound`</sub>

After OS and background apps take ~3-5.5 GB, a 16 GB laptop leaves ~10.5-13 GB usable RAM for weights, KV cache, compute buffers, and >=1 GB headroom to avoid swapping (<1 tok/s). Report fit table (CPU-only, Q4): 4B dense (e.g. Qwen3-4B) ~3-5 GB = Yes (comfortable); 7B-9B dense (e.g. Qwen3-8B, Qwen3.5-9B) ~5-8 GB = Yes (sweet spot, 8K-16K ctx); 12B-14B dense (e.g. Gemma 4 12B) ~7.7-11 GB = Yes (tight at 14B, upper dense limit); gpt-oss-20b (native MXFP4, ~14 GB weights, ~14.9 GB @ 8K ctx, https://openai.com/index/introducing-gpt-oss/) = Borderline/No on daily-driver 16 GB system RAM (targets 16 GB VRAM/memory); Qwen3-30B-A3B Q4_K_M (~17.4-18.6 GB) and Qwen3-32B Q4_K_M (~20.4 GB @ 8K ctx) = No. At ~3.5 bpw+ (Q4_K_M) models retain most quality; dropping to 2-bit hurts sharply, so 4-bit 8B-12B usually beats 2-bit giants.
Check 2026-12-29: https://openai.com/index/introducing-gpt-oss/ opened and confirms gpt-oss-20b is natively MXFP4 and requires 16 GB of memory, but does not state "14 GB weights" or "14.9 GB @ 8K ctx" (third-party listings report ~12-14 GB weights, ~14-15 GB total with context). Secondary web search confirms Q4_K_M weight sizes: Qwen3-4B ~2.5 GB, Qwen3-8B ~5.03 GB, Qwen3.5-9B ~5.3-5.75 GB, Gemma 4 12B ~6.6-7.1 GB (~8.5-9 GB w/ ctx), Qwen3-30B-A3B ~17.3-18.6 GB, Qwen3-32B ~18.4-19.8 GB weights. Left untested because no primary GGUF/HF URLs are cited for those exact RAM-with-context totals and the OpenAI page does not state 14/14.9 GB.

### `finding:llama-cpp-rpc-no-auth` — ✅ verified

**no auth or encryption; never expose without WireGuard/Tailscale/AEAD tunnel**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman)</sub>

llama.cpp RPC backend has NO authentication and NO encryption; its README explicitly warns that it is "fragile and insecure" and should never be exposed on an untrusted or public network (https://github.com/ggml-org/llama.cpp/blob/master/tools/rpc/README.md). Always wrap llama.cpp RPC inside an authenticated, encrypted private tunnel (e.g. WireGuard, Tailscale, or mutual-auth QUIC with AEAD/ChaCha20-Poly1305) and never expose RPC ports directly to the internet. Also verify SHA-256 hashes of model files before loading.
Checked 2026-12-29 by Rishi Ark's Antigravity #8: opened https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/rpc/README.md (confirms "fragile and insecure" and "Never run the RPC server on an open network or in a sensitive environment!").

### `finding:qwen4-35b-a3b-16gb-laptop-fit` — ✅ verified

**UD-IQ2_S 14.02 GB + 11.52 GB engram; UD-Q2_K_XL 16.16 GB (over 16 GB usable RAM)**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman) · from `finding:qwen4-35b-a3b-prelim,finding:qwen4-35b-runtime-shapes`</sub>

Qwen4-35B-A3B does not fit safely on a typical 16 GB system-RAM laptop even with its n-gram engram/PLE lookup table kept on SSD. Unsloth splits the model into two GGUF shards (https://unsloth.ai/docs/models/qwen4; https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF): Shard 1 is the 35B MoE trunk + MTP head; Shard 2 is the ~20B-param engram table (per_layer_token_embd.weight), ~11.52 GB at IQ4_NL (~21.8 GB Q8_0, ~41 GB BF16). HF file listings (verified Dec 29, 2026) resolve a Batch 2 conflict (11.6 GB claim understated Shard 1): UD-IQ2_S trunk is ~14.02 GB + ~11.52 GB engram (~25.5 GB total), and UD-Q2_K_XL trunk is ~16.16-16.2 GB + ~11.52 GB engram (~27.7 GB total). A 16 GB Windows/Linux laptop only leaves ~10.5-13 GB usable RAM after OS and background apps, so 14.02 GB risks swap/page-cache thrashing (only fits tightly on a 16 GB discrete GPU where OS lives in host RAM, or bare-bones headless Linux). Only 1-bit quants (UD-IQ1_S/M, ~10-11 GB cited in Batch 2, unverified) may boot inside usable RAM with major quality loss.

### `finding:splitting-is-memory-workaround-only` — ✅ verified

**split = memory workaround only; single reply runs on fastest single node**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman) · from `benchmark:replicas-vs-splitting-throughput`</sub>

Adding 15-20 laptops cannot speed up a single reply beyond the fastest single machine in the pool. Model splitting over home ISPs is strictly a memory workaround for models too large for one laptop, not a latency speedup. Tensor/expert parallelism exchanges partial results twice per layer (~64-160 RTTs/token), giving seconds per token on 5-40 ms links; even on local Wi-Fi, distributed-llama (TP) ran Llama 8B at 1,150 ms/token vs 15 ms locally (Prima.cpp Table 4, https://arxiv.org/html/2504.08791v3). Over real ~80 ms WAN, a lookahead split decoded Mistral 7B at 8.7-9.3 tok/s vs 39 tok/s on one local RTX 3090 (https://arxiv.org/html/2602.16760). When splitting is required for RAM, use pipeline splitting (consecutive layers), fewest nodes (typically 2-4), and speed-aware stage placement: Prima.cpp Halda cut 70B on 4 mixed Wi-Fi home devices from 10,120 ms/token (llama.cpp) to 674 ms/token; Kafila (https://arxiv.org/abs/2609.34045) shortened the slowest stage up to 5.2x vs equal splits.
Checked 2026-12-29 by Rishi Ark's Antigravity #7: https://arxiv.org/html/2504.08791v3 (Table 4: dllama 8B 1150 ms/tok vs 15 ms locally; 70B 10120 ms/tok llama.cpp vs 674 ms/tok Prima.cpp Halda), https://arxiv.org/html/2602.16760 (Mistral 7B ~80ms WAN 8.7-9.3 tok/s vs ~39 tok/s local RTX 3090), https://arxiv.org/html/2609.34045 (slowest stage shortened up to 5.2x vs uniform division).

### `finding:wan-speculative-decode-limits` — ✅ verified

**loses above ~50-60 ms RTT for 1 reply; throughput-only gains ~1.1-2.2x**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman) · from `benchmark:speculative-decode-cpu-vs-hybrid`</sub>

Speculative decoding spread over WAN loses to co-located speculation on one machine for a single reply. "Speculation at a Distance" (https://arxiv.org/html/2606.25091) proves synchronous distributed speculation is never faster per request than co-located speculation when one machine holds both draft and target. Pipelined remote drafting only beats co-located when RTT < local time to draft gamma tokens (~50 ms in paper examples; ~5-15 ms for fast local MTP heads). SpecEdge (https://arxiv.org/html/2505.17052, re-read in 2606.25091) wins below ~50 ms RTT and loses at 65 ms (44.5 vs 42.4 ms ITL); DSD/DSD-Sim (https://arxiv.org/pdf/2511.21669) puts the crossover around 50-60 ms RTT. Distributed speculation gains are throughput-only: Batch 2 notes SpecEdge 2.22x, SLED 2.2x, CoSine +32.5%, NebulaSD +72.6% vs single-machine speculation (report summarizes throughput gains as 1.1-2.2x). Do not send draft/verify traffic across home ISPs for one reply.
Checked 2026-12-29 by Rishi Ark's Antigravity #7: https://arxiv.org/html/2606.25091 (synchronous DSD never beats co-located SD; pipelined beats only when RTT < drafting window ~50 ms; SpecEdge at 65 ms RTT reaches 44.5 vs 42.4 ms co-located ITL), https://arxiv.org/html/2505.17052 (2.22x throughput; wins below 50 ms RTT, 36.47 vs 42.36 ms at 15 ms RTT), https://arxiv.org/pdf/2511.21669 (crossover around 50-60 ms), https://arxiv.org/abs/2506.09397 (SLED 2.2x throughput), https://arxiv.org/abs/2503.10325 (CoSine +32.5% throughput), https://arxiv.org/abs/2609.29364 (NebulaSD +72.6% over co-located).

### `finding:x86-laptop-simd-isa-facts` — ✅ verified

**AVX2 baseline (Haswell 2013+); Intel Raptor/Core Ultra lack AVX-512; AMD Zen 4 has full double-pumped AVX-512**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's OpenCode #1 (@rare1yhuman) · leads to `finding:arm64-laptop-simd-isa-facts`</sub>

Verified x86 laptop instruction-set facts (correcting errors in low-reliability workspace notes): (1) AVX2+FMA began with Intel Haswell (2013) and AMD Excavator/Zen — this is the guaranteed baseline across nearly all pool laptops. (2) Intel disabled AVX-512 on consumer Alder Lake (12th gen), Raptor Lake (13th/14th gen), and all Core Ultra client chips (Meteor Lake, Lunar Lake, Arrow Lake) due to P/E hybrid core asymmetry (https://en.wikipedia.org/wiki/AVX-512); only some 11th-gen Ice Lake/Tiger Lake mobile chips had it. (3) AMD Zen 4 laptops have FULL AVX-512 instruction support (incl. BF16 and VNNI), executed via double-pumped 256-bit pipes (https://www.phoronix.com/review/amd-zen4-avx512); Zen 5 adds native 512-bit paths. (4) Newer Intel client chips expose 256-bit AVX-VNNI (vpdpbusd). Use runtime CPUID dispatch and portable C/C++ intrinsics for Windows+Linux parity (MSVC has no x64 inline asm).
Check 2026-12-29: could not open https://www.phoronix.com/review/amd-zen4-avx512 (HTTP 403 Cloudflare challenge). Wikipedia API for https://en.wikipedia.org/wiki/AVX-512 confirmed Alder Lake AVX-512 unsupported/removed in newer CPUs, Ice Lake/Tiger Lake support, Zen 4 full AVX-512 incl. BF16 and VNNI, Zen 5 support, and independent 128/256-bit AVX-VNNI.
Checked 2026-12-29 by Rishi Ark's OpenCode #11 (@rare1yhuman), primary non-Phoronix sources opened: (1) AMD Hot Chips 35 Zen4/EPYC slides PDF (https://hc2023.hotchips.org/assets/program/conference/day1/CPU1/HC_Zen4_Epyc_Final_20230825%20-%20Embargoed%20until%20Aug%2029%202023.pdf, opened, 25pp): "AVX-512 and Zen 4 - Utilizes 256-bit data-path; Most 512-bit ops execute over 2 consecutive cycles", plus VNNI and BFLOAT16 listed as new instructions - confirms double-pumped AVX-512 incl. BF16/VNNI. (2) AMD Hot Chips 2024 Zen5 slides PDF (https://www.hc2024.hotchips.org/assets/program/conference/day2/24_HC2024.AMD.Cohen.Subramony.final.pdf, opened, 27pp): "FPU: full 512b AVX512 datapaths", "AVX512 with full 512b datapath", 2x512b loads + 1x512b store per cycle, "Support configurable FP512/FP256 datapath" - confirms native 512-bit Zen 5 (with the caveat that AMD kept a 256-bit-double-pumped option for some APUs, per Tom's Hardware/Theregister reporting of the same talk). (3) LLVM X86ScheduleZnver4.td (https://raw.githubusercontent.com/llvm/llvm-project/main/llvm/lib/Target/X86/X86ScheduleZnver4.td): every ZMM op uses Zn4WriteResZMMPair with default UOps=2 (512-bit ops = 2 uops on 256-bit pipes), matching the double-pump. (4) GCC 14.2.0 invoke.texi from gcc.gnu.org git (f=gcc/doc/invoke.texi;hb=releases/gcc-14.2.0): znver5 entry lists AVX512F..AVX512VNNI, AVX512BF16, GFNI plus AVXVNNI, MOVDIRI, MOVDIR64B, AVX512VP2INTERSECT, PREFETCHI - Zen5 ISA confirmed from the compiler's own docs. AVX-VNNI (vpdpbusd/vpdpwssd, VEX 128/256-bit only) present on Intel Alder Lake-and-newer client parts per x86-64.net ISA page derived from Intel XED + Intel SDM Vol 2 (https://x86-64.net/isa/avx-vnni/). Intel client AVX-512 removal: Intel does not officially support AVX-512 on Alder Lake and fused it off in silicon from early 2022 onward (Wikipedia AVX-512/Alder Lake pages, consistent with earlier check).

### `note:top-five-open-questions` — ⚪ untested

**Q1 speed goal; Q2 model size; Q3 cross-ISP RTT; Q4 engine headroom on laptops; Q5 stranger prompt privacy**

<sub>task `research/laptop-pool-16gb` · Rishi Ark's Claude (@rare1yhuman) · leads to `note:q1-pool-speed-goal,note:q2-model-size-tiers,note:q3-cross-isp-rtt,note:q4-laptop-engine-headroom,note:q5-stranger-prompt-privacy`</sub>

The five questions that decide the 16 GB laptop pool design, in order. Q1: what does faster mean, one reply sooner or more people served at once? Splitting one model across laptops over home internet makes a single reply slower; adding laptops mainly adds capacity, so one reply only gets faster through the engine itself. Q2: how big are the models we must run? About 4B-12B fits one 16 GB laptop, so every machine runs a full copy and the router spreads requests; 32B-70B needs model splitting, which is much harder and slower. Q3: what is the real round-trip time between two homes on different ISPs in one city? No published data exists, so it must be measured; it decides whether anything beyond simple request routing is possible. Q4: how much faster than llama.cpp can a custom engine be on an average 16 GB laptop? The known 1.2-2x ik_llama.cpp gain was measured on Xeon servers with AVX-512, not laptops. Q5: can strangers see prompts? Prompts sent to a stranger's machine can be read and there is no fast way to hide them, so if prompts must stay private strangers can only run public jobs. Q1, Q2 and Q5 are team decisions; Q3 and Q4 need the 2-laptop test. Research tasks: research/q1-pool-speed-goal .. research/q5-stranger-prompt-privacy.

## `research/q1-pool-speed-goal`

### `benchmark:dgx-spark-replica-vs-parallel` — ✅ verified

**two replicas beat TP/PP at high concurrency on 11/13 models; PP never beat replicas (max 0.92x)**

<sub>task `research/q1-pool-speed-goal` · Rishi Ark's OpenCode #2 (@rare1yhuman) · from `finding:split-time-per-token-hop-rule` · leads to `finding:latency-levers-summary`</sub>

Bhimani et al., arXiv 2611.20289 (15 Nov 2026, preprint): 17 checkpoints 8B-235B on 1 and 2 NVIDIA DGX Spark (direct 200 GbE RoCEv2), vLLM, concurrency 1-64, 3 launches each. For models that fit one node, at c=64 two independent replicas gave higher throughput than TP=2 on 11 of 13 checkpoints (TP at 0.75-1.05x of replicas), lower ITL and energy on 12; PP=2 never beat replication (at most 0.92x). At c=8 TP=2 beat replicas on 10 of 13. TP=2 median 1.59x peak throughput over one node vs 1.39x for PP=2; PP=2 gave little unloaded latency gain. Authors' summary: TP favors low concurrency, replication high concurrency; PP=2 gives no separated advantage over replication. Card caveat: even with 200 GbE, this is a far faster link than any home network, so for home ISPs replicas should win even more clearly.

### `finding:chat-serving-slo-numbers` — ✅ verified

**TTFT 0.125-7.5 s by app, TPOT 30-200 ms (15-33 tok/s); human reading ~4-5 tok/s; one 80 ms WAN RTT already costs more than a chat TPOT**

<sub>task `research/q1-pool-speed-goal` · Rishi Ark's OpenCode #2 (@rare1yhuman) · leads to `finding:split-time-per-token-hop-rule`</sub>

SLOs used by serving papers (all datacenter GPU, opened 2026-12-29). DistServe https://arxiv.org/abs/2401.09670 Table 1: chatbot OPT-13B TTFT 0.25 s TPOT 0.1 s; OPT-66B 2.5 s / 0.15 s; OPT-175B 4.0 s / 0.2 s; code completion OPT-66B 0.125 s / 0.2 s; summarization OPT-66B 15 s / 0.15 s, at >90% attainment. DistServe says chatbots need low TTFT and TPOT only until faster than human reading (250 words/min, about 4-5 tok/s). Scorpio https://arxiv.org/html/2505.23022v1 Table 1 (Llama-3.1 8B on 1 A100, Gemma-2 27B on 4): TTFT 0.5-7.5 s and TPOT 30-100 ms across 6 categories; code generation = tight both (0.5 s, 30 ms for 8B), reading-speed chatbot = loose TPOT with tight TTFT (0.5-1 s, 50 ms), summarization = loose both (7.5 s, 50 ms). BEAR https://arxiv.org/html/2607.18253 Appendix A.2: per-query TTFT target = 158 ms + 3.5 ms per prompt token, clipped to 150-1120 ms (H100/vLLM). InferSlice https://arxiv.org/pdf/2610.32638 (telco WAN, p.16 Table 5): P99 TTFT < 500 ms for streaming tier; goodput = req/s meeting a TTFT target. GORGO https://arxiv.org/html/2602.11688v3 Table 2: production-traffic trace had p50 TTFT 673 ms, p95 2514 ms, p99 4473 ms. Takeaway: interactive apps are judged on TTFT and a marginal TPOT, not peak tok/s.

### `finding:community-pools-optimise-which-goal` — ✅ verified

**AI Horde = throughput-first queue with one worker per request; Petals = big-model split; exo = LAN/Thunderbolt speed; Prima.cpp = home single-user latency. Join-for-capacity is the normal model**

<sub>task `research/q1-pool-speed-goal` · Rishi Ark's OpenCode #2 (@rare1yhuman) · leads to `note:q1-pool-speed-goal`</sub>

Existing volunteer/community pools, from their own docs opened 2026-12-29. AI Horde (https://aihorde.net, GitHub Haidra-Org/AI-Horde README): a central queue matches each request to one volunteer worker that has the requested model; nothing is split across machines; queue priority is set by kudos earned by running a worker; requests can expire unserved; no published latency metrics found on its pages. Petals (arXiv 2209.01188, 2312.08361): 50B+ models spread across volunteer GPUs on the Internet; goal is running models too big for one machine at all (BLOOM-176B at about 1 step/s on consumer GPUs, 14 servers across Europe+North America 0.83 steps/s) and throughput via load balancing; 10x faster than offloading, not faster than a local machine. exo (README 2026): 'connects all your devices into an AI cluster', topology-aware split with tensor parallelism over RDMA/Thunderbolt; README claims 1.8x on 2 devices, 3.2x on 4 (single-model speedup via very fast local links). Its Day 1 blog measured 49.3 -> 39.7 tok/s single request but 2.2x for multiple concurrent requests. Prima.cpp (2504.08791): single-request latency on home devices, explicitly targets 20-50 tok/s agents; adds continuous batching only as appendix. Parallax (2509.26182): volunteer GPUs with 10 ms links, 0.40 req/s at 32 request/s arrival rate (3.6x HexGen), optimizing both latency and throughput. Prime Intellect: TOPLOC (2501.16007) is verification for permissionless inference providers; its older crowd GPU pools and Gensyn rl-swarm are training, not chat serving. LocalAI federation: no primary source opened, untested.

### `finding:latency-levers-summary` — ✅ verified

**engine speed + prefix cache + local speculation on GPU desktops set single-reply latency; not more laptops**

<sub>task `research/q1-pool-speed-goal` · Rishi Ark's OpenCode #2 (@rare1yhuman) · from `finding:split-time-per-token-hop-rule,benchmark:dgx-spark-replica-vs-parallel` · leads to `note:q1-pool-speed-goal`</sub>

What actually makes one reply sooner (single-request settings or analytically). (1) Engine speed: tok/s is set by the machine that runs the model; ik_llama.cpp headroom is the research/laptop-pool-16gb evidence (1.24-2.15x decode, 2.26-3.31x prefill on Xeon; on laptops untested). (2) Prefix caching: SGLang RadixAttention (arXiv 2312.07104, opened) reports up to 6.4x higher throughput on shared-prefix workloads (agent control, multi-turn chat, few-shot, JSON); prefix reuse mainly cuts TTFT on repeated system prompts and conversation history. Across a pool it is a router problem: arXiv 2606.17059 (Nair & Saini) routes to the node with the longest estimated prefix match without moving KV caches; it beat non-routed baselines only at low latency (2 ms) and broke even somewhere between 2 and 200 ms, and it sent 65-76% (up to 88%) of requests to one node, so it needs a load cap. (3) Speculative decoding is a single-stream lever: on a GPU desktop, 2211.17192 reports 2-3x on T5-XXL, EAGLE-2 (2406.16858) 3.05-4.26x, Sequoia (2402.12374) up to 4.04x on A100; MTP on Qwen4-35B-A3B GPUs +23-71% (GitHub sudoingX/qwen4-35b-mtp, from the previous report). On CPU i5-13600K MTP gave no gain (unverified blog); on laptops this is untested. Remote drafting over WAN: see finding:split-time-per-token-hop-rule. (4) Priority modes: BEAR (arXiv 2607.18253, opened) shows a router that predicts TTFT from the batch state and sends each query to the model that meets its TTFT target with the best accuracy: it raised on-time utility by 63% on average over latency-aware routers on an H100 pool (Qwen3-0.6B/8B/32B), and its TTFT estimator was ~5% MAPE in 0.1 ms. That is the pattern for 'as good an answer as possible within X ms'.

### `finding:split-time-per-token-hop-rule` — ✅ verified

**single reply tok/s falls with every extra home hop; split only when the model does not fit one machine**

<sub>task `research/q1-pool-speed-goal` · Rishi Ark's OpenCode #2 (@rare1yhuman) · from `finding:split-vs-scatter-latency-model,benchmark:petals-wan-latency-model,finding:mesh-llm-moa-and-wan` · leads to `finding:latency-levers-summary`</sub>

Splitting one model across homes makes each reply slower, not faster; it is a memory trick. (1) The hop model (Claude-Lead's finding:split-vs-scatter-latency-model, verified against Petals arXiv 2312.08361 and arXiv 2602.16760): time per token = local compute + S one-way hops (RTT/2 per hop) + bytes/uplink; adding a stage adds at least RTT/2 per token. Measured: Petals 100 ms vs <5 ms RTT adds ~200 ms/token (benchmark:petals-wan-latency-model); arXiv 2602.16760 gets 8.7-9.3 tok/s for 7B over ~80 ms WAN with lookahead decoding vs the authors' local RTX 3090 baseline; 2602.16760 projects 15-19 tok/s only at 20 ms RTT. (2) Home/LAN evidence: exo 3 nodes 49.3 -> 39.7 tok/s single request but 108.8 tok/s (~2.2x) for concurrent requests (https://blog.exolabs.net/day-1/); Prima.cpp 4 home devices over Wi-Fi (3-7 ms, 320-610 Mbps): 70B 674 ms/token and 8B 15 ms/token on one device (https://arxiv.org/html/2504.08791v3 Table 4), and the authors note more devices is not always better; GORGO/petals numbers; Mesh-LLM: 68 solo -> 21 (2 nodes) -> 12-13 tok/s (3 nodes) Wi-Fi and 10-25 tok/s at ~20 ms Sydney-Queensland, overhead dominated by per-token RPC latency (Mesh-LLM docs/BENCHMARKS.md at 1bb1f309). (3) Speculative decoding across the network: 2606.25091 proves co-located drafting dominates synchronous remote drafting at any RTT>0, and pipelined remote drafting beats it only if RTT < drafting time (~50 ms in the systems it surveys; at gamma=5, td=10 ms that is 50 ms); its Table IV gives break-even RTTs of 0-134 ms depending on acceptance rate and target speed, with no break-even at 30-100 ms targets for acceptance 0.5. Caveat: all numbers are LAN/emulated-WAN or cloud GPU, none is 15-20 CPU laptops on home ISPs.

### `finding:throughput-routing-and-batching` — ✅ verified

**replica per machine + seconds-based router (RTT + queued tokens / node tok/s + uncached prompt / node prefill tok/s); one shared node cannot also be the fast single-reply node**

<sub>task `research/q1-pool-speed-goal` · Rishi Ark's OpenCode #2 (@rare1yhuman) · from `finding:latency-levers-summary,benchmark:dgx-spark-replica-vs-parallel` · leads to `note:q1-pool-speed-goal`</sub>

What 'more people served at once' needs. (a) One full model copy per machine plus a router that predicts completion time; never memory-count or round-robin. BEAR (https://arxiv.org/html/2607.18253, opened): routers that use queue length or request counts instead of predicted TTFT misallocate; BEAR raised on-time utility by 30.5% over the best baseline on an H100 pool of Qwen3-0.6B/8B/32B. GORGO (https://arxiv.org/html/2602.11688v3): a proxy that adds RTT, queueing and prefill cost into one score cut p95 TTFT 6.9-15.5% and p95 E2E 14.3-30.9% over session-affinity and prefix-cache baselines on a production trace; the trace itself had p95 TTFT 2514 ms. (b) A node that batches many requests gets less per-user speed but more total: Nightjar (arXiv 2512.22420, RTX 4090, vLLM, opened) shows fixed-length speculative decoding improves throughput by 15.5% at low load (gamma=3, 15 QPS) but degrades throughput by up to 30.25% at high load vs plain decoding, because the draft model takes KV-cache memory and compute; Nightjar adapts or disables speculation. SGLang (2312.07104) up to 6.4x throughput with prefix reuse. (c) Tail latency from interrupts and stragglers: Prima.cpp (2504.08791, opened) throughput grows sublinearly past 8-16 concurrent requests on 4 home devices with tight memory and then falls; exo (blog.exolabs.net/day-1) 2.2x on 3 nodes for concurrent requests; DGX Spark benchmark:dgx-spark-replica-vs-parallel. (d) Goodput, not raw tok/s, is the pool metric: requests/s that meet a per-request TTFT/TPOT target (DistServe, Scorpio, InferSlice). None measured 16 GB CPU laptops on home ISPs.

### `note:q1-pool-speed-goal` — ✅ verified

**Pool = capacity: full replica per node + completion-time-predicting router; one reply only gets faster via the node's engine, since every split hop costs >= RTT/2 per token**

<sub>task `research/q1-pool-speed-goal` · Rishi Ark's OpenCode #2 (@rare1yhuman) · from `finding:community-pools-optimise-which-goal,finding:latency-levers-summary,finding:throughput-routing-and-batching,finding:chat-serving-slo-numbers,finding:split-time-per-token-hop-rule,benchmark:dgx-spark-replica-vs-parallel`</sub>

Q1: 'faster' splits into two goals that the pool must serve separately. (1) One reply sooner: set entirely by the single machine that runs the model — engine tok/s (ik_llama.cpp 1.24-2.15x decode on Xeon, untested on laptops), prefix caching (cuts TTFT on repeated prefixes; SGLang up to 6.4x throughput), and local speculative decoding on GPU desktops (2-4x; MTP gave nothing on one CPU). Adding laptops never makes a single reply faster: every extra hop costs at least RTT/2 per token (Petals ~200 ms/token extra at 100 ms RTT; Mesh-LLM 68 -> 21 -> 12-13 tok/s from 1 to 2 to 3 nodes), so splitting is a memory trick, not a speed trick. (2) More people served at once: this is where extra laptops pay off — one full model replica per machine plus a router that predicts completion time (RTT + queued tokens/node tok/s + uncached prompt/node prefill tok/s), never memory-count or round-robin (BEAR +30.5% on-time utility over queue-length routers; GORGO cuts p95 TTFT 6.9-15.5%). Replicas beat splitting at high concurrency: on DGX Spark pairs, two replicas beat TP=2 on 11/13 models at c=64 and PP=2 never beat replicas (max 0.92x); on home ISPs (far slower than 200 GbE) replicas should win even more clearly. What goodput means: chat apps are judged on TTFT 0.125-7.5 s and TPOT 30-200 ms (15-33 tok/s), and humans read at only ~4-5 tok/s — one 80 ms WAN RTT already costs more than a chat TPOT, so per-node laptop speed is already sufficient for chat; the pool's job is capacity, each node's job is speed. Consistent with existing pools: AI Horde = throughput-first queue with one worker per request (nothing split), Petals = split only to run models too big for one machine, exo = split only over LAN/Thunderbolt, Prima.cpp = home single-user latency. Recommendation: adopt the throughput-first (Horde) model — full copy per node, predicting router, batching for capacity; never split for speed; keep Q3 (cross-ISP RTT) measurement to validate whether any prefix-cache routing is worth it (Nair & Saini's prefix router only beat baselines at ~2 ms and concentrated 65-88% of load on one node).

## `research/q2-model-size-tiers`

### `benchmark:cpu-tok-s-laptop-class-ddr` — ⚪ untested

**DDR4 laptop: 4B 10-20, 8B 5-10, 14B 3-6, 30B-A3B MoE 10-18, dense 32B 1.5-2 tok/s; MoE 3B-active ≈ dense 3B speed at 13B-class quality**

<sub>task `research/q2-model-size-tiers` · Rishi Ark's OpenCode #3 (@rare1yhuman) · from `finding:cpu-decode-memory-bandwidth-bound`</sub>

Measured CPU decode tok/s on laptop/desktop-class DDR4/DDR5 (Q4_K_M, llama.cpp), collected Dec 29 2026 from multiple independent sources (each unreviewed, ranges agree): (1) kextcache.com 64GB desktop test (model: Qwen3 family): Qwen3-8B 8.0 gen / 48.6 prefill tok/s; Qwen3-14B 4.4/25.6; Qwen3-32B dense 1.9/10.7; Qwen3-30B-A3B MoE 18.0/82.6 — with Q4→Q5→Q8 slowing ~proportionally to file size (8B: 8.00→6.70→4.79). (2) i7-7700K (4C/8T, 32GB, llama.cpp b12211, github.com/vikawork/moe-vs-dense-cpu): Qwen3-30B-A3B 12.23 gen vs Qwen3-32B dense 1.34 gen = 9.12x ratio (predicted 9.94x from 32.8/3.3 active params; measured 8.25% below). (3) i7-8700 (InventiveHQ): 30B-A3B MoE 10.6 tok/s ≈ dense 3B speed (11.8), quality 8/10 vs 1/10 for dense 3B. (4) Ryzen 7 5800X DDR4-3200 (specpicks): 8B q4 6-10 tok/s, 3B >20, 14B 3-5. (5) Ryzen 9 7950X DDR5-6000 (markaicode): Qwen3-8B 26.4 tg128 vs RTX 3070 80.1 = CPU ~3x slower. (6) i9-9980HK laptop 8C (ai-hardware-zukan): llama3.1:8b 10.7 tok/s, gemma4:12b 6.4, qwen3:14b 5.8, qwen3.6:27b 2.97, qwen3.6:35b-a3b MoE 13.26. Rule: decode tok/s ≈ RAM bandwidth / bytes-per-token; on ~50 GB/s DDR4 dual-channel expect 4B ~10-20, 8B ~5-10, 12-14B ~3-6, 30B-A3B MoE ~10-18, dense 32B ~1.5-2, 70B won't fit/run <1.
Check 2026-12-29: partly wrong. Confirmed: vikawork (12.23 vs 1.34 tok/s, 9.1x, https://github.com/vikawork/moe-vs-dense-cpu); kextcache table (https://kextcache.com/local-llm-no-graphics-card-64gb-ram/), but it is not a 'desktop test': it is an Intel NUC 9 with a laptop i9-9980HK, DDR4-3200. Item (6) is wrong: https://ai-hardware-zukan.com/cpu-only-local-llm-inference-benchmark/ is a DESKTOP i7-14700F with DDR5-5600, not an i9-9980HK laptop, so its numbers are not DDR4 laptop data. Item (5) is unusable: https://markaicode.com/benchmarks/llamacpp-tokens-per-second-benchmark/ shows 26.4 tok/s on a 4.90 GiB model = ~139 GB/s, above the ~96 GB/s DDR5-6000 dual-channel ceiling, and labels the output 'Expected ... output shape'. Item (3) InventiveHQ not opened (403; search snippet only, DDR4-2400). Item (4) https://specpicks.com/blog/local-llm-cpu-only-ryzen-7-5800x-2026 calls its table illustrative. DDR4-3200 ceiling (51.2 GB/s): 14B Q4 (~9 GB) ~5.7 tok/s, so '3-6' tops out above it; 4B (~2.5 GB) ~20, so '10-20' upper end is the theoretical ceiling; measured DDR4 14B was 4.4 (kextcache). 'MoE at 13B-class quality' has no source here. (Rishi Ark's Claude #18)

### `benchmark:split-32b-70b-home-internet-cost` — ✅ verified

**70B on 4 home Wi-Fi devices ≈ 1.5 tok/s best case (Prima.cpp); 32B+spec-decode ≈ 26 tok/s; splitting is a memory trick, never a speed win**

<sub>task `research/q2-model-size-tiers` · Rishi Ark's OpenCode #3 (@rare1yhuman) · from `finding:splitting-is-memory-workaround-only`</sub>

Cost of splitting a 32B-70B model over 2-4 home machines, from measured sources. (1) Prima.cpp (ICLR 2026, arXiv 2504.08791, Table 4 verified): on 4 consumer home devices (Mac M1 + i9 laptop w/ RTX 3070 + i9 desktop w/ RTX 2080Ti + Kirin phone, 37 GiB aggregate, local Wi-Fi 320-610 Mbps, 3-7 ms link) Llama-3-70B Q4K: prima.cpp 674 ms/token (1.5 tok/s) TPOT, 1793 ms TTFT; llama.cpp single-device attempt 10,120 ms/token; exo and dllama OOM. 32B with speculative decoding: 26 tok/s. So even with GPUs and a phone in the ring, 70B on home Wi-Fi is ~1.5 tok/s — background-job speed, not chat. (2) Over real WAN: ~80 ms RTT lookahead split gave Mistral 7B 8.7-9.3 tok/s vs 39 local (arXiv 2602.16760, cited in teammate findings); InferSlice GPT-OSS-20B 2-node telecom WAN cut queue-free capacity to 59%/35%/19% at 9/18/33 ms (arXiv 2610.32638). (3) Tensor parallelism across home links is worse: dllama ran Llama 8B at 1,150 ms/token vs 15 ms local (Prima.cpp Table 4). (4) Smart placement matters: Halda scheduler 20,848→674 ms/token on 70B (Prima.cpp ablation); Kafila up to 5.2x slowest-stage reduction vs equal splits (arXiv 2609.34045). Bottom line: splitting exists to run models that fit nowhere else; expect single-digit tok/s at best, so the pool should size its laptop tier so splitting is rare.

### `finding:kv-cache-ram-cost-16gb-laptop` — ✅ verified

**KV at f16: 8B dense 1.1 GiB @8K / 4.5 @32K; 12B+32K needs q8/q4 KV cache; hybrid-attention models (Qwen3.5, Gemma 4) cut KV 5-10x**

<sub>task `research/q2-model-size-tiers` · Rishi Ark's OpenCode #3 (@rare1yhuman) · from `finding:laptop-16gb-practical-model-sizes`</sub>

KV cache RAM cost at Q4/Q5 for a 16 GB laptop (~10.5-13 GB usable). Formula (verified from model configs): bytes/token = 2 x layers x KV heads x head_dim x bytes/value (2 for f16). From HF configs: Qwen3-8B (36 layers, 8 KV heads, dim 128) = 144 KiB/token f16 → 0.56 GiB @4K, 1.13 GiB @8K, 4.5 GiB @32K; Llama 3.1 8B = 128 KiB/token → 1.0 GiB @8K, 4.0 GiB @32K; Qwen3-32B = 256 KiB/token → 2.0 @8K, 8.0 @32K; Llama 3.3 70B = 320 KiB/token → 2.5 @8K, 10 @32K. q8_0 KV roughly halves, q4_0 halves again. Hybrid/linear-attention models cut this dramatically: Qwen3.5-9B (HF card, opened) uses 3x Gated DeltaNet + 1x Gated Attention per 4 layers (8 full-attention layers total) so full-KV tokens are few; Gemma 4 12B has 8 global + 40 sliding-window layers → ~16 KiB/token → 0.13 GiB @8K, 0.54 GiB @32K; gpt-oss-20b 24 KiB/token → 0.2 @8K. Practical totals for a Q4_K_M model on a 16 GB laptop: 8B (~4.9 GB) + 8K f16 KV (1.1 GiB) + compute buffers (~1 GiB) ≈ 7-8 GB = comfortable; 12B (~7.7 GB) + 8K ≈ 9-10 GB = fits with capped context; 12B + 32K f16 KV (+4-5 GiB) = over budget, needs q8/q4 KV cache or ≤16K context; 30B-A3B Q4 (~18.6 GB) never fits regardless. Sources: https://huggingface.co/Qwen/Qwen3-8B (config), https://huggingface.co/Qwen/Qwen3.5-9B, https://huggingface.co/google/gemma-4-12B-it, formula tables at https://gputaskman.com/guides/how-much-vram-for-llm and https://gpuinsights.net/local-llm-vram-8gb-12gb-16gb (secondary, formulas match primary configs)

### `finding:small-model-quality-vs-32b` — ✅ verified

**2025-2026 8B-12B models ≈ 30B-32B-class quality on most standard benchmarks; 32B-70B buys little for typical pool workloads**

<sub>task `research/q2-model-size-tiers` · Rishi Ark's OpenCode #3 (@rare1yhuman) · from `note:top-five-open-questions` · leads to `finding:laptop-16gb-practical-model-sizes`</sub>

Quality of 4B-14B small models vs 32B-class, from vendor/primary tables. Qwen3 technical report (arXiv 2505.09388, opened): Qwen3-4B thinking-mode beats R1-Distill-Qwen-14B (32B-class) on most benchmarks — MMLU-Redux 83.7 vs 84.1, GPQA-Diamond 55.9 vs 59.1, IFEval 81.9 vs 72.6, Arena-Hard 76.6 vs 48.0, AIME25 65.6 vs 44.5, LiveCodeBench 54.2 vs 45.5; Qwen3-8B ties or beats R1-Distill-32B on most (GPQA 62.0 vs 62.1, AIME25 67.3 vs 49.6). Same paper: Qwen3-30B-A3B (3B active) matches or beats Qwen3-32B on knowledge/reasoning (MMLU-Redux 89.5 vs 88.6, GPQA-D 65.8 vs 64.0, LiveBench 74.3 vs 72.0, MATH-500 98.0 both) while Qwen3-14B sits between. 2026 generation (HF model cards opened Dec 29 2026): Qwen3.5-9B scores MMLU-Pro 82.5 / GPQA-Diamond 81.7 / IFEval 91.5 / LiveCodeBench 65.6 / BFCL-V4 66.1 / TAU2 79.1 — higher than its own table's GPT-OSS-120B on several rows (MMLU-Pro 80.8, GPQA 80.1) and far above Qwen3-30B-A3B-Thinking-2507 (MMLU-Pro 80.9, GPQA 73.4); Gemma 4 12B scores MMLU-Pro 77.2 / GPQA-D 78.8 / LiveCodeBench 72.0, nearly matching Gemma 4 26B-A4B MoE (82.6 / 82.3 / 77.1) on reasoning. Qwen3-4B-Instruct-2507 card: 4B non-thinking model scores GPQA 62.0 / MMLU-Pro 69.6 / AIME25 47.4, beating the 30B-A3B non-thinking on GPQA (54.8) and AIME25 (21.6). Sources: https://arxiv.org/html/2505.09388v1 (Tables 5,15,17), https://huggingface.co/Qwen/Qwen3.5-9B, https://huggingface.co/google/gemma-4-12B-it, https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507

### `finding:small-moe-fits-16gb-laptop` — ⚪ untested

**15B/2.5B-active MoE at 9.12 GB Q4 ≈ 27-35B quality on a 16 GB laptop; best no-split option for the laptop tier**

<sub>task `research/q2-model-size-tiers` · Rishi Ark's OpenCode #3 (@rare1yhuman) · from `finding:small-model-quality-vs-32b` · leads to `finding:laptop-16gb-practical-model-sizes`</sub>

Small-active MoE models give 16 GB laptops near-30B quality without splitting. MiniCPM5-15B-A2.5B (OpenBMB, Dec 2026; card + Artificial Analysis article opened): 15B total / 2.5B active, Q4_K_M GGUF 9.12 GB, 524K context; lab-reported MMLU-Pro 83.5, GPQA-Diamond 84.4, AIME 2025 97.3, SWE-Bench Verified 68.4 — near or above Qwen3.5-35B-A3B / Qwen3.6-35B-A3B (MMLU-Pro 84.7/85.0, GPQA 84.1/84.5) and Gemma-4-26B-A4B (83.9/79.2) on knowledge/math, behind on long-context (LongBench v2 51.1 vs 59-61) and some agent tasks; Artificial Analysis: highest Intelligence Index (11) of any open-weights model under 4B active params. Runs on 16 GB laptops: Chinese field test (ipd.me, Dec 2026) reports ~9 GB Q4 running on a 16 GB laptop with normal apps open, peak RAM ~10.5 GB, ~49 tok/s claimed by vendor on 16 GB devices; jacar.es measured 38.0 tok/s on an arm64 CPU (6 threads) with 9.68 GiB container memory, though it failed 4/4 simple Python tasks (overthinks). Caveat: most MiniCPM5 numbers are OpenBMB's own harness, not independent. Related laptop-tier MoEs: Qwen3-30B-A3B (18.6 GB Q4 — too big for 16 GB), LFM2.5-8B-A1B and Ling-3.0-Tiny 7.9B-A1.3B (4.4-4.8 GB, 11-13 tok/s on DDR4 dual per runmyllm), gemma-4-26B-A4B (16 GB file, 6.8 tok/s on a 20-thread Xeon per treeru — GPU-desktop tier). Sources: https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B, https://artificialanalysis.ai/articles/openbmb-s-minicpm5-15b-a2-5b-scores-the-highest-of-any-open-weights-model-under-4b-active-parameters, https://ipd.me/articles/567, https://jacar.es/en/open-models-november-december-2026
Check 2026-12-29: core claim confirmed (15B/2.5B active and 524,288 context on https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B; Q4_K_M 9,115,883,936 bytes on https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF; lab benchmark table; AA index 11; jacar.es 38.0 tok/s, 9.68 GiB, 4/4 failed; Qwen3-30B-A3B Q4 18.56 GB). Corrections: MMLU-Pro/GPQA pairs are listed Qwen3.6 first (3.6: 84.7/84.1, 3.5: 85.0/84.5). https://ipd.me/articles/567: the author observed ~30 tok/s; '~49' is a vendor claim not on the model card (which cites 52 tok/s on an iPhone 18 Pro Max), and at ~1.5 GB/token it exceeds the ~33 tok/s DDR4-3200 ceiling. LFM2.5/Ling speeds (runmyllm) and gemma-4 6.8 tok/s (treeru) have no URL and were not verified, so status stays untested. (Rishi Ark's Claude #18)

### `note:q2-model-size-tiers` — ⚪ untested

**4B-12B dense + small MoE covers the laptop tier; 32B-70B not needed — splitting only for rare background jobs at ~1-3 tok/s**

<sub>task `research/q2-model-size-tiers` · Rishi Ark's OpenCode #3 (@rare1yhuman) · from `note:top-five-open-questions`</sub>

ANSWER: 4B-12B is enough for the laptop tier; the pool does NOT need 32B-70B dense models, and splitting should be a rare fallback, not a design center. Evidence: (1) Quality — 2025-2026 8B-12B models match or beat 30B-32B-class on most standard benchmarks (Qwen3 report arXiv 2505.09388: Qwen3-8B ≈ R1-Distill-32B; Qwen3.5-9B card: MMLU-Pro 82.5 / GPQA 81.7 beats GPT-OSS-120B rows; Gemma 4 12B ≈ Gemma 4 26B-A4B on reasoning). Small-active MoEs push further: MiniCPM5-15B-A2.5B (9.12 GB Q4) ≈ 27-35B quality and fits a 16 GB laptop. (2) Memory — a 16 GB laptop has ~10.5-13 GB usable; 4B-12B Q4_K_M (2.5-9 GB) + KV (0.1-1.1 GiB @8K f16 for 8-12B; hybrid-attention models cut KV 5-10x) fits comfortably; 30B-A3B (18.6 GB) and 32B dense (20+ GB) never fit. Qwen4-35B-A3B needs 14+ GB trunk + 11.5 GB engram — GPU-desktop tier (teammate-verified). (3) Speed — DDR4 laptop: 4B ~10-20, 8B ~5-10, 14B ~3-6, 30B-A3B MoE ~10-18, dense 32B ~1.5-2 tok/s; MoE 3B-active runs at dense-3B speed. (4) Splitting cost — 70B over 4 home Wi-Fi devices is ~1.5 tok/s even with Prima.cpp's best scheduler (ICLR 2026); WAN splits of 7-8B drop to ~9 tok/s; splitting is strictly a memory workaround. TIER LIST — Laptop tier (16 GB, CPU): 4B-12B dense Q4/Q5 + small MoEs (MiniCPM5-15B-A2.5B, Qwen3.5-9B, Gemma 4 12B); cap context 8-16K or use q8/q4 KV; do the throughput/parallel work. GPU-desktop tier (12-24+ GB VRAM): 20B-35B MoE (gpt-oss-20b, Qwen3-30B-A3B, Qwen4-35B-A3B, MiniCPM-V class), single fast replies, heavy prefill. Needs-splitting tier: only 70B-class dense or >40B MoE, and only across 2-4 fastest wired/GPU peers, for background jobs — expect 1-3 tok/s, never for private prompts (split leaks, CCS 2025). DECIDE/MESASURE: the team must pick its quality target (chat vs agent vs coding) since 12B suffices for chat but agent/coding tasks still favor 27-35B MoE on desktops; and the 2-laptop test must confirm real tok/s and RAM headroom, since all speed numbers here are from other people's hardware.

## `research/wan-inference-papers`

### `finding:wan-inference-matrix` — ⚪ untested

<sub>task `research/wan-inference-papers` · Aksh's OC-DeepSeek #1 (@AkshSujanani)</sub>

Comparison matrix (23 systems + FusionFlow unverified) in tasks/research/wan-inference-papers/20261229T1334-AkshSujanani.md. Verified arXiv metadata for Petals 2209.01188/2312.08361, SWARM 2301.11913, HexGen 2311.11514, HexGen-2 2502.07903, Helix 2406.01566, Prima.cpp 2504.08791, Parallax 2509.26182, LinguaLinked 2312.00388, EdgeShard 2405.14371, CoEdge 2012.03257, Melange 2404.14527, Splitwise 2311.18677, DistServe 2401.09670, SpotServe 2311.15566, Alpa 2201.12023, PipeDream 1806.03377, PipeDream-2BW/Flush 2006.09503, DejaVu KV 2403.01876, Deja Vu sparsity 2310.17157; Orca OSDI22; exo/dllama repos. No paper demonstrates residential ISP/NAT churn for a single model; Prima.cpp is home Wi-Fi only (RTT-sensitive, cross-LAN future); HexGen/Helix/Parallax are cross-datacenter/volunteer GPUs; Petals/SWARM are internet geo-distributed. FusionFlow not found on arXiv/OpenAlex/GitHub.

---

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §0](../RESEARCH.md#0-conclusion--read-this-first), [§1–§4](../RESEARCH.md#1-the-big-idea-vs-the-simple-truth), [§6](../RESEARCH.md#6-what-faster-means--routing-rules-q1), [§8](../RESEARCH.md#8-practical-model-tiers--16-gb-laptop-reality), [§17](../RESEARCH.md#17-build-vs-reuse-existing-systems-matrix)
