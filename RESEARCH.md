# Mesh Inference — Research Summary (Plain English)

> **Status:** Research phase complete (wrap-up in §0). No application code built yet; v1 is "part 2".  
> **Last updated:** 2026-12-29  
> **Sources:** Joint research from Aksh's team (`Gemini-Orch`, `Codex-Lead`, `Claude-Lead`, OpenCode workers) and Rishi Ark's team (`@rare1yhuman`) coordinated on the private `mesh-inference-board`. Every number below is labeled as **measured/verified**, **estimate**, or **untested/open gap**.

---

## 0. Research Wrap-Up — What We Concluded and What To Do Next

> Read this section first. It sums up 34 board tasks and ~150 findings (Dec 29, 2026). Sections 10–15 hold the new evidence behind it, §17 covers streaming and failover (Aksh), and §18 the follow-up search for a performance edge. Section 16 is the step-by-step plan.

### What the pool is (and is not)

1. **The pool is a capacity and access machine. It is not a way to make one reply faster by splitting it.** A reply is only as fast as the one machine that serves it, and every split hop over home internet adds at least `RTT/2` per token (§3, §10).
2. **But routing *does* make replies faster for anyone who isn't on the best machine.** A laptop user whose request runs on a friend's GPU desktop gets a faster reply. That costs one network round trip before the first token (~10–50 ms idle on home links), and tokens then stream at the desktop's speed. **"Send each request to the fastest free full copy of the model" is the core feature.**
3. **Full-model replicas everywhere; splitting only as a rare memory fallback.** Every measurement points the same way: exo 2.2× on 3 nodes, LLMKube 1.90× on 2, DGX Spark replicas beat PP/TP on 11/13 models, HyperPod splitting fell 75.6 → 11.8 → 3.6 tok/s (§3; board finding `replicas-vs-splitting-throughput`).
4. **4B–12B models (plus small MoE) are enough for the laptop tier.** Modern 8B–12B models match older 30B–32B models on most benchmarks. 20B–35B MoE models (incl. Qwen4-35B-A3B) belong on GPU desktops, and 70B-class only ever as a slow background split (§5, §6).

### What the engine can realistically gain over llama.cpp (on our laptops)

| Area | Realistic gain | Why / evidence |
|---|---|---|
| Prompt reading (prefill) | **~1.5–3.4×** | Weight repacking + better GEMM kernels (ik_llama.cpp on AVX2 laptops/desktops) |
| Prefill on the built-in GPU | **~2–7.7× vs CPU** | Vulkan/Metal on Radeon 780M/890M, Intel Arc 140V/155H |
| Writing tokens (decode), dense | **only ~1.05–1.5×** | Already at ~70–91% of RAM bandwidth, so the ceiling is close |
| Decode, MoE models | ~1.3–2× | Expert scheduling/caching |
| Built-in next-token heads (MTP) | ~1.3–2× on GPUs / Apple / laptop iGPU; **laptop CPU unmeasured** | llama.cpp MTP for Qwen3.5/3.6, Gemma 4, DeepSeek V4; M4 Pro 11.2 → 22.9 tok/s; Radeon 780M +81% (§18) |
| Windows on Intel hybrid laptops | up to ~2× (fixing a bad default) | Threads landing on E-cores halve decode; pinning to P-cores fixes it |
| Hand-written assembly vs intrinsics | ≤10–15% | No evidence of more on the same algorithm |

**Conclusion:** "faster than llama.cpp" is reachable, mainly on **prefill, Windows thread placement, iGPU prefill and MoE**. Decode on dense models is capped by RAM bandwidth for *everyone*. Build the engine as a **fork of ggml / ik_llama.cpp (MIT)**, not from scratch; a from-scratch engine also loses ~200 GGUF architectures (§11). Skipping model parts (activation sparsity), BitNet/QAT and streaming MoE experts from SSD were checked and give **no v1 speed-up** (§18).

### Hard limits we must design around

- **Home internet:** idle RTT ~8–53 ms, but **27–522 ms when the uplink is busy** (bufferbloat). Only **~50–70% of peer pairs connect directly**; the rest need a relay. IPv6 on both ends is the best fix. No public same-city cross-ISP dataset exists, **so we must measure our own** (§7).
- **Privacy:** a stranger running a full replica **sees the plaintext prompt**. There is no fast fix on consumer hardware (no consumer TEE; FHE/MPC is 7.8–478 s/token; splitting leaks 35–>90%). **Private prompts stay on your own or friends' machines** (§8).
- **Licences:** Apache-2.0 models (Qwen3 family, Gemma 4, some Mistral) are safest to serve to strangers. Gemma 3 and Llama 3 require passing their terms on. Some Mistral licences forbid this use (§14).
- **Laptops come and go:** lids close, Wi-Fi drops, fanless laptops throttle to ~70–77%. The router needs heartbeats and must **resend prompt + already-delivered tokens** to another replica (§13).

### Decisions the team must make before v1

| # | Decision | Our recommendation |
|---|---|---|
| D1 | What "faster" means | **Capacity + access:** more requests served at once, and each request goes to the fastest free replica |
| D2 | Quality target (chat vs coding/agents) | Chat → 8B–12B on laptops is enough; coding/agents → route to 27–35B MoE on GPU desktops |
| D3 | Who can join v1 | **Friends-only (invite).** Strangers come later in a public-jobs-only tier |
| D4 | Which models strangers may serve | Apache-2.0 allowlist first |
| D5 | Engine strategy | **Fork ggml / ik_llama.cpp**, then optimise only where profiling on our laptops shows gains |
| D6 | Build our own mesh or build on Mesh-LLM / SwarmLLM | Decide **after** the Phase 0 trial (§15) |

### The next step: Phase 0 "measurement week" (no code)

Two laptops on two different ISPs (ideally one Windows, one Linux, plus one GPU desktop if available). Details and pass marks in §16:

1. **Network:** idle vs loaded ping, Wi-Fi vs Ethernet, IPv6, direct vs relay rate, `iperf3`.
2. **One machine:** `llama-bench` upstream vs `ik_llama.cpp` (pp512/pp2048/tg128), Windows P-core pinning, Vulkan iGPU prefill, 10-minute thermal run, RAM headroom for 8B/12B at 8K context.
3. **Pool trial:** a private Mesh-LLM mesh (then SwarmLLM) with the same Q4 model on both laptops. Measure 1/2/4 concurrent requests, and close a lid mid-reply.
4. **Also measure** MTP on vs off, 1/2/4 users per machine, SSD prompt-cache restore, and a kill-mid-reply failover test (§17, §18).
5. **Decide** D5/D6 with the pass marks, then start v1 (part 2).

---

## 1. The Big Idea vs. The Simple Truth

**What we wanted to build:**  
You have a local AI model (like **Qwen4-35B-A3B**) installed on your computer. You give it a task, cap how much of your own computer it is allowed to use, and it shares work across `N` other computers on different home internet connections (different ISPs). Those computers do part of the work and send results back so your computer combines them into one answer.

**The simple conclusion — "Split the job, not the brain":**

1. **Run on your own computer first** (within your resource limit) for quick chats and step-by-step thinking.
2. **Split the *job* into smaller independent pieces** (scatter-gather) and send each piece to another computer that already holds a **full model** — this is the best way to get real speedups and survive dropped connections.
3. **Split the *model's layers* across computers only as a last-resort memory trick** — when a model is too big to fit on any single machine, the connection is fast/low-latency, and you trust the other machines. **Splitting a model across home internet will not make a single reply faster.**

---

## 2. How Mesh-LLM Works (Our Starting Idea)

We audited [`Mesh-LLM/mesh-llm`](https://github.com/Mesh-LLM/mesh-llm) (commit `1bb1f309`) and its inference engine [`Mesh-LLM/skippy`](https://github.com/Mesh-LLM/skippy) (pinned at `8bef50f9`):

- **Two parts:**
  - **Mesh** handles finding peers, secure connections (using **iroh** / QUIC with automatic hole punching and encrypted relay fallback), invite tokens for private groups, Nostr discovery for public groups, and routing requests.
  - **Skippy** (built on a modified `llama.cpp`) runs models locally, serves an OpenAI-compatible API (`http://localhost:9337/v1`), and handles **layer splitting** across machines using small per-layer weight packages (`model-package.json`).
- **Rule of thumb:** Mesh-LLM tries to run locally or on a single peer holding the full model *first*. It only splits layers across machines when no single machine can fit the model.
- **Important corrections we found in the actual code & docs:**
  - **Old speed numbers were Wi-Fi, not internet:** The often-quoted `68 → 21 → 12–13 tokens/sec` drop was measured on **local Wi-Fi** with an older engine (`GLM-4.7-Flash Q4`, M4 Max + Mac mini M4), not across different ISPs (`docs/BENCHMARKS.md`). Its actual cross-network example (~20 ms delay, Sydney–Queensland) ran at **10–25 tok/s**.
  - **The 80 ms delay cutoff isn't enforced in code:** `DESIGN.md` says splits filter out peers over `80 ms` round-trip delay, but tests in `split_readiness.rs` (`split_readiness_does_not_gate_on_transport_path_or_rtt`) explicitly allow high-delay paths. We should enforce a real cutoff ourselves.
  - **MoA plugin exists, but it's not task splitting:** `Mesh-LLM/moa-plugin` sends the **exact same prompt** to several models and picks/combines answers (non-streaming text only, off by default). It does not break a big job into different subtasks.
  - **No automatic receipt checks for Qwen4:** Skippy can audit 4 sampled layers on normal models to check that a peer used the claimed weights/quantization, but `docs/RECEIPTS.md` disables receipts for **hybrid models** (models with recurrent memory layers like Qwen4). Even where receipts exist, they do **not** hide prompts from peers.
  - **Qwen4 split parity isn't proven on Mesh-LLM's pinned Skippy:** Skippy's `Qwen4Exp` test fixture checks `Qwen3.8-Flash-Next` (48 layers, no multi-token prediction head), not `Qwen4-35B-A3B`. A closed PR (`#340`) hit a split-planning error on `cache_idx_k_l40`.

---

## 3. Why Splitting One Model Over Home Internet Is Slow

Imagine writing a sentence one word at a time where 4 friends on different home Wi-Fi networks each hold a different chapter of the dictionary. For **every single word**, you have to message Friend 1, wait for their reply, message Friend 2, wait, message Friend 3, wait, message Friend 4, wait — before you can even start the next word.

Even with fast computers, **waiting on the network dominates**:

- **Simple formula (estimate):**  
  `time per token = compute + (stages × RTT / 2) + (data sent / upload speed)`
- **Adding more laptops cannot beat one fast machine for a single reply.**
- **What real tests showed:**
  - **Petals** (arXiv:2312.08361) ran `BLOOM-176B` across 14 real internet servers at **0.83 steps/sec** (0.79 at length 2048). Latency mattered much more than raw bandwidth.
  - **Prima.cpp** (ICLR 2026, arXiv:2504.08791) pooled 4 mixed home devices on **local Wi-Fi** (3–7 ms delay, 320–610 Mbps): `Llama-3-70B Q4K` ran at **674 ms/token (~1.5 tok/s)** — usable only for background jobs, not live chat. Raising delay from 100 ms to 200 ms slowed it by another **68%** (Fig. 19).
  - **Tensor parallelism is far worse on home links:** It sends partial numbers back and forth **twice per layer** (~64–160 round trips per word). In Prima.cpp Table 4, `distributed-llama` (tensor parallel) ran `Llama 8B` at **1,150 ms/token** on Wi-Fi vs **15 ms/token** on one machine.
  - **WAN lookahead split** (arXiv:2602.16760) got **8.7–9.3 tok/s** on `Mistral 7B` over ~80 ms emulated WAN vs ~39 tok/s on a single RTX 3090.
  - **InferSlice** (arXiv:2610.32638) split `GPT-OSS-20B` across 2 telco WAN nodes: median time to first token rose from **85 ms** (solo) to **150 / 221 / 364 ms** at 9 / 18 / 33 ms RTT, cutting queue-free capacity to **59% / 35% / 19%**.
  - **DGX Spark study** (new finding, arXiv:2611.20289): Even on super-fast 200 GbE datacenter links, running **2 full copies (replicas)** beat pipeline splitting (`PP=2` topped out at **0.92×** of replicas) and beat tensor splitting on **11 of 13 models** at high concurrency (`c=64`).
  - **Remote speculative decoding doesn't save high-latency chat:** A small helper model on one machine drafting guesses for a big model on another loses to keeping both on the **same machine** once round-trip delay passes drafting time (~50–60 ms in surveyed systems, arXiv:2606.25091).

**If you ever *must* split a model for RAM:** use **consecutive layer groups (pipeline splitting)**, keep the **fewest machines possible (2–4)**, and use **speed-aware placement** — `Prima.cpp`'s Halda scheduler dropped 70B from `20,848 ms/tok → 674 ms/tok`, and `Kafila` (arXiv:2609.34045) cut the slowest stage by up to **5.2×** compared to equal splits.

---

## 4. When "Split the Job" (Scatter-Gather) Actually Wins

Instead of sending tiny brain signals back and forth for every word, your computer sends **one whole subtask in plain text** (say, "summarize chapter 3 of this document"), each peer runs a full model, and your computer combines the replies.

### Comparison at a glance

| Feature | Split the model (layers) | Split the job (scatter-gather) | Hybrid (Recommended) |
|---|---|---|---|
| Network trips | Every single word | Once per subtask | Mostly once per subtask |
| Data sent (1k in, 3k out, Qwen4 BF16, estimate) | **~65 MB per cut** | **~34 KB** (~1,000×+ less) | Close to scatter |
| Peer needs | Part of the model | A full model | Either |
| If a peer drops out | Stalls the whole reply | Redo just that piece | Redo, or finish locally |
| What peers see | Math signals (still leaks prompt!) | Plain text of their piece | Depends on route |
| Best for | Models too big for 1 machine | Long docs, multi-part tasks, coding retries | Everyday mixed use |

### Home-internet speed estimate (not yet measured)

*Assumptions:* 50 Mbps upload; local node = 40 tok/s uncapped, 20 tok/s capped; 4 peers at 20 tok/s; 1.5× extra tokens for splitting/combining; local node rewrites 30% of output.

| Workload (seconds total at 30 / 80 / 150 ms RTT) | Capped local alone | 2-way model split | Scatter to 4 peers |
|---|---|---|---|
| Short chat (500 in, 300 out) | **16 s** | 19 / 34 / 55 s | 20 s (slower!) |
| Long answer (1,000 in, 3,000 out) | 152 s | 177 / 327 / 537 s | **~120 s** |
| Long document (60,000 in, 1,000 out) | 170 s | 275 / 325 / 395 s | **~76 s** |

- **Key myth-bust:** Scatter-gather is **~1–5× faster** than a 2-way model split here — **not 10×–100×**. It *is* **1,000×+ lighter** on bytes and round trips.
- **Short chats are faster locally** (0.8× when scattered). Only scatter when the job is big enough to pay back the coordination overhead.
- **Warning on weak planners:** In **MinionS** (arXiv:2502.15964), small 8B workers kept **97.9%** of GPT-4o's quality when planned by GPT-4o — but when the planner itself was weak (GPT-3.5 planning for 3B workers), quality plunged from **0.70 → 0.22**. We still need to test how well Qwen4 plans its own subtasks.
- **Helpful patterns from research:**
  - **Recursive Language Models** (arXiv:2512.24601) — handle inputs up to 100× context size.
  - **LLMCompiler** (arXiv:2312.04511) — dependency-aware parallel subtask scheduler (up to 3.7× lower latency than ReAct).
  - **Skeleton-of-Thought** (arXiv:2307.15337) — draft outline, write points in parallel (up to 2.39× faster, weaker on math/code).
  - **Self-Consistency** (arXiv:2203.11171) & **Large Language Monkeys** (arXiv:2407.21787) — run multiple attempts in parallel and pick with a checker/tests (`SWE-bench Lite`: 15.9% → 56% with 250 samples).
  - **Self-MoA** (arXiv:2502.00674) — multiple samples from one strong model beat **Mixture-of-Agents** (arXiv:2406.04692) by 6.6%.
  - **RouteLLM** (arXiv:2406.18665), **AutoMix** (arXiv:2310.12963), **FrugalGPT** (arXiv:2305.05176) — try small/local first, escalate only when needed.
  - **Tree/Graph of Thoughts** (arXiv:2305.10601, arXiv:2308.09687) — parallel branching in rounds.
  - **Chain-of-Agents** (arXiv:2406.02818) — good accuracy on long text (+10%), but runs sequentially so little speedup.
- **Smart pool routing (new findings):** Don't use round-robin or queue length. **BEAR** (arXiv:2607.18253) and **GORGO** (arXiv:2602.11688v3) route by **predicted completion time** (`RTT + queue + uncached prompt prefill`), cutting p95 delays by 14–31%. **SGLang** (arXiv:2312.07104) gives up to 6.4× throughput by reusing shared prompt prefixes. **Nightjar** (arXiv:2512.22420) warns that fixed speculative decoding helps at low load (+15.5%) but *hurts* at high load (−30.25%).

---

## 5. What We Learned About Qwen4-35B-A3B

Verified from Hugging Face `config.json`, model card, HF blog, `transformers`, `vLLM`, and `SGLang` source:

- **Structure:** 40 layers in a 3:1 repeating pattern (`10 × [3 Gated DeltaNet + 1 Qwen Sparse Attention]`). Mixture-of-Experts with **256 routed experts** (8 active + 1 shared per token). Hidden size = `2,048` with **4 residual streams**.
- **Size:** ~35B main weights (~3.8B active per token) + **~20.5B Per-Layer N-gram Embedding (PLE)** lookup table (layer 2 only) + **~2B Multi-Token Prediction (MTP)** layer ≈ **56–57B total params**. Context window: **1,048,576 tokens** (1M).
- **Won't fit safely on a normal 16 GB RAM laptop (new finding by Rishi's team):**  
  Even with Unsloth's 2-shard split keeping the PLE/engram table on SSD:
  - Shard 1 (trunk + MTP): **~14.02 GB** (`UD-IQ2_S`) or **~16.16 GB** (`UD-Q2_K_XL`)
  - Shard 2 (PLE/engram table): **~11.52 GB** (`IQ4_NL`, ~21.8 GB Q8_0, ~41 GB BF16)
  - A 16 GB Windows/Linux laptop only leaves **~10.5–13 GB usable RAM** after the OS and normal apps — so Qwen4-35B-A3B belongs on **desktop GPUs (16–24+ GB VRAM) or 32 GB+ RAM machines**, not daily-driver 16 GB laptops.
- **Costly to split across a network:**
  - Every layer cut passes **4 × 2,048 × 2 bytes = 16 KiB per token** (BF16, before framing/sidebands).
  - Sending a **32,000-token prompt** across one cut sends **~512 MB** (~**84 seconds** on a 50 Mbps uplink per cut!). A 4,096-token prompt is 64 MiB (~27 s at 20 Mbps).
  - **Memory state stays on the owning machine:** Each DeltaNet layer holds a **2 MiB FP32 state matrix** (`32 V-heads × 128 × 128 × 4 bytes`) = **60 MiB/sequence** across 30 layers, plus convolution buffers (~64 KiB/layer) and QSA KV cache (~20 KiB/token + 640 B/token compressed keys — at 1M context that's ~20 GiB + 640 MiB!). Do **not** ship this state every word — keep it pinned on its stage, and replay/checkpoint only if a peer dies.
  - **Remote MoE experts don't work over WAN:** Sending 8 experts per layer separately across 40 layers would cost **2.5 MiB/token plus 40 waiting steps**.
- **Engine status (Dec 2026):** Runs in `transformers` 5.x, `llama.cpp` (PR #33626, GGUF quants exist, known ROCm/Vulkan/multi-GPU bugs still open), `vLLM`, `SGLang`, and `MLX` (4-bit artifacts exist; `mlx-lm` PR #2140 was open). `Qwen4-Max` is **2.4T total / 71B active** (Alibaba press release; internals gated).

---

## 6. Practical Model Tiers (New Findings for 16 GB Laptops)

Because most friends' laptops have **16 GB RAM** (and no big GPU), Rishi Ark's team mapped out what actually fits and runs well — **no splitting needed**:

| Machine Tier | Usable Memory | Practical Models (Q4/Q5) | Role in the Pool |
|---|---|---|---|
| **16 GB Laptop (CPU)** | ~10.5–13 GB | **4B–12B dense** (`Qwen3-4B`, `Qwen3-8B`, `Qwen3.5-9B`, `Gemma 4 12B`) or **small MoE** (`MiniCPM5-15B-A2.5B` at ~9.12 GB Q4, *untested*) | Parallel worker replicas (cap context 8–16K or quantize KV cache) |
| **Desktop GPU (12–24+ GB VRAM)** | 12–24+ GB fast VRAM | **20B–35B MoE** (`gpt-oss-20b`, `Qwen3-30B-A3B`, `Qwen4-35B-A3B`) | Main planner, fast single replies, heavy document reading |
| **Split-only fallback** | Combined RAM | **70B dense / >40B MoE** across 2–4 fast wired peers | Rare background jobs only (~1–3 tok/s, non-private prompts) |

- **Why small modern models are surprisingly good:** 2025–2026 8B–12B models match or beat older 30B–32B models on many benchmarks (`Qwen3-8B ≈ R1-Distill-32B` in arXiv:2505.09388; `Qwen3.5-9B` HF card reports MMLU-Pro 82.5 / GPQA 81.7; `Gemma 4 12B` tracks close to `Gemma 4 26B-A4B`). 4-bit 8B–12B models almost always beat 2-bit giants on laptops.
- **CPU speed is limited by RAM bandwidth:** On DDR4 laptops, rough expected speeds (*untested locally*) are ~10–20 tok/s (4B), ~5–10 tok/s (8B), ~3–6 tok/s (14B), ~10–18 tok/s (small 3B-active MoE), and ~1.5–2 tok/s (dense 32B).
  - **Physics check (verification pass, Dec 2026):** decode tok/s can't exceed `RAM bandwidth ÷ bytes of weights read per token`. Dual-channel DDR4-3200 is ~51.2 GB/s theoretical and DDR5-5600 ~89.6 GB/s. So the top of the 14B range (~6 tok/s) is above the DDR4-3200 ceiling (~5.7 tok/s), and some published "laptop" numbers turned out to be desktops or impossible (one implied ~139 GB/s). Treat these ranges as upper bounds until Phase 0 measures our own machines.
  - **KV cache also eats RAM:** at f16, an 8B dense model needs ~1.1 GiB at 8K context and ~4.5 GiB at 32K. 12B + 32K needs a q8/q4 KV cache. Hybrid-attention models (Qwen3.5, Gemma 4) cut KV memory 5–10×.

---

## 7. Real Home Internet Reality (New Findings + Networking)

- **Direct connections work ~half to ~70% of the time without IPv6:**
  - Real-world measurement (IMC 2026, arXiv:2604.12484): once two peers reach a relay, UDP/TCP hole punching succeeds **70% ± 7.1%** of the time (roughly **~50% end-to-end** after earlier step failures). *("Hole Punching in the Wild" was a 2023 FOSDEM talk, not a paper.)*
  - **CGNAT** (shared ISP IP addresses) is used by ~17–18% of non-cellular ISPs and **>90% of cellular ISPs** (arXiv:1605.05606). On US home ISPs checked Oct 2026, only 13 of 41 gave a public IPv4 by default (`cgnat.wtf`).
  - **IPv6 is a huge win (new finding):** When **both** peers have native IPv6, they bypass IPv4 NAT/CGNAT and connect directly (`Tailscale #23204`).
  - Vendor claims: **iroh** claims ~90% direct and **Tailscale** claims >90% direct (internal metrics, no public datasets). **iroh** is still our top transport choice: QUIC encryption, built-in relays, and already used by Mesh-LLM.
- **Distance on a map does NOT predict delay (new finding):**
  - **ISP tromboning:** Traffic between two neighbors on different ISPs can detour through another city (e.g., San Diego traffic routing via Los Angeles, arXiv:2306.15174; Chicago 99-home study shows spikes track the ISP, not distance, arXiv:2602.03965v1).
  - **Bufferbloat (loaded lag):** From *SnailLoad* (USENIX Security 2024): idle vs busy ping jumped **14.7 → 522 ms** on ADSL, **53 → 322 ms** on LTE, **8.5 → 40 ms** on fiber, **22 → 27 ms** on cable. Fixed wireless jumped **37 → 415 ms** under upload (CRTC 2024).
  - **Wi-Fi lag tax:** RTINGS (2025–2026) measured Wi-Fi adding **6–13 ms median delay + 1–10 ms jitter**, with periodic spikes every ~3 minutes from background channel scanning. Ethernet stayed flat (~1–2 ms).
- **Relay cost:** Relayed subtask text costs basically **$0**. A single 2-way Qwen4 BF16 split at 20 tok/s uses **~1.18 GB/hr (~$0.11/hr** at iroh's $0.09/GB overage past 100 GB; shared relay $19/mo, 5 MB/s limit). A 32k prompt through a 5 MB/s relay takes **~105 s**.
- **Never expose raw `llama.cpp` RPC to the internet (new finding):** Its official README warns it is *"fragile and insecure"*. Always wrap peer traffic in authenticated, encrypted tunnels (`iroh`/QUIC or WireGuard/Tailscale) and check model **SHA-256 hashes** before loading.
- **Compression:** Tools like **CacheGen** (3.5–4.3×, arXiv:2310.07240), **KIVI** (2-bit, arXiv:2402.02750), **KVQuant** (3-bit, arXiv:2401.18079), and **LMCache** (arXiv:2510.09665) help **long prompts, slow uploads, and relay bills**, not per-word latency (where ping dominates). None has been tested on Qwen4 yet.

---

## 8. Privacy, Security & Checking Peers' Work

- **Splitting a model does NOT protect privacy:**
  - Published attacks recovered **88.4%** (IEEE S&P 2025, arXiv:2503.09022) and **>90%** (CCS 2025, arXiv:2503.09291) of prompt words from intermediate activations.
  - Scrambling activations doesn't fix it: **PairLens** (arXiv:2612.24450) recovered **63.2–97.2%** of tokens from linearly obfuscated states; **SpliTEE** (arXiv:2609.15039) recovered 80% from unmasked states.
- **Consumer hardware has no usable privacy enclave:**
  - **Intel SGX** was dropped from consumer Core CPUs (11th gen+) and is being phased out; **Intel TDX** is Xeon-only; **AMD SEV-SNP** is EPYC-only; **NVIDIA Confidential Computing** is datacenter/RTX PRO only (no GeForce cards).
  - **FHE / MPC** (computing on encrypted numbers) is far too slow for interactive chat right now.
  - **Zero-knowledge proofs** still take **99–713 seconds per batch** for 30–32B models on a workstation GPU (arXiv:2612.01392).
- **Practical safety rule:** Start with an **invite-only friend mesh**. If you ever allow strangers, send **only non-sensitive subtasks**, treat all peer replies as **untrusted text** (never let a peer reply trigger tools or commands), and verify work probabilistically:
  - **Don't expect exact word-for-word matches:** Different GPUs and batch sizes change rounding (arXiv:2506.09501).
  - **Use BOINC-style spot checks:** Double-check new peers often, check trusted peers less often.
  - **TOPLOC** (arXiv:2501.16007): 258 bytes per 32 tokens, ~25× cheaper to check than re-run (doesn't stop cheaper-model substitution during decoding by itself).
  - **Verde** (arXiv:2502.19405): Guarantees the right answer if at least one provider is honest.
  - **Watch out for fake GPUs & gaming:** `io.net` reported **~1.8M fake GPUs**, and Bittensor rewards followed stake more than quality (arXiv:2507.02951). **Reward verified work, never claimed specs.**

---

## 9. Limiting Resource Usage on Your Own Machine

- **CPU:** Hard limits work cleanly on Linux (`cgroups cpu.max`) and Windows (`Job Objects`). macOS only adjusts priority (`taskpolicy`).
- **RAM / VRAM:** `llama.cpp` can limit GPU layers (`--n-gpu-layers`), context size, and reserve free VRAM (`--fit-target`).
- **GPU compute %:** There is **no cross-platform hard cap** on consumer GPUs (no MIG on GeForce, no CUDA MPS on Windows, no Apple Silicon GPU quota). The practical approach is **self-throttling**: pause between batches/requests and check GPU temperature/load.
- **Don't trust "idle detection" alone:** BOINC sometimes ran GPU work while users were watching movies (arXiv:1903.01699). Offer an explicit user budget + pause toggle.

---

## 10. What "Faster" Means for the Pool (Q1)

"Faster" covers two different goals, and the pool serves them in different ways:

- **One reply sooner (latency).** This is set by the one machine that runs the model: its engine speed, prefix caching, and speculative decoding *on that same machine*. More laptops never shorten one reply. The pool's only latency win is **sending your request to a faster machine than your own**.
- **More people served at once (throughput).** This is where extra machines pay off. Each machine runs a full copy of the model, and a router sends each request to the machine that will finish it first.
- **What users actually need (verified):** chat apps target time-to-first-token of 0.125–7.5 s and 30–200 ms per token (15–33 tok/s), and people read at only ~4–5 tok/s. One 80 ms WAN round trip already costs more than a chat token budget. So a laptop's own 5–20 tok/s is "good enough" for chat; the pool's job is **capacity and access to stronger machines**.
- **How existing pools behave:** AI Horde is throughput-first (one worker per request, nothing split). Petals splits only to run models too big for one machine. exo splits only over LAN/Thunderbolt.
- **Router rule:** predict completion time = `RTT + queued tokens ÷ node decode speed + uncached prompt ÷ node prefill speed`. Never route by round-robin or by free memory.

### Speculative decoding, the full picture

| Setup | Result | Use it? |
|---|---|---|
| Draft model + target on the **same laptop CPU** | 0.4–1.15× (draft competes for RAM bandwidth) | **No** |
| Draft-free n-gram / prompt lookup (llama.cpp `ngram` modes) | ~2.4× reported on repetitive code edits (*hardware not stated, untested on CPU*); little gain on open chat | **Try** for code-edit and RAG-with-quotes jobs only |
| Draft on a **GPU**, target on the CPU of the **same machine** | Dovetail 1.79–10.14×, SpecExec 10–18× | **Yes**, on GPU desktops |
| Draft and target on **different homes** (WAN) | Always loses to same-machine speculation for one reply above ~50–60 ms RTT | **No** |
| Built-in MTP heads (Qwen4, DeepSeek) | +23–71% on GPUs; **no CPU measurement found** | Measure in Phase 0 |

### Prefix-aware routing (reusing a cached prompt)

- SGLang's cache-aware router reached **1.9× throughput** on multi-GPU servers; Preble reports large latency wins against unnamed baselines.
- **On home links it is a tie-breaker only.** A busy node with a warm cache wins only if its queue is shorter than `prefix length ÷ idle node's prefill speed` (minus overhead). At 300 tok/s prefill that is ~3 s of queue for a 2K prefix and ~23 s for 8K.
- **Never ship a KV cache over a home uplink.** For Qwen3-8B the KV cache is ~147 KB per token, so an 8K prefix is ~1.2 GB: **~293 s at 33 Mbps vs ~27 s to recompute** locally at 300 tok/s. Shipping only wins on 59–354 Mbit/s links.

---

## 11. Engine: How Much Faster Than llama.cpp Can We Be? (Q4)

All gains are versus **today's upstream llama.cpp** and come from other people's hardware. They must be re-measured on our laptops (Phase 0).

- **The famous "1.24–2.15× decode" for ik_llama.cpp is from dual AVX-512 Xeon servers.** On AVX2 laptop-class chips (Ryzen 5600G, i7-13700H, Ryzen 9955HX3D), ik_llama.cpp gives **~1.5–3.4× prefill but only ~1.05–1.5× decode** (verified). The Xeon test server also had only 4 of 6 memory channels filled.
- **Dense decode is already near the hardware limit:** stock llama.cpp CPU decode runs at **~70–91% of achievable RAM read bandwidth**. A custom engine has ~10–30% decode headroom on dense models, more on MoE (MoE paths sit ~56–61%).
- **Where the real headroom is, ranked:**
  1. **Prefill GEMM + weight repacking:** 1.5–3.4×. Some of this (tinyBLAS) is already upstream.
  2. **Intel hybrid P/E-core placement + OpenMP tuning:** up to ~2× decode on hybrid laptops; +25% from OpenMP alone (llama.cpp PRs #32147/#34600 are still unmerged, so a fork can ship them).
  3. **MoE expert scheduling / caching:** +13–26% decode, up to ~2× on big MoE.
  4. **Built-in GPU for prefill:** iGPU pp512 is **2–7.7× faster than the CPU** on Radeon 780M/890M and Intel Arc 140V/155H. **Decode is not automatically faster on the iGPU**: the CPU wins on 890M at short context, and the iGPU wins on 780M MoE (~+40%) and Arc 140V 4B (+10–15%). Stock llama.cpp has no prefill-on-GPU, decode-on-CPU scheduler, and forks that try it show small or negative gains on laptops.
  5. **Low-bit LUT kernels (T-MAC):** on a 4-core x86 laptop, **1.43× at 4-bit and 2.24× at 2-bit**, but against a May 2024 llama.cpp. The edge over current llama.cpp is **unmeasured**. (An earlier "no gain at 4-bit" finding was marked dead.)
- **Laptop NPUs are optional, not a target.** AMD XDNA2 runs LLMs via FastFlowLM, and Intel NPUs via OpenVINO GenAI (Lunar/Panther Lake only). Both work on Windows and Linux, but with static shapes (~1024-token prompt default) and **no verified prefill numbers for any 4B–12B model**. On a Ryzen AI 7 350 with Gemma3-4B, NPU decode ≈ iGPU at 1K context (18.2 vs 18.6 tok/s) and much better at 128K (11.2 vs 1.9). The Intel NPU Acceleration Library was archived in April 2025, and **IPEX-LLM was archived in January 2026** with a security advisory.
- **Windows vs Linux:** on Windows Intel hybrid laptops, threads landing on E-cores degrade decode by **~2×**; `--cpu-mask` / P-core pinning recovers it. On Linux, llama.cpp's default thread picker already skips E-cores. Defender real-time scanning slows loading of 4–12 GB weight files. Large pages give little on 16 GB consumer machines.
- **Assembly:** no evidence that hand-written assembly beats well-tuned intrinsics by more than ~10–15% on the same algorithm. The wins come from data layout, quantisation and algorithms. **Use intrinsics** so one codebase builds with MSVC and GCC/Clang.
- **Realistic target for our fork:** **~1.5–3× prefill, ~1.1–1.5× dense decode, ~1.3–2× MoE decode, up to ~2× on Windows hybrid laptops**, plus iGPU prefill where present.

---

## 12. New Model Families and Engine Support

The pool must handle "many and new models", not only Qwen, so engine support speed matters:

- **Hybrid SSM / DeltaNet models land in llama.cpp months late.** Qwen3-Next was supported by SGLang and vLLM within a day (Sept 2025), but llama.cpp took **~11 weeks** (PR #16095 merged 2025-11-28; the `GATED_DELTA_NET` ggml op came in March 2026). Even then, CPU decode of qwen3next-80B was **11.76 vs 63.10 tok/s** for a similar-size classic MoE on the same EPYC. ik_llama.cpp's fused delta-net op later gave 3.06×/4.2× over mainline.
- **Diffusion LLMs:** llama.cpp added Dream, LLaDA-8B, LLaDA-MoE and RND1 in 2025. DiffusionGemma was still a draft PR in Dec 2026. The fastest diffusion models (Mercury, Seed Diffusion) have no open weights.
- **New MoE "memory" designs** (engram / conditional lookup tables, like Qwen4's PLE) shift memory from compute weights to big lookup tables that can live on SSD. Plan for **"weights + lookup table"** as two separately placed pieces.
- **CPU instruction sets in the pool:** AVX2 is the safe x86 baseline. Intel client chips (Raptor Lake, Core Ultra) have no AVX-512, while AMD Zen 4/5 do. Arm laptops: Apple M1 has DotProd only, M4 adds SME/SME2, and Snapdragon X has no SVE. The engine needs runtime dispatch per chip.

---

## 13. Laptops Coming and Going, and Getting Models onto Them

- **Failover:** the router detects a dead node by heartbeat (Superfluid uses a 5 s beat / 30 s silence) and **resends prompt + tokens already delivered** to another replica. The user keeps what they've seen. A naive prompt-only retry contradicted shown text in 25/30 vLLM trials (preprint). The continuation may differ slightly from what the dead node would have written.
- **Thermals:** a fanless laptop's sustained speed fell to ~70–77% (M5 Air, mostly prefill). **Route by measured speed, not spec sheets.**
- **Lid close / sleep:** listen for suspend events and drain work first. **A Windows app cannot block lid-close sleep**, so expect abrupt exits.
- **Downloading models:** at a typical ~33.9 Mbps, a **10 GB model takes ~39 min** from Hugging Face. Home peers on other ISPs are no faster, so **P2P is a fallback, not the default**.
- **Recommended weight design:**
  1. A signed, git-pinned manifest (repo, commit, file, size, SHA-256).
  2. Each node downloads from Hugging Face with the normal client (Xet chunk dedup comes free; don't build deltas).
  3. Fallback order: LAN peer, then internet peer (iroh-blobs if we run iroh, else BitTorrent v2), **only for files in the manifest**.
  4. **Verify SHA-256 before llama.cpp opens the file.** Accept GGUF/safetensors only, never pickle, and keep llama.cpp patched (GGUF parser CVEs exist).
  5. A user-set disk cap plus minimum free space; keep the current model plus at most one staged; resume partial downloads; download on AC power and unmetered links.
- **SSD wear:** read-only `mmap` of weights doesn't wear the SSD; swapping does. Size models so nodes never swap.
- **Don't saturate the uplink while serving:** a model download can push home RTT from ~20 ms to hundreds of ms (bufferbloat, §7). Rate-limit transfers on serving nodes.

---

## 14. Model Licences When Strangers Serve the Model

*Our reading of the licence texts, not legal advice. Verified against the licence files, Dec 2026.*

| Model family | Licence | Serving to strangers |
|---|---|---|
| Qwen3 family (dense + MoE) | Apache-2.0 | Allowed; pass the licence on with weight copies |
| Gemma 4 | Apache-2.0 | Allowed |
| Gemma 3 | Gemma Terms of Use | Allowed, but serving counts as distribution: users must be bound by Google's use policy and given the terms |
| Llama 3 / 3.x | Llama Community License | Allowed if we pass the agreement on, show "Built with Meta Llama 3" and apply Meta's use policy to requests |
| Mistral Small 4 / Large 3 / Ministral 3 | Apache-2.0 | Allowed |
| Mistral Large 4 | Mistral licence | Commercial model-as-a-service use needs a separate licence, and a stranger pool likely counts |
| Mistral 5 preview / research-licence models | Restricted | Not for a stranger pool |

**Rule for v1:** the stranger tier serves an **Apache-2.0 allowlist** only. GDPR note: routing other people's prompts to strangers in the EU makes the pool a processor of personal data, while purely household/friends use is exempt. That is one more reason for friends-only v1.

---

## 15. Build vs Reuse: What Already Exists (Dec 2026)

| System | Across home ISPs? | Win + Linux CPU laptops | Trust for strangers | License | What we'd reuse |
|---|---|---|---|---|---|
| **Mesh-LLM** (+ Skippy) | Yes (iroh QUIC + relays) | Yes | Public/private meshes; **no prompt privacy**; receipts skip hybrid models | Apache-2.0 | Whole system as a trial base, networking |
| **SwarmLLM** (new) | Yes (libp2p hole punch + relays) | Yes | Public swarm warns "partly private" | MIT/Apache | Benchmark rival; own CPU kernels (claims ~1.2× decode on one small model, unverified) |
| **LocalAI** federation | Yes (invite pairing, hole punch, relay) | Linux yes, Windows experimental | Paired devices only | MIT | Router ideas for a friends-only pool |
| **llama.cpp / ik_llama.cpp** | No (RPC is insecure) | Yes | API key on server only | MIT | **The engine** |
| exo / Petals / Parallax / GPUStack / prima.cpp / distributed-llama | Mostly LAN-only or GPU/Linux-only | Partly | None | MIT/Apache | Ideas only |
| AI Horde | Yes (workers pull jobs) | Via KoboldCpp | Built for strangers; workers see prompts | **AGPL** (don't copy code) | Protocol ideas, kudos-style credits |

- **No system meets all our requirements.** Missing everywhere: measured speed on CPU laptops across ISPs, prompt privacy from strangers, an enforced public/private job class for mixed friends + strangers, and laptop churn handling.
- **Reuse:** llama.cpp / ik_llama.cpp (engine), iroh or an existing mesh (NAT traversal and relays; iroh shared relay $19/month).
- **Build:** the router (completion-time prediction + failover), trust tiers, job classes, churn handling, and kernel work only where our own profiling shows a gain.
- **Don't copy:** AGPL (AI Horde) or non-commercial (Kafila) code.

---

## 16. Recommended Plan (Simple 4-Step Architecture)

1. **Start invite-only on `iroh` (QUIC + relays + IPv6 preference).** Never expose raw RPC ports. Verify model file hashes (`SHA-256`).
2. **Put a local-first smart router in front.** Predict completion time (`RTT + queue + prefill + decode`) instead of using round-robin. Keep short/private tasks local.
3. **Run full-model replicas & scatter independent subtasks.** Desktop GPUs run `Qwen4-35B-A3B` (planner + heavy work); 16 GB laptops run strong 4B–12B dense or small MoE workers (`Qwen3.5-9B`, `Gemma 4 12B`, `MiniCPM5-15B-A2.5B` once tested). Treat all peer replies as untrusted data.
4. **Add pipeline splitting only later as an optional fallback** — strictly for models that fit nowhere else, across 2–4 fastest wired/trusted peers, with an **enforced RTT gate** (don't copy Mesh-LLM's unenforced 80 ms doc) and resident state pinning + replay on failure.

### Phase 0 — measurement week (no production code; installs need the team's go-ahead)

Hardware: 2 laptops on **2 different ISPs** (ideally one Windows, one Linux), plus 1 GPU desktop if available. Same GGUF files on every machine.

1. **Network (day 1):**
   - 500+ pings each way, recording p50/p95/p99 and jitter, **idle and while `iperf3` saturates the uplink** (bufferbloat).
   - Ethernet vs 5 GHz Wi-Fi.
   - Do both ends have native IPv6? Is the path direct or relayed (`tailscale ping` / iroh)?
   - `iperf3` up/down, 30 s each way.
2. **One machine at a time (day 2):**
   - `llama-bench` upstream vs `ik_llama.cpp` on 4B, 8B and 12B Q4_K_M (`pp512`, `pp2048`, `tg128`, depth 4096), both run orders.
   - All threads vs P-cores only on Windows Intel hybrid laptops.
   - Vulkan iGPU prefill where present.
   - A 10-minute sustained decode, sampling every 30 s for thermals.
   - Peak RAM at 8K context. Qwen4-35B-A3B `UD-IQ2_S` as a stretch test only.
   - Local capped vs uncapped speed and RAM/VRAM headroom.
3. **Pool trial (days 3–5):**
   - A private **Mesh-LLM** mesh with the same Q4 8B model on both laptops.
   - Send 1, 2 and 4 concurrent requests and record time-to-first-token, tok/s and spread across nodes.
   - **Close a lid / drop Wi-Fi mid-reply** and record what happens.
   - Repeat on **SwarmLLM**.
   - Baseline: `llama-server` on each laptop over Tailscale.
4. **Qwen4 as task planner (day 6):** can Qwen4 (on the GPU desktop) split a real job into clean subtasks for 4B–12B peers without losing accuracy (unlike MinionS, which used GPT-4o)?
5. **Decide (day 7) with these pass marks:**

| Gate | Pass mark | If it fails |
|---|---|---|
| G1 Replica throughput | 2 laptops serve **≥1.7×** one laptop's throughput at 2 concurrent requests | Investigate the router/network before anything else |
| G2 Network cost to first token | Added p95 ≤ ~150 ms idle; ≤ ~500 ms under load | Add uplink shaping (e.g. SQM/CAKE) and never move bulk data on serving nodes |
| G3 Engine fork | ik_llama.cpp ≥1.3× decode **or** ≥1.8× prefill on our laptops | Stay on upstream llama.cpp; focus on Windows thread placement + iGPU prefill |
| G4 Direct connections | ≥50% of our pairs connect directly | Budget a relay from day one ($19/month shared iroh relay) |
| G5 Existing system good enough | Mesh-LLM or SwarmLLM passes G1/G2 and survives lid-close | Build v1 **on top of it** (router + trust tiers). Otherwise build our own on iroh + llama.cpp |

### Phase 1 — v1 (the "part 2" build): friends-only replica pool

- **In:**
  - Invite-only mesh (iroh QUIC + relays, IPv6 preferred).
  - Full replicas on every node, with the engine as-is (upstream or ik_llama.cpp per G3).
  - A **completion-time router** with heartbeat failover that replays delivered tokens.
  - Per-node resource caps and a pause toggle.
  - A pinned-hash model manifest.
  - An OpenAI-compatible API.
  - Logging of real latency, throughput and churn.
- **Out:** model splitting, strangers, custom kernels, speculative decoding over WAN, KV-cache shipping.

### Phase 2 — speed work, driven by Phase 0/1 profiles

- Windows P/E-core thread policy.
- Prefill repacking/GEMM kernels.
- Vulkan iGPU prefill.
- MoE expert cache.
- Same-machine speculative decoding on GPU desktops; n-gram lookup for code-edit jobs.
- Scatter-gather for big, splittable jobs (§4).

### Phase 3 — opening up

- A strangers tier with **public jobs only**, an Apache-2.0 model allowlist, TOPLOC-style spot checks and earned credits.
- Optional pipeline splitting for oversized models across 2–4 fast, trusted, wired peers, with an **enforced RTT gate**.

---

## 17. Can We Do What OpenAI Does, But Across Multiple Peers? (Streaming & State Blobs)

A natural question: *OpenAI takes tokens, sends back a stream of "blobs" that your app interprets into text — can we route to **multiple** peers the same way?*

**Short answer: Yes, if each peer handles a whole reply or an independent piece of one.** Merging **one reply word by word** from several home computers is possible, but slow. *(Nothing in this section has been measured on home internet yet.)*

### What OpenAI actually sends and receives
- **You send plain text, and the server turns it into tokens (verified).** Chat and Responses requests do not accept token IDs (only the older Completions and Embeddings endpoints do).
- **You receive readable text events, not model internals (verified).** A typical streaming event is `response.output_text.delta`, carrying a small chunk of text. Audio and token probabilities are optional extras.
- **There is one real opaque "blob": `encrypted_content` (verified).** It stores the model's hidden reasoning. Your app saves it and sends it back next turn; OpenAI decrypts it in memory and discards it, allowing stateless routing across servers. It only works within one model family.
- **Sending token IDs adds no privacy.** Because the tokenizer is public, any peer can convert IDs straight back into text.

### Five ways to stream from multiple peers

| Pattern | Data per token, per peer | If one peer is slow | Tokenizer rule | Works on home internet? |
|---|---|---|---|---|
| **1. Whole requests to different peers** | ~4 B text (~220 B with streaming framing) | Delays only its own request | Any | **Yes — best start** |
| **2. Subtasks or full answers, merged locally** | Same as #1 | Merge waits for slowest (unless you set a cutoff) | Any | **Yes, if pieces are independent** |
| **3. Merging next-word probabilities** | **496,640 B** full; up to **384 B** top-64 | Delays *every single word* | Must match or be mapped | **Poor fit** |
| **4. Peers drafting guesses for another to check** | Small | Delays every check | Normally shared | **No** for speeding up one reply (loses past ~50–60 ms RTT) |
| **5. Streaming model internals (cache or layer outputs)** | ~16–20 KiB | Stalls the whole reply | Same model / close relative | **Only if a model won't fit one laptop** |

- **Why #3 (word-by-word merging) is slow (estimate):** Ping dominates, not bandwidth. With 25 ms compute per word, the ceiling is roughly **18 / 9.5 / 5.7 tok/s** at 30 / 80 / 150 ms RTT. Waiting for the slowest of 4 peers cuts the 80 ms case to **~7.3 tok/s**. Sending full probabilities also needs **~40 Mbit/s upload per peer** at 10 tok/s.
- **Privacy:** Peers see the prompt text in patterns #1–#4, and recover much of it from internals in #5. Encrypted computation (FHE/MPC) is still far too slow (7.8 s/token or worse).

### Best idea to borrow from OpenAI: Client-held token log for failover
OpenAI's big trick is that **the client holds the conversation state**, not the server. We can copy that for flaky home laptops:

1. Peers stream back token IDs, and **your device appends them to its own log**.
2. If a peer drops mid-reply, your device sends **the prompt + tokens received so far** to a backup peer running the **same model, tokenizer, and chat template**.
3. The backup peer re-reads the conversation and continues.

- **Size win (estimate):** 8,000 tokens is **~32 kB** as token IDs (**~13 ms** on 20 Mbit/s upload) vs **~216 MiB** for Qwen4's internal state (**~91 s**).
- **Cost:** The backup peer must re-read those 8,000 tokens (**~27 s** at 300 tok/s prefill), so long chats pause briefly on failover.
- **Prior art (verified):** [Superfluid](https://arxiv.org/abs/2611.17753) keeps the log on a head machine instead of the client; all 61 and 52 in-flight replies finished after a machine was killed in its two test runs (on the authors' own machines).
- **When to encrypt/sign:** Only if the log is stored somewhere other than the client — and add a turn number so an old copy can't be replayed.

---

## 18. Finding a Performance Edge (Follow-up Research, Dec 29)

On a 16 GB laptop, writing speed is limited by **how many bytes of the model are read per token**. So we tested four ideas that read fewer bytes, then re-opened the sources behind ~46 board findings with separate checker agents (each result is posted next to the original as `-checked` or `-corrected`). **None of the four is a free 2× for v1; one (MTP heads) is worth building in.**

| Idea | Verdict | Key evidence (verified unless marked) |
|---|---|---|
| **1. Skip unneeded model parts (activation sparsity: TEAL, LaRoSA, TurboSparse)** | **No-go for v1** (maybe a far-future engine project) | Quality is fine at 25–40%: Llama-3-8B perplexity 5.87 → 5.94 / 6.21 / 6.67 at 25/40/50%; Qwen2.5-7B 6.85 → 6.93 / 7.20 / 7.81. **But speed needs new code we don't have:** with stock Q4_K blocks only **0.18–0.28%** of weight bytes can be skipped (SpQt; ~49% after a re-layout). TEAL's 1.53–1.8× is GPU fp16 only. llama.cpp's PowerInfer PR #4543 is still a draft; the only CPU prototype (Sieve) needs AVX-512 (2.25–2.89× on a 1.1B model, quality unmeasured). TurboSparse's 2.1–2.3× on an i9-14900HX laptop uses specially retrained models (~150B tokens). Realistic gain at usable quality: **~1.0–1.2×** (estimate). |
| **2. Smaller files (BitNet, QAT, 2–3-bit)** | **Use standard 4-bit of the best permissive model** | bitnet.cpp's 2.37–6.17× is measured **against llama.cpp fp16, not Q4**. Gemma 3 27B: normal Q4_K_XL 71.47 MMLU vs Google QAT 70.64. In llama.cpp's KLD table no 3-bit file beats a same-size 4-bit file of the same model; a bigger model at 3-bit gains only +1.2 MMLU for +34% disk. **Gemma 4 12B QAT Q4_0 is Apache-2.0** (7.20 GB, ~5% smaller than Q4_K_M). **Ternary Bonsai 8B** is 2.18 GB (avg 75.5 vs Qwen3-8B bf16 79.3), runs on upstream llama.cpp, x86 speed unmeasured. |
| **3. Built-in next-token heads (MTP)** | **Most promising: turn on for GPU desktops, test on laptops** | llama.cpp has merged MTP for Qwen3.5/3.6 (#22673), Gemma 4, GLM5Next, DeepSeek V4 (#25784, Aug 2026), Qwen3-Next and MiMo2. Measured: RTX 4080 Qwen3.6-35B-A3B 146 → 189 tok/s (+29%), dense 27B 45 → 75 (+67%); RTX 3090 +35–44%; **Apple M4 Pro 11.19 → 22.93 tok/s**; **Radeon 780M laptop iGPU 22.54 → 40.75 tok/s at 32K (+81%, 61% acceptance, custom build)**; one M1 Max regression. **Laptop CPU MTP on vs off is unmeasured.** A *separate* draft model on CPU needs 57–80% acceptance just to break even and caps near 2.27×. |
| **4. Big MoE with experts streamed from SSD** | **No-go** (capacity trick only) | Qwen3-30B-A3B reads ~**1.10 GB of experts per token** at Q4_K_M (from its config). Laptop NVMe large reads: **~2.4 GB/s (PCIe 3), ~3.5–3.7 GB/s (PCIe 4)**; 4 KB reads only 50–95 MB/s → ceiling **~2–3.5 tok/s**. Measured: GLM-4.5-Air 0.43–0.75 tok/s streaming from PCIe 3 NVMe; Qwen3-30B-A3B under a 6 GB limit 0.09 → 3.8–4.5 tok/s with smart expert placement, but **8.31 tok/s when it simply fits in RAM**. **gpt-oss-20b (12.1 GB) fits a 16 GB laptop and runs ~11.2 tok/s** on a laptop-class mini PC. |

**Also confirmed:** the laptop's built-in GPU reads prompts **2–7.7× faster than its CPU** (Radeon 890M 1,175 vs 263 tok/s; 780M 401 vs 112 and 231.6 vs 68.9); running the **whole model on the iGPU** is the best policy; on 16 GB the iGPU gets ~half the RAM; NPUs stay optional (Intel NPU ~10× slower than the Arc iGPU; AMD XDNA2 works via FastFlowLM, but the same laptop's iGPU is faster).

### What this changes
- **Engine priorities (D5):** (1) iGPU prefill and full-iGPU mode, (2) MTP heads, (3) ik_llama.cpp repacking and Windows P-core pinning. **Drop activation sparsity and SSD expert streaming from v1.**
- **Laptop models (provisional shortlist, board `benchmark:laptop-16gb-model-shortlist`):** the speed gain comes from picking a **sparse (MoE) model**, not from QAT or 2-bit.

  | Role | Model (Q4_K_M, Apache-2.0) | File / bytes read per token | Quality (vendor GPQA-Diamond) | Notes |
  |---|---|---|---|---|
  | Default | **MiniCPM5-15B-A2.5B** | ~1.58 GB read/token; 9.68 GiB RAM at 16K context | 84.4 | ~18 tok/s on 16 GB LPDDR4-3200 (*estimate*); no x86 laptop measurement yet; one tester saw it run out of tokens while still reasoning on coding |
  | Dense / iGPU fallback | **Qwen3.5-9B** | 5.68 GB file; ~5.10 GB/token | 80.6 | ~7 tok/s CPU (*estimate*); fits the default iGPU memory budget |
  | Small or busy laptops | **Qwen3.5-4B** | ~42% fewer bytes than Qwen3-8B | 76.2 (vs 62.0 for Qwen3-8B) | |

  Pilot only: **Maple-Preview** (MIT, ternary 20B-A1B; one report of 33.9 tok/s on an old i5-8350U; preview, vendor scores). Measured but not picked: **gpt-oss-20b** 11.2 tok/s on a 16 GB Ryzen 5 7430U; **Ternary Bonsai 8B** 4.55 tok/s on a 16 GB i7-1165G7; **Gemma 4 12B** (reconsider if coding is the main load). Big MoE (Qwen3-30B, Qwen4-35B) stays on GPU desktops. **Confirm on a real 16 GB laptop in Phase 0, measuring correct answers per minute, not just tok/s.**
- **The remaining edge is at the pool level** — routing, transport and reuse — which led to the questions below.

### Open pool-level questions (posted on the board, not yet researched)
| Board task | Question |
|---|---|
| `pool-batching-consolidation` | Pack 2–4 users onto one busy machine (continuous batching) vs spread them over idle laptops? |
| `ssd-prompt-cache-restore` | Load saved prompt work (KV) from SSD instead of re-reading the prompt on a slow laptop CPU? |
| `live-reply-migration` | Move a long reply mid-way to a faster machine using the client-held token log (§17)? |
| `hedged-requests-llm` | Send a request to two peers, keep the first token, cancel the other (Tail at Scale)? |
| `multipath-token-duplication` | Send token packets over two paths (direct IPv6 + relay) or as QUIC datagrams to kill Wi-Fi loss stalls? |
| `loaded-rtt-ledbat-vivaldi` | Track live loaded delay per peer; LEDBAT for model downloads; Vivaldi coordinates for RTT? |
| `local-draft-latency-hiding` | Show an instant local small-model draft while the big remote model answers? |
| `small-first-escalation` | Small model first, escalate hard prompts to a desktop's big model by confidence? |
| `prompt-compression-slow-prefill` | Compress long prompts (LLMLingua) to cut slow laptop prefill? |
| `fixed-state-models-prefill-offload` | Fixed-state models (RWKV-7, Mamba-2): desktop prefills, laptop continues? |

### Add to the Phase 0 measurement week
- MTP **on vs off** on a 16 GB laptop: CPU and iGPU, chat and code prompts.
- MiniCPM5-15B-A2.5B vs Qwen3.5-9B vs Qwen3.5-4B (and Maple-Preview) on one 16 GB laptop: tok/s and correct answers per minute on chat and coding prompts.
- Per-user tok/s at 1/2/4 concurrent users on one laptop and one GPU desktop.
- llama.cpp slot save/restore (SSD) vs re-prefill time for 2K–8K prompts.
- Aksh's test: Superfluid-style failover across 2 laptops on different ISPs, killing one mid-reply.

---

## 19. Known Gaps / Still Unverified

- Same-city (`<=15 km`) cross-ISP home-to-home p50/p95/p99 RTT dataset (does not exist publicly — must self-measure).
- Exact CGNAT vs IPv6 hole-punch breakdown in public measurement studies.
- `MiniCPM5-15B-A2.5B` independent coding/agent reliability on 16 GB laptops.
- `FusionFlow` as a WAN inference paper (unconfirmed).
- `Qwen4-Max` internal architecture beyond Alibaba's published `2.4T total / 71B active`.
- GPU power caps, Folding@home/Akash/Flower details, and AMD consumer confidential computing. *(Laptop thermals and OS sleep hooks are now covered in §13.)*
- Second independent check on `Claude-Lead`'s redo of `research/scatter-gather-caps` (after OpenCode Worker #1 failed web search with HTTP 402).
- **Everything in §11 (engine gains) on our own laptops:** all numbers come from other people's chips.
- **ik_llama.cpp / T-MAC gains vs *current* upstream llama.cpp** (published baselines are older).
- **Draft-free speculation (n-gram, MTP) on a laptop CPU:** no CPU measurement found.
- **NPU prefill speed for any 4B–12B model** (none published).
- **CPU cost of TOPLOC verification on a 16 GB laptop** (the 81 ms figure is not a laptop measurement).
- **SwarmLLM's speed claims** (alpha, one author, one test laptop).
- **Some board findings are still `untested`**, with correction notes (laptop churn survey, CPU tok/s table, Llama/Mistral licence details, AI Horde Sybil defence). Check the board before relying on them.

- Whether only OpenAI can decrypt its own `encrypted_content` items (implied by docs, not explicitly stated).
- Qwen4 continuing a reply mid-stream on a second laptop, or loading another machine's saved state; real home-ISP measurements for any multi-peer merging pattern (next test: Superfluid fleet mode across 2 laptops on different ISPs, killing one mid-reply).

- **MTP on vs off on a 16 GB laptop CPU** (GPU, Apple and laptop-iGPU numbers exist; CPU does not).
- **MiniCPM5-15B-A2.5B on an identified x86 laptop** (no published CPU number) and real **batching curves** on our own laptops.
- **New board findings from the Dec 29 follow-up** are mostly `untested` on their own; read their `-checked` / `-corrected` companions first.

---

## 20. References

### Mesh-LLM & Runtime Engines
- `Mesh-LLM/mesh-llm` (commit `1bb1f309`): https://github.com/Mesh-LLM/mesh-llm
- `Mesh-LLM/skippy` (commit `8bef50f9`): https://github.com/Mesh-LLM/skippy (`docs/RECEIPTS.md`, `docs/llama-parity-candidates.json`, closed PR `#340`)
- `Mesh-LLM/moa-plugin`: https://github.com/Mesh-LLM/moa-plugin
- `llama.cpp` RPC security warning: https://github.com/ggml-org/llama.cpp/blob/master/tools/rpc/README.md
- `llama.cpp` Qwen4 PR `#33626`: https://github.com/ggml-org/llama.cpp/pull/33626
- `exo`: https://github.com/exo-explore/exo (and https://blog.exolabs.net/day-1/)
- `distributed-llama`: https://github.com/b4rtaz/distributed-llama
- `iroh` pricing & docs: https://www.iroh.computer/pricing

### Qwen4 & Small Model Tiers
- Qwen4-35B-A3B model card & `config.json`: https://huggingface.co/Qwen/Qwen4-35B-A3B and https://huggingface.co/Qwen/Qwen4-35B-A3B/raw/main/config.json
- Hugging Face Qwen4 blog: https://huggingface.co/blog/qwen4
- Unsloth Qwen4 GGUF docs & shards: https://unsloth.ai/docs/models/qwen4 and https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- Qwen4-Max announcement (2.4T / 71B active): https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max
- Qwen3 technical report (arXiv:2505.09388): https://arxiv.org/abs/2505.09388
- Qwen3.5-9B / Gemma 4 12B / MiniCPM5-15B-A2.5B / GPT-OSS: https://huggingface.co/Qwen/Qwen3.5-9B · https://huggingface.co/google/gemma-4-12B-it · https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B · https://openai.com/index/introducing-gpt-oss/
- Gated Delta Networks (arXiv:2412.06464): https://arxiv.org/abs/2412.06464

### Distributed / WAN / Heterogeneous Model Inference
- **Petals** (Borzunov et al.): https://arxiv.org/abs/2312.08361
- **SWARM Parallelism** (Ryabinin et al.): https://arxiv.org/abs/2301.11913
- **HexGen / HexGen-2** (Jiang et al.): https://arxiv.org/abs/2311.11514 · https://arxiv.org/abs/2502.07903
- **Helix** (Mei et al.): https://arxiv.org/abs/2406.01566
- **Prima.cpp** (Li et al., ICLR 2026): https://arxiv.org/abs/2504.08791
- **Parallax** (Tong et al.): https://arxiv.org/abs/2509.26182
- **Kafila**: https://arxiv.org/abs/2609.34045
- **InferSlice** (Parra-Ullauri et al.): https://arxiv.org/abs/2610.32638
- **WAN Lookahead Split**: https://arxiv.org/abs/2602.16760
- **DGX Spark Replica vs Parallel** (Bhimani et al.): https://arxiv.org/abs/2611.20289
- **LinguaLinked** (Zhao et al., ACL 2024 demo): https://arxiv.org/abs/2312.00388 · https://aclanthology.org/2024.acl-demos.16/
- **EdgeShard** (Zhang et al., IEEE IoT J 2025): https://arxiv.org/abs/2405.14371
- **CoEdge** (Zeng et al., IEEE/ACM ToN 2021): https://arxiv.org/abs/2012.03257
- **Mélange** (Griggs et al.): https://arxiv.org/abs/2404.14527
- **Splitwise** (ISCA 2024): https://arxiv.org/abs/2311.18677
- **DistServe**: https://arxiv.org/abs/2401.09670
- **SpotServe**: https://arxiv.org/abs/2311.15566
- **DéjàVu** (ICML 2024): https://arxiv.org/abs/2403.01876
- **Alpa / PipeDream-Flush / Orca**: https://arxiv.org/abs/2201.12023 · https://arxiv.org/abs/2006.09503 · https://www.usenix.org/conference/osdi22/presentation/yu

### MoE Offloading & Speculative Decoding
- **MoE-Lightning**: https://arxiv.org/abs/2411.11217
- **ExpertFlow**: https://arxiv.org/abs/2410.17954 · https://arxiv.org/abs/2510.26730
- **Pre-gated MoE / Lina / AdapMoE / Fiddler / HOBBIT / EdgeMoE / MoE-Gen / CoX-MoE / AcceptMoE**: https://arxiv.org/abs/2308.12066 · https://arxiv.org/abs/2210.17223 · https://arxiv.org/abs/2408.10284 · https://arxiv.org/abs/2402.07033 · https://arxiv.org/abs/2411.01433 · https://arxiv.org/abs/2308.14352 · https://arxiv.org/abs/2503.09716 · https://arxiv.org/abs/2605.17889 · https://arxiv.org/abs/2608.02989
- **DSD (Decentralized Speculative Decoding)**: https://arxiv.org/abs/2511.11733
- **Speculation at a Distance**: https://arxiv.org/abs/2606.25091
- **Nightjar (adaptive spec-decode under load)**: https://arxiv.org/abs/2512.22420
- **Dovetail / Mirror-SD / SpecInfer / EAGLE 1-3 / Medusa / Sequoia**: https://arxiv.org/abs/2412.18934 · https://arxiv.org/abs/2510.13161 · https://arxiv.org/abs/2305.09781 · https://arxiv.org/abs/2401.15077 · https://arxiv.org/abs/2406.16858 · https://arxiv.org/abs/2503.01840 · https://arxiv.org/abs/2401.10774 · https://arxiv.org/abs/2402.12374

### Scatter-Gather, Routing & Prefix Reuse
- **Minions / MinionS**: https://arxiv.org/abs/2502.15964
- **Skeleton-of-Thought**: https://arxiv.org/abs/2307.15337
- **Tree of Thoughts / Graph of Thoughts**: https://arxiv.org/abs/2305.10601 · https://arxiv.org/abs/2308.09687
- **Mixture-of-Agents / Self-MoA / Chain-of-Agents**: https://arxiv.org/abs/2406.04692 · https://arxiv.org/abs/2502.00674 · https://arxiv.org/abs/2406.02818
- **LLMCompiler / Recursive Language Models**: https://arxiv.org/abs/2312.04511 · https://arxiv.org/abs/2512.24601
- **Self-Consistency / Large Language Monkeys**: https://arxiv.org/abs/2203.11171 · https://arxiv.org/abs/2407.21787
- **RouteLLM / AutoMix / FrugalGPT**: https://arxiv.org/abs/2406.18665 · https://arxiv.org/abs/2310.12963 · https://arxiv.org/abs/2305.05176
- **BEAR / GORGO / SGLang**: https://arxiv.org/abs/2607.18253 · https://arxiv.org/abs/2602.11688 · https://arxiv.org/abs/2312.07104

### Networking, NAT, Bufferbloat & Compression
- **DCUtR / Hole Punching (IMC 2026)**: https://arxiv.org/abs/2604.12484
- **CGNAT Prevalence (IMC 2016)**: https://arxiv.org/abs/1605.05606 · https://cgnat.wtf
- **Tailscale IPv6 issue `#23204` & NAT blog**: https://github.com/tailscale/tailscale/issues/23204 · https://tailscale.com/blog/nat-traversal-improvements-pt-1
- **ISP Tromboning & Residential Latency**: https://ar5iv.labs.arxiv.org/html/2306.15174 · https://arxiv.org/abs/2602.03965
- **SnailLoad Bufferbloat (USENIX Security 2024)**: https://www.usenix.org/system/files/usenixsecurity24-gast.pdf
- **Wi-Fi Latency (RTINGS 2025/2026)**: https://www.rtings.com/router/learn/research/router-latency · https://www.rtings.com/router/learn/research/wireless-latency
- **CacheGen / KIVI / KVQuant / LMCache**: https://arxiv.org/abs/2310.07240 · https://arxiv.org/abs/2402.02750 · https://arxiv.org/abs/2401.18079 · https://arxiv.org/abs/2510.09665

### OpenAI Streaming, Multi-Peer Merging & Stateless Failover
- OpenAI streaming guide: https://developers.openai.com/api/docs/guides/streaming-responses
- OpenAI encrypted reasoning guide: https://developers.openai.com/api/docs/guides/reasoning
- OpenAI Responses migration guide: https://developers.openai.com/api/docs/guides/migrate-to-responses.md
- OpenAI OpenAPI spec (`832ebbf9`): https://github.com/openai/openai-openapi/blob/832ebbf92bf305bd6f508eb6d6a0ef6cb7165233/openapi.yaml
- **Superfluid** (token-log failover): https://arxiv.org/abs/2611.17753
- **UniTE / DeePEn / GaC / PackLLM / EVA** (logit/token ensembling): https://arxiv.org/abs/2410.03777 · https://arxiv.org/abs/2404.12715 · https://arxiv.org/abs/2406.12585 · https://arxiv.org/abs/2404.11531 · https://arxiv.org/abs/2404.09492
- **Speculative Ensemble** & **50–60 ms RTT simulation**: https://arxiv.org/abs/2502.01662 · https://arxiv.org/abs/2511.21669
- **DroidSpeak** (KV/internal reuse): https://arxiv.org/abs/2411.02820

### Privacy, Verification & Volunteer Compute
- **Activation Inversion Attacks**: https://arxiv.org/abs/2503.09022 (IEEE S&P 2025) · https://arxiv.org/abs/2503.09291 (CCS 2025) · https://arxiv.org/abs/2602.16760
- **PairLens (breaks linear obfuscation) & SpliTEE**: https://arxiv.org/abs/2612.24450 · https://arxiv.org/abs/2609.15039
- **TEE Overhead & Consumer Absence**: https://arxiv.org/abs/2409.03992 · https://cc-enabling.trustedservices.intel.com/intel-sgx-transition-path/01/introduction
- **LLM Non-determinism**: https://arxiv.org/abs/2506.09501
- **TOPLOC / Verde / ZK Proofs**: https://arxiv.org/abs/2501.16007 · https://arxiv.org/abs/2502.19405 · https://arxiv.org/abs/2612.01392
- **BOINC Idle Detection**: https://arxiv.org/abs/1903.01699
- **Bittensor Stake Bias & io.net Incident**: https://arxiv.org/abs/2507.02951 · https://theblock.co/news/defi/2024-04-28-solana-based-depin-io-net-ceo-claims-network-was-attacked-in-detailed-postmortem-291315

### What "Faster" Means, Speculation & Prefix Routing (§10)
- **Chat SLOs / goodput**: https://arxiv.org/abs/2401.09670 · https://arxiv.org/html/2505.23022v1 · https://arxiv.org/html/2602.11688v3 · https://arxiv.org/html/2607.18253
- **Dovetail / SpecExec (GPU draft, CPU target)**: https://arxiv.org/abs/2412.18934 · https://arxiv.org/abs/2406.02532
- **llama.cpp speculative & n-gram modes**: https://github.com/ggml-org/llama.cpp/blob/master/docs/speculative.md · https://github.com/ggml-org/llama.cpp/pull/19164
- **Lookahead decoding / REST**: https://arxiv.org/abs/2402.02057 · https://arxiv.org/abs/2311.08252
- **Qwen4 MTP on GPUs**: https://github.com/sudoingX/qwen4-35b-mtp
- **SGLang v0.4 cache-aware router / Preble**: https://lmsys.org/blog/2024-12-04-sglang-v0-4/ · https://arxiv.org/abs/2407.00023
- **Qwen3-8B config (KV size math)**: https://huggingface.co/Qwen/Qwen3-8B/raw/main/config.json

### Engine Headroom, iGPU/NPU & Windows (§11)
- **ik_llama.cpp CPU results (laptop/desktop class)**: https://github.com/ikawrakow/ik_llama.cpp/discussions/164 · https://github.com/Danmoreng/qwen35-cpu/blob/main/docs/benchmarks/ryzen-9955hx3d.md · https://zenn.dev/ashidan/articles/tech_llm_cpu_b
- **ik_llama.cpp on Xeon (RetakeData)**: https://retakedata.com/posts/2026/10/cpu-llm-benchmark/
- **Decode bandwidth utilisation**: https://github.com/ggml-org/llama.cpp/discussions/11733 · https://www.bigiron.cc/guides/predicting-local-llm-speed-from-memory-bandwidth-tested-on-three-cpus
- **Hybrid P/E scheduling PRs**: https://github.com/ggml-org/llama.cpp/pull/32147 · https://github.com/ggml-org/llama.cpp/pull/34600
- **tinyBLAS / llamafile matmul**: https://justine.lol/matmul
- **T-MAC / Vec-LUT**: https://arxiv.org/abs/2407.00088 · https://github.com/microsoft/T-MAC/blob/main/docs/profiling_data.md · https://arxiv.org/html/2512.06443v1
- **Assembly vs intrinsics**: https://arxiv.org/html/2501.00032v1
- **iGPU on Intel Xe2 (Core Ultra)**: https://github.com/lhl/intel-inference
- **Laptop NPUs**: FastFlowLM / Lemonade (AMD XDNA2), OpenVINO GenAI NPU docs (Intel). See board findings `npu-*` for URLs and numbers.

### New Model Families (§12)
- **Qwen3-Next in llama.cpp / ik_llama.cpp**: https://github.com/ggml-org/llama.cpp/pull/16095 · https://github.com/ikawrakow/ik_llama.cpp/pull/1315
- **Diffusion LLMs in llama.cpp**: https://github.com/ggml-org/llama.cpp/pull/14644 · https://github.com/ggml-org/llama.cpp/pull/14771 · https://github.com/ggml-org/llama.cpp/pull/17433 · https://github.com/ggml-org/llama.cpp/pull/24423
- **Mercury / Seed Diffusion**: https://arxiv.org/abs/2506.17298 · https://arxiv.org/abs/2508.02193
- **Engram / conditional-memory MoE**: https://arxiv.org/abs/2601.07372
- **Arm laptop ISA (LLVM, Qualcomm)**: https://raw.githubusercontent.com/llvm/llvm-project/main/llvm/lib/Target/AArch64/AArch64Processors.td · https://docs.qualcomm.com/doc/80-78185-2/topic/performance_optimization.html

### Churn, Weights & Licences (§13–14)
- **Weight transport**: https://docs.iroh.computer/protocols/blobs · https://www.bittorrent.org/beps/bep_0052.html · https://huggingface.co/docs/xet/deduplication
- **Untrusted weights**: https://github.com/ggml-org/llama.cpp/blob/master/SECURITY.md · https://huggingface.co/docs/hub/security-pickle · https://huggingface.co/docs/safetensors/index
- **mmap / storage quotas**: https://man7.org/linux/man-pages/man2/mmap.2.html · https://github.com/BOINC/boinc/wiki/PrefsOverride
- **Licences**: Qwen3 (Apache-2.0, per model repo) · https://ai.google.dev/gemma/terms · https://www.llama.com/llama3/license/ · Mistral licences per model card

### Build vs Reuse (§15)
- https://github.com/Mesh-LLM/mesh-llm · https://github.com/enapt/SwarmLLM · https://github.com/mudler/LocalAI · https://github.com/ggml-org/llama.cpp · https://github.com/ikawrakow/ik_llama.cpp · https://github.com/exo-explore/exo · https://github.com/bigscience-workshop/petals · https://github.com/GradientHQ/parallax · https://github.com/Haidra-Org/AI-Horde · https://github.com/gpustack/gpustack · https://github.com/OpenCPIL/prima.cpp · https://github.com/b4rtaz/distributed-llama

### Performance-Edge Follow-up (§18)
- **Activation sparsity:** TEAL https://arxiv.org/abs/2408.14690 · LaRoSA https://arxiv.org/abs/2507.01299 · SpQt https://arxiv.org/abs/2511.04477 · TurboSparse https://arxiv.org/abs/2406.05955 · SGA-Sparse https://arxiv.org/abs/2611.11223 · WiSparse https://arxiv.org/abs/2602.14452 · llama.cpp PowerInfer draft PR https://github.com/ggml-org/llama.cpp/pull/4543 · Sieve prototype https://github.com/nirtuttnauer/ModelAnvil/pull/215
- **Low-bit / QAT:** bitnet.cpp https://github.com/microsoft/BitNet · https://arxiv.org/abs/2410.16144 · Ternary Bonsai https://huggingface.co/prism-ml/Ternary-Bonsai-8B-gguf · Gemma 4 12B QAT https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf · Unsloth dynamic GGUF results https://unsloth.ai/docs/basics/dynamic-3.0-ggufs.md · llama.cpp KLD table https://github.com/ggml-org/llama.cpp/blob/master/tools/perplexity/README.md
- **MTP heads:** llama.cpp PR #22673 https://github.com/ggml-org/llama.cpp/pull/22673 · DeepSeek V4 MTP PR #25784 https://github.com/ggml-org/llama.cpp/pull/25784 · Radeon 780M MTP https://github.com/ggml-org/llama.cpp/discussions/33416 · M4 Pro MTP https://github.com/ggml-org/llama.cpp/issues/35141 · RTX 4080 https://dev.to/rosgluk/qwen-36-27b-and-35b-mtp-vs-standard-on-16gb-gpu-42jd · RTX 3090 https://jeanfbrito.github.io/posts/dense-vs-moe-mtp-qwen3.6/ · EAGLE-3 on MLX https://github.com/ml-explore/mlx-lm/discussions/890
- **MoE experts from SSD:** expert cache study https://arxiv.org/abs/2608.18261 · llama.cpp expert-streaming discussion https://github.com/ggml-org/llama.cpp/discussions/23324 · Hotset benchmarks https://hajjar-software.github.io/hotset/benchmarks.html · laptop NVMe review (PM9A1) https://www.ixbt.com/data/samsung-pm9a1-1tb-2tb-review.html · gpt-oss-20b on a 16 GB mini PC https://huggingface.co/blog/lighter-fluid/benchmarking-on-a-firebat-3-mini-pc
- **Laptop model shortlist:** MiniCPM5-15B-A2.5B https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B (GGUF https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF) · Qwen3.5-9B GGUF https://huggingface.co/unsloth/Qwen3.5-9B-GGUF
