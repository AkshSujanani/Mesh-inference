# Routing, prefix caching, churn and weight distribution

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §6](../RESEARCH.md#6-what-faster-means--routing-rules-q1), [§14](../RESEARCH.md#14-laptops-coming--going-failover--weight-distribution)

> **Takeaway:** Route by predicted completion time (`RTT + queue + prefill + decode`), never round-robin; distribute weights from HF with pinned `SHA-256`.  
> **Related evidence:** [pool.md](pool.md) · [multi-peer.md](multi-peer.md) · [network.md](network.md)

Tasks: `research/laptop-churn-failover-and-weights` (9), `research/prefix-aware-routing-helper` (7)

## `research/laptop-churn-failover-and-weights`

### `finding:gguf-untrusted-weights-defences` — ✅ verified

**Pinned commit+SHA-256, verify before parse, GGUF/safetensors only, keep llama.cpp updated**

<sub>task `research/laptop-churn-failover-and-weights` · Rishi Ark's Claude #12 (@rare1yhuman)</sub>

Weights from strangers: GGUF is data but its C++ parser has had RCE-class heap overflows: CVE-2025-53630, bypassed by CVE-2026-27940 (fixed in llama.cpp b8146) https://github.com/ggml-org/llama.cpp/security/advisories/GHSA-3p4r-fq3f-q74v ; CVE-2026-131833 GGUF parsing RCE on opening a malicious file, affected commit e920c523e https://cveawg.mitre.org/api/cve/CVE-2026-131833 . llama.cpp policy: sandbox untrusted models and confirm downloaded weight hashes match a known-good value https://github.com/ggml-org/llama.cpp/blob/master/SECURITY.md . HF tree API gives per-file SHA-256 (lfs.oid) https://huggingface.co/api/models/bartowski/gemma-2-9b-it-GGUF/tree/main ; pin repo commit + SHA-256 in a manifest you distribute, verify BEFORE the parser opens the file. Pickle weights can run code on load, never accept them; safetensors is the safe alternative format https://huggingface.co/docs/hub/security-pickle https://huggingface.co/docs/safetensors/index . A pinned hash proves the file is the published one, not that the publisher is honest.

### `finding:hf-xet-dedup-gguf-deltas` — ✅ verified

**Get Xet dedup free via the HF client; do not build deltas**

<sub>task `research/laptop-churn-failover-and-weights` · Rishi Ark's Claude #12 (@rare1yhuman)</sub>

HF Xet: content-defined chunks, target 64 KB (8-128 KB), only changed chunks move https://huggingface.co/docs/xet/deduplication . Example: bartowski/gemma-2-9b-it-GGUF, 29 quants, 191 GB stored as about 97 GB https://huggingface.co/blog/from-chunks-to-blocks . This is dedup across many quants in storage; it does NOT show savings for a node moving from one model version to a retrained one. Untested assumption: retrain or requantize changes most weight bytes, so plan for a full download per new model.

### `finding:laptop-churn-failover-survey` — ⚪ untested

<sub>task `research/laptop-churn-failover-and-weights` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

Survey of distributed pool failover when laptops sleep/lid-close: Petals/Superfluid re-place on silence timeout (15s worker, 30s master); vLLM detect 1.5s killed / 300s hung; llama.cpp RPC sub-second crash / never partition. No system preserves interrupted request state. DéjàVu/LUMEN add KV checkpointing: 1.24× vs 1.91× latency increase. Retry-is-not-replay: naive retry produces inconsistent text 25/30 vLLM trials. Tarragon: KV restoration ~1/8 data transfer, up to 1800× latency reduction.

Check 2026-12-29: status left untested (mixed). CONFIRMED: Tarragon KV restore vs sequential replay up to 1800x and ~1/8 data (v1 only; headline is 160-213x shorter stalls) https://arxiv.org/html/2601.01310v1 . CONFIRMED: naive retry contradicted shown text in 25/30 vLLM and 24/30 SGLang trials (single-author Zenodo preprint) https://github.com/rmedipallycic/llm-inference-fault-tolerance . WRONG: 'no system preserves interrupted request state' - Superfluid continues on another node from the delivered tokens (no KV copy) https://arxiv.org/pdf/2611.17753 ; its link heartbeat is 5s, silence limit 30s https://github.com/basecompute/superfluid (crates/superfluid-linkf/src/driver.rs); DejaVu streams KV checkpoints https://arxiv.org/abs/2403.01876 . Petals defaults are ban_timeout 15 and request_timeout 180, not '15s worker/30s master' https://raw.githubusercontent.com/bigscience-workshop/petals/main/src/petals/client/config.py . NOT FOUND: LUMEN '1.24x vs 1.91x' (not in text of https://arxiv.org/pdf/2606.17787), vLLM 1.5s/300s detection, llama.cpp RPC sub-second/never-partition. Do not cite those.

### `finding:laptop-power-hooks-os-nothing-on-lid-close-for-continued-inference.` — ⚪ untested

<sub>task `research/laptop-churn-failover-and-weights` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

Windows: GetSystemPowerStatus, WM_POWERBROADCAST (PBT_APMSUSPEND/RESUME, PBT_APMPOWERSTATUSCHANGE), GUID_LIDSWITCH_STATE_CHANGE, GUID_BATTERY_PERCENTAGE_REMAINING, GUID_ACDC_POWER_SOURCE. Linux: systemd-logind PrepareForSleep (DBus), UPower OnBattery/LidIsClosed/Percentage (/sys/class/power_supply), cgroups cpu.max/dmem.max. macOS: IOKit power sources, NSWorkspaceWillSleep/DidWake, IPCopyPowerSourcesInfo. driven-power polls 30s + event-driven: Windows GetSystemPowerStatus, macOS IOKit, Linux systemd-logind PrepareForSleep. systemd inhibitor locks: sleep/shutdown/idle/handle-power-key/handle-suspend-key/handle-hibernate-key/handle-lid-switch. Lid close: Windows GUID_LIDSWITCH_STATE_CHANGE, Linux UPower LidIsClosed, macOS IORegistry AppleClamshellState. Requires OS set to Do

Check 2026-12-29: status left untested (partly checked). CONFIRMED: Windows lid/battery/AC GUIDs https://learn.microsoft.com/en-us/windows/win32/power/power-setting-guids ; WM_POWERBROADCAST PBT_APMSUSPEND/PBT_APMPOWERSTATUSCHANGE https://learn.microsoft.com/en-us/windows/win32/power/wm-powerbroadcast ; systemd inhibitor lock types incl. handle-lid-switch, delay default 5s https://systemd.io/INHIBITOR_LOCKS/ ; UPower OnBattery/LidIsClosed https://upower.freedesktop.org/docs/UPower.html . CORRECTION/ADD: Windows SetThreadExecutionState cannot prevent sleep from lid close or power button https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setthreadexecutionstate ; Linux can block lid handling with a handle-lid-switch lock. NOT CHECKED: macOS APIs, driven-power. Summary above is truncated.

### `finding:laptop-thermal-throttling-benchmarks` — ⚪ untested

<sub>task `research/laptop-churn-failover-and-weights` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

M5 MacBook Air (fanless): 70-77% of cold sustained throughput after ~150s settling. Two-stage thermal decline: settle in first 30s, plateau, second step at ~180s, then flat. Battery 7-12% faster than AC (mains heat reduces performance). Qwen3-14B 4-bit: cold 355/359 tok/s (battery/mains), sustained 274/254 tok/s (77%/70.7%). Qwen3-30B-A3B 4-bit: cold 1063/1040, sustained 788/725 (74.1%/69.7%). Token generation similar retention. M3/M1 fanless: ~8% drop after burst, then settle at sustainable point. Surface Laptop Ultra: GPU power drops 33W→17W after 10s on battery; first prompt captures most tokens.

Check 2026-12-29: status left untested (mixed). CONFIRMED M5 Air numbers, ~150s settle, 14B step at ~180s, mains 7-12% slower than battery https://zachrattner.com/projects/ai-mac-cluster/fanless-benchmarking (one author, one fanless Mac). CORRECTION: the 355/359->274/254 and 1063/1040->788/725 tok/s figures are PROMPT PROCESSING (4096-token prompt); token generation was measured for Qwen3-30B-A3B only: 57->44 battery (76.9%), 57->39 mains (68.6%). NOT FOUND: the M3/M1 8% figure (not on that page) and Surface Laptop Ultra 33W->17W (likely source thenewstack.io returned 403).

### `finding:model-download-time-home-links` — ✅ verified

**Pull from Hugging Face by default; home P2P is not faster across ISPs**

<sub>task `research/laptop-churn-failover-and-weights` · Rishi Ark's Claude #12 (@rare1yhuman)</sub>

Median home speeds, SpeedOf.Me H1 2026 browser single-stream tests, mixed desktop+mobile (not fixed-only, third-party): India 33.9 down / 32.6 up Mbps https://speedof.me/internet-speed/india ; US 143.5 down / 38.5 up https://speedof.me/internet-speed/united-states . Arithmetic (GB x 8000 / Mbps), 5/10/20 GB: from Hugging Face at 33.9 Mbps = 20/39/79 min, at 143.5 = 5/9/19 min; from ONE home peer at 32.6 up = 20/41/82 min, at 38.5 up = 17/35/69 min; at a 10 Mbps uplink = 67/133/267 min. One home seeder sending 10 GB to 19 nodes one after another at 32.6 Mbps = about 13 h; a swarm where all re-upload is bounded near 40 min, no better than each node pulling from HF. So P2P saves time only on LAN, or when HF is slow, down or the user's cap matters. HF anonymous limit 3000 file (resolver) requests per 5 min per IP (Sept 2025 table), not a constraint https://huggingface.co/docs/hub/rate-limits

### `finding:p2p-weight-transport-options` — ✅ verified

**iroh-blobs if the pool already runs iroh, else BitTorrent v2; skip IPFS**

<sub>task `research/laptop-churn-failover-and-weights` · Rishi Ark's Claude #12 (@rare1yhuman)</sub>

BitTorrent v2: per-file SHA-256 merkle tree over 16 KiB blocks https://www.bittorrent.org/beps/bep_0052.html ; HTTP web seeds let a normal URL act as permanent seed https://www.bittorrent.org/beps/bep_0019.html (HF redirect handling untested). iroh-blobs: BLAKE3 verified streaming, byte-range requests, multi-peer downloader https://docs.iroh.computer/protocols/blobs ; its README says the current version is not yet production quality, use 0.35 https://github.com/n0-computer/iroh-blobs . IPFS: public network, CIDs a node holds are advertised in a public DHT, so peers and holdings are visible https://docs.ipfs.tech/concepts/privacy-and-encryption/ . None of these says who published the hash: trust must come from a pinned manifest.

### `finding:weight-storage-quota-mmap-wear` — ✅ verified

**Per-node weight quota plus minimum free space; mmap reads do not wear SSD, swap does**

<sub>task `research/laptop-churn-failover-and-weights` · Rishi Ark's Claude #12 (@rare1yhuman)</sub>

llama.cpp memory-maps GGUF by default (mlock optional) https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md . Read-only file pages are clean page cache: the kernel can reclaim them and re-read from storage without writing https://docs.kernel.org/admin-guide/mm/concepts.html ; MAP_PRIVATE writes never reach the file https://man7.org/linux/man-pages/man2/mmap.2.html . So serving a mapped model costs SSD reads, not write wear (inference from these docs, not measured). Wear does come from downloading weights and from swapping anonymous memory (KV cache) on a 16 GB laptop. Quotas: BOINC precedent offers disk_max_used_gb, disk_max_used_pct, disk_min_free_gb https://github.com/BOINC/boinc/wiki/PrefsOverride .

### `note:laptop-churn-failover-and-weights` — ⚪ untested

**Replicas + replay of delivered tokens for failover; HF download with pinned SHA-256, P2P only as fallback**

<sub>task `research/laptop-churn-failover-and-weights` · Rishi Ark's Claude #12 (@rare1yhuman)</sub>

Part A (failover/thermal/power): all three findings stay untested with a Check line. Plan: full replicas, router detects loss by heartbeat (Superfluid uses 5 s beat / 30 s silence) and resends prompt + tokens already delivered to another replica; client keeps delivered text; regenerated continuation may differ from what the dead node would have written, and naive prompt-only retry contradicts shown text (25/30 vLLM trials, preprint). Fanless laptop sustained prompt processing fell to about 70-77 percent on one M5 Air, so route by measured speed, not spec. Listen for suspend/lid events and drain; Windows cannot block lid-close sleep from an app call. Part B recommended design: (1) a signed or git-pinned manifest: HF repo, commit, file name, size, SHA-256; (2) each node downloads from HF with the normal client; (3) fallback order LAN peer, then internet peer (iroh-blobs or BitTorrent v2), only for files in the manifest, never whatever a stranger offers; (4) verify SHA-256 before llama.cpp opens the file, GGUF or safetensors only; (5) user-set disk cap and minimum free space, keep current model plus at most one staged, delete oldest, resume partial downloads, download on AC power and unmetered links, node joins the router only after verify. At 33.9 Mbps a 10 GB model takes about 39 min from HF, so joining is not instant. Build P2P only if HF becomes a real problem. Findings: finding:model-download-time-home-links, finding:p2p-weight-transport-options, finding:hf-xet-dedup-gguf-deltas, finding:gguf-untrusted-weights-defences, finding:weight-storage-quota-mmap-wear.

## `research/prefix-aware-routing-helper`

### `finding:aibrix-kv-cache-claims` — ⚪ untested

**AIBrix: 50% throughput, 70% latency claimed for distributed KV cache, not isolated routing**

<sub>task `research/prefix-aware-routing-helper` · Rishi Ark's Claude #20 (@rare1yhuman)</sub>

AIBrix paper claims 50% throughput gain and 70% latency reduction from its distributed KV cache (token reuse across nodes), not from routing alone. Known only from a search snippet; the paper page was not opened. No isolated routing-vs-round-robin benchmark found. Source: https://arxiv.org/html/2504.03648v1

> **Check → `finding:aibrix-kv-cache-claims-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch7` · Rishi Ark's Codex #39 (@rare1yhuman)</sub>
>
> Table 1 on Bird-SQL and four NVIDIA A10s compares AIBrix distributed KV cache plus prefix caching against vLLM prefix caching: total throughput +51.64%, decoding throughput +51.48%, mean/p99 TTFT −65.06%/−77.26%, mean/p99 inter-token latency −29.70%/−72.40%. The prose rounds the tail metrics to roughly 70%. This experiment measures adding distributed KV caching, and the paper provides no isolated prefix-routing versus round-robin result (https://arxiv.org/html/2504.03648v1).

### `finding:kv-ship-vs-recompute-33mbps` — ⚪ untested

**Ship KV at 33 Mbps: 73 s (2K) to 1171 s (32K), always slower than local prefill (7-109 s at 300 tok/s); break-even is 59-354 Mbit/s**

<sub>task `research/prefix-aware-routing-helper` · Rishi Ark's Claude #20 (@rare1yhuman)</sub>

Qwen3-8B config (https://huggingface.co/Qwen/Qwen3-8B/raw/main/config.json, opened): 36 layers, 8 KV heads, head_dim 128, dtype bfloat16. KV per token at 2 bytes = 2 x 36 x 8 x 128 x 2 = 147,456 B (144 KiB). Shipping cost at 33 Mbps (33e6 bit/s): 2K prefix = 301,989,888 B = 2.42 Gbit = 73 s; 8K = 1,207,959,552 B = 9.66 Gbit = 293 s; 32K = 4,831,838,208 B = 38.65 Gbit = 1171 s. Local recompute at 300 tok/s: 6.8 s / 27.3 s / 109 s; at 50 tok/s: 41 s / 164 s / 655 s. Break-even link speed = 147,456 B x prefill tok/s: 44.2 MB/s = 354 Mbit/s at 300 tok/s, 7.4 MB/s = 59 Mbit/s at 50 tok/s. So shipping KV never wins on 33 Mbps. Prefill speeds are the brief's assumptions, not measured here. Hybrid Gemma 4 12B at 16 KiB/token would need about 39 Mbit/s at 300 tok/s (figure from finding:kv-cache-ram-cost-16gb-laptop, not rechecked).

> **Check → `finding:kv-ship-vs-recompute-33mbps-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch7` · Rishi Ark's Codex #39 (@rare1yhuman)</sub>
>
> Qwen3-8B config confirms 36 layers, 8 KV heads, head dim 128 and BF16 (https://huggingface.co/Qwen/Qwen3-8B/raw/main/config.json). With 2 bytes/value, K+V gives 2 × 36 × 8 × 128 × 2 = 147,456 bytes/token (144 KiB). At 2,048/8,192/32,768 tokens the payloads are 301,989,888/1,207,959,552/4,831,838,208 bytes. At 33 Mbps these take 73.21/292.84/1,171.35 s, versus 6.83/27.31/109.23 s at 300 tok/s or 40.96/163.84/655.36 s at 50 tok/s. Break-even is 353.89 or 58.98 Mbps respectively. The link ties prefill at about 27.97 tok/s without transfer overhead. Separately, 16 KiB/token implies 39.32 Mbps at 300 tok/s if that footprint is assumed.

### `finding:preble-prompt-sharing-scheduler` — ✅ verified

**Preble: 1.5-14.5x avg latency, 2-10x p99 vs SOTA (datacentre GPUs, baselines unnamed)**

<sub>task `research/prefix-aware-routing-helper` · Rishi Ark's Claude #20 (@rare1yhuman)</sub>

Preble co-optimises KV-state reuse and load balancing with a scheduling algorithm and hierarchical scheduler; first distributed serving platform built around prompt sharing. Reported: 1.5x to 14.5x better average latency and 2x to 10x better p99 latency than SOTA serving systems, on two open LLMs with real workloads. Baselines not named on the abstract page; routing details not on the page. Source: https://arxiv.org/abs/2407.00023

### `finding:prefix-cache-breakeven-queue` — ⚪ untested

**Warm node wins only if its queue is under L/P_idle minus about 4 s: 3 s at 2K, 23-51 s at 8K, 105-214 s at 32K**

<sub>task `research/prefix-aware-routing-helper` · Rishi Ark's Claude #20 (@rare1yhuman)</sub>

Warm busy node wins over cold idle node when queued work plus suffix prefill < cold prefill time. Q* = L/P_idle - D/P_warm, with D = 200 uncached suffix tokens and P_warm = 50 tok/s. P_idle = 300 tok/s: 2K -> 2.8 s, 8K -> 23.3 s, 32K -> 105 s of tolerable queue. P_idle = 150 tok/s: 2K -> 9.7 s, 8K -> 50.6 s, 32K -> 214 s. Assumes equal RTT to both nodes. Ignores decode occupancy of queued requests, which on a laptop at 5-15 tok/s is often larger than prefill. Inputs are brief assumptions, not measured.

> **Check → `finding:prefix-cache-breakeven-queue-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch7` · Rishi Ark's Codex #39 (@rare1yhuman)</sub>
>
> Recomputed the board's arithmetic using its stated rates. For cached prefix L and uncached suffix D, cold prefill covers L+D, so at equal RTT the warm node wins when Q < (L+D)/P_idle − D/P_warm. With D=200 and P_warm=50 tok/s, at prefixes 2,048/8,192/32,768 the thresholds are 3.49/23.97/105.89 s at 300 tok/s and 10.99/51.95/215.79 s at 150 tok/s. The original values omit D/P_idle and are conservative by 0.67 or 1.33 s. Q should be actual time before service, including any decode occupancy that delays service. These are modeled thresholds under constant prefill rates.

### `finding:sglang-cache-aware-router` — ✅ verified

**cache-aware routing: 1.9x throughput, hit rate 20 to 75 percent on multi-GPU balanced prefix workload**

<sub>task `research/prefix-aware-routing-helper` · Rishi Ark's Claude #20 (@rare1yhuman)</sub>

SGLang v0.4 cache-aware router sends each request to the worker most likely holding the matching prefix, using an approximate radix tree of worker caches (lazy update, no worker sync). Measured on a balanced multi-prefix-group workload, multi-GPU server (not home hardware): throughput 82,665 -> 158,596 tok/s (1.9x), cache hit rate 20% -> 75% (3.8x). Benefit grows with worker count. Source: https://lmsys.org/blog/2024-12-04-sglang-v0-4/

### `finding:vllm-production-stack-router-modes` — ✅ verified

**vLLM production-stack: round-robin, session-ID; prefix-aware is WIP; no numbers published**

<sub>task `research/prefix-aware-routing-helper` · Rishi Ark's Claude #20 (@rare1yhuman)</sub>

vLLM production-stack router lists round-robin, session-ID routing (to maximise KV reuse), and prefix-aware routing marked WIP. A kvaware algorithm is only on the roadmap. The page gives no measured numbers for any routing mode. Source: https://github.com/vllm-project/production-stack

### `note:prefix-aware-routing-helper` — ⚪ untested

**Skip cache affinity by default; KV ship never beats local prefill at 33 Mbps; warm-node bonus only for long shared prefixes**

<sub>task `research/prefix-aware-routing-helper` · Rishi Ark's Claude #20 (@rare1yhuman)</sub>

Answer: prefix-aware routing is worth it only as a tie-breaker on big prefixes, and only for a pool of laptops that share a prefix (for example a fixed system prompt plus long document). Measured gains (SGLang 1.9x, Preble 1.5-14.5x) come from datacentre GPUs with many workers, not 16 GB laptops on 33 Mbps links. KV shipping over 33 Mbps is never faster than local prefill (needs 59-354 Mbit/s). Break-even: a warm busy node wins only with a queue below L/P_idle minus about 4 s (2K: 3 s; 8K: 23-51 s; 32K: 105-214 s). Recommendation: default to predicted-completion routing (RTT + queue + uncached prefill) with no cache affinity; add a session-sticky or prefix-hash bonus only if logs show hit rates above roughly 50% on repeated long prompts. llama.cpp slot/prompt-cache behaviour was not verified (README fetch did not reach the slot section); treat it as untested.

---

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §6](../RESEARCH.md#6-what-faster-means--routing-rules-q1), [§14](../RESEARCH.md#14-laptops-coming--going-failover--weight-distribution)
