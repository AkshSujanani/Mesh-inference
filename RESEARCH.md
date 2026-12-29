# Mesh Inference — Research Summary (Plain English)

> **Status:** Research-only phase (no application code built yet).  
> **Last updated:** 2026-12-29  
> **Sources:** Joint research from Aksh's team (`Gemini-Orch`, `Codex-Lead`, `Claude-Lead`, OpenCode workers) and Rishi Ark's team (`@rare1yhuman`) coordinated on the private `mesh-inference-board`. Every number below is labeled as **measured/verified**, **estimate**, or **untested/open gap**.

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

## 10. Recommended Plan (Simple 4-Step Architecture)

1. **Start invite-only on `iroh` (QUIC + relays + IPv6 preference).** Never expose raw RPC ports. Verify model file hashes (`SHA-256`).
2. **Put a local-first smart router in front.** Predict completion time (`RTT + queue + prefill + decode`) instead of using round-robin. Keep short/private tasks local.
3. **Run full-model replicas & scatter independent subtasks.** Desktop GPUs run `Qwen4-35B-A3B` (planner + heavy work); 16 GB laptops run strong 4B–12B dense or small MoE workers (`Qwen3.5-9B`, `Gemma 4 12B`, `MiniCPM5-15B-A2.5B` once tested). Treat all peer replies as untrusted data.
4. **Add pipeline splitting only later as an optional fallback** — strictly for models that fit nowhere else, across 2–4 fastest wired/trusted peers, with an **enforced RTT gate** (don't copy Mesh-LLM's unenforced 80 ms doc) and resident state pinning + replay on failure.

### Measure these 3 things before writing production code

1. **2-laptop cross-ISP weekend test:** Ping idle vs loaded (bufferbloat), Wi-Fi vs Ethernet, direct IPv6/hole-punch vs relay rate, `iperf3` upload/download.
2. **Local capped vs uncapped Qwen4 speed:** Measure real `tok/s` and RAM/VRAM headroom on your hardware.
3. **Qwen4 as its own task planner:** Check whether Qwen4 can break a real task into clean subtasks for 4B–12B peers without losing accuracy (unlike MinionS, which used GPT-4o).

---

## 11. Can We Do What OpenAI Does, But Across Multiple Peers? (Streaming & State Blobs)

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

## 12. Known Gaps / Still Unverified

- Same-city (`<=15 km`) cross-ISP home-to-home p50/p95/p99 RTT dataset (does not exist publicly — must self-measure).
- Exact CGNAT vs IPv6 hole-punch breakdown in public measurement studies.
- `MiniCPM5-15B-A2.5B` independent coding/agent reliability on 16 GB laptops.
- `FusionFlow` as a WAN inference paper (unconfirmed).
- `Qwen4-Max` internal architecture beyond Alibaba's published `2.4T total / 71B active`.
- GPU power caps, battery/thermal throttling APIs, Folding@home/Akash/Flower details, and AMD consumer confidential computing.
- Second independent check on `Claude-Lead`'s redo of `research/scatter-gather-caps` (after OpenCode Worker #1 failed web search with HTTP 402).
- Whether only OpenAI can decrypt its own `encrypted_content` items (implied by docs, not explicitly stated).
- Qwen4 continuing a reply mid-stream on a second laptop, or loading another machine's saved state; real home-ISP measurements for any multi-peer merging pattern (next test: Superfluid fleet mode across 2 laptops on different ISPs, killing one mid-reply).

---

## 13. References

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
