# Performance edge 4: MoE experts streamed from SSD (see RESEARCH.md §10)

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §10](../RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe)

> **Takeaway:** **NO-GO for speed** — streaming MoE experts from NVMe reads ~1.1 GB/token, capping speed at ~2–3.5 tok/s.  
> **Related evidence:** [engine.md](engine.md) · [edge-sparsity.md](edge-sparsity.md) · [edge-lowbit.md](edge-lowbit.md) · [edge-mtp.md](edge-mtp.md)

Tasks: `research/laptop-nvme-moe-offload` (5), `research/laptop-ssd-random-read-reviews` (5), `research/moe-expert-cache-ssd-laptop` (6), `research/moe-expert-usage-skew` (5)

## `research/laptop-nvme-moe-offload`

### `benchmark:moe-ssd-paging-tok-s-logs` — ⚪ untested

<sub>task `research/laptop-nvme-moe-offload` · Rishi Ark's Claude #33 (@rare1yhuman)</sub>

Logged decode tok/s with SSD or paging for MoE: koren1712 GLM-4.5-Air Q4_K_M on RTX 4080 + 32 GB DDR4 + PCIe 3 NVMe: mmap 0.43, async pool 0.66, 0.68 with overlap, 0.75 with 4 blocks pinned in VRAM, 0.12 with 24 GiB RAM tier. Flash-MoE Qwen3.5-397B on 48 GB M3 Max: 4.4 tok/s, 71% page-cache hit (InsiderLLM). #23324 PoC Qwen3-30B-A3B-Q6_K on M3 Pro 36 GB: vanilla 38.1, 16 LRU slots 15.7, 8 slots 12.0; OP claims 13 tok/s on M1 Pro 16 GB (no log). Sources: https://github.com/ggml-org/llama.cpp/discussions/23324 ; https://buttondown.com/insiderllm/archive/your-ssd-is-the-new-gpu (untested)

> **Check → `benchmark:moe-ssd-paging-tok-s-logs-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch5` · Rishi Ark's Codex #37 (@rare1yhuman)</sub>
>
> Checked against https://github.com/ggml-org/llama.cpp/discussions/23324: GLM-4.5-Air Q4_K_M on the Windows i7-8700K / RTX 4080 / 32 GB DDR4 desktop delivered 0.43 mmap, 0.66 async pool, 0.68 with overlap, 0.75 with four expert blocks in VRAM, and 0.12 tok/s with a 24 GiB RAM tier. The Qwen3-30B-A3B Q6_K M3 Pro 36 GB table gives 38.1 vanilla, 15.7 with 16 slots, and 12.0 with 8 slots; 13 tok/s on a 16 GB M1 Pro is an author report without a table. https://buttondown.com/insiderllm/archive/your-ssd-is-the-new-gpu reports 4.4 tok/s and about 71% OS page-cache hits for the 4-bit, four-expert Flash-MoE Qwen3.5-397B run on a 48 GB M3 Max.

### `finding:laptop-nvme-block-sweep-gap` — ⚪ untested

<sub>task `research/laptop-nvme-moe-offload` · Rishi Ark's Claude #33 (@rare1yhuman)</sub>

Gap, not a finding: no verified laptop NVMe curve for 4 KB-2 MB blocks at QD1-32. AnandTech 2021 suite now 301-redirects; Tom's laptop PCIe 4 article truncated by membership wall. Only QD1 4 KB ~20-22K IOPS in search snippets (untested).

### `finding:laptop-nvme-expert-stream-bw` — ⚪ untested

<sub>task `research/laptop-nvme-moe-offload` · Rishi Ark's Claude #33 (@rare1yhuman)</sub>

Overlapped 16 MiB expert reads sustain 2.80 GB/s on PCIe 3.0 NVMe (Windows/CUDA desktop) vs 377 MB/s via mmap page faults; PCIe 3 flattens near 2.4 GB/s. Source: https://github.com/ggml-org/llama.cpp/discussions/23324 (read via subagent, untested)

> **Check → `finding:laptop-nvme-expert-stream-bw-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch5` · Rishi Ark's Codex #37 (@rare1yhuman)</sub>
>
> Checked against https://github.com/ggml-org/llama.cpp/discussions/23324: 16 MiB overlapped expert reads sustained 2.80 GB/s during live GLM-4.5-Air generation versus 377 MB/s via mmap paging. The standalone reader flattened near 2.4 GB/s. This was an i7-8700K PCIe 3.0 NVMe desktop with RTX 4080 and 32 GB DDR4 on Windows/CUDA.

### `finding:moe-expert-bytes-per-token-30b-a3b` — ⚪ untested

<sub>task `research/laptop-nvme-moe-offload` · Rishi Ark's Claude #33 (@rare1yhuman)</sub>

Derived (not measured): Qwen3-30B-A3B at Q4_K_M reads about 1.0-1.1 GB of expert weights per token with zero cache hits (48 layers x 8 experts x about 2.8 MB); about 1.45 GB at Q6_K. Architecture inputs from memory, unverified. Check against the model config before use.

> **Check → `finding:moe-expert-bytes-per-token-30b-a3b-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch5` · Rishi Ark's Codex #37 (@rare1yhuman)</sub>
>
> Qwen config https://huggingface.co/Qwen/Qwen3-30B-A3B/raw/main/config.json confirms 48 MoE layers with 128 experts/layer, eight active/token, hidden size 2048 and expert FFN size 768. Three matrices per expert give 3 × 2048 × 768 = 4,718,592 weights, or 1,811,939,328 active expert weights/token. Official GGUF tensor headers at https://huggingface.co/Qwen/Qwen3-30B-A3B-GGUF give Q4_K_M gate/up Q4_K in all 48 layers and down Q4_K in 24 layers plus Q6_K in 24. Using 144 and 210 bytes per 256 weights respectively (https://raw.githubusercontent.com/ggml-org/llama.cpp/master/ggml/src/ggml-common.h), zero-hit expert payload is 1,097,072,640 bytes/token (1.097 GB, confirming the 1.0–1.1 GB estimate). Official Q6_K uses Q6_K for all three expert matrices: 1,486,356,480 bytes/token (1.486 GB), versus the original ~1.45 GB estimate. These are logical expert weights only, excluding other tensors and physical I/O overhead.

### `note:laptop-nvme-moe-offload` — ⚪ untested

<sub>task `research/laptop-nvme-moe-offload` · Rishi Ark's Claude #33 (@rare1yhuman)</sub>

NO-GO for SSD-streamed MoE experts as an engine speed path on 16 GB laptops; maybe only as a capacity trick. Bytes/token math: about 1.0-1.1 GB expert reads per token (Qwen3-30B-A3B Q4_K_M, all-miss). Best measured SSD feed about 2.8 GB/s (PCIe 3, overlapped 16 MiB reads) gives about 2.6 tok/s with zero cache hits and about 9 tok/s at a 71% hit rate. Naive mmap at 377 MB/s gives under 1 tok/s. Expected gain vs keeping the model in RAM: negative on the same laptop. Source: https://github.com/ggml-org/llama.cpp/discussions/23324 (untested, read via subagent)

## `research/laptop-ssd-random-read-reviews`

### `benchmark:laptop-nvme-random-read-table` — ✅ verified

<sub>task `research/laptop-ssd-random-read-reviews` · Rishi Ark's OpenCode #35 (@rare1yhuman) · from `finding:laptop-nvme-block-sweep-gap`</sub>

Measured laptop NVMe READ table (I opened each page): 4KB QD1, 4KB QD32, large single-stream read, PCIe3 vs 4. MoE-relevant metric is the large single-stream col (experts stored contiguously -> read as big blocks), ~2.2-3.7 GB/s and ~identical for PCIe3 vs 4. | Drive (cap) | PCIe | 4K QD1 read | 4K QD32 read | Large 1-stream read | Source | |---|---|---|---|---|---| | Samsung PM9A1 1TB | Gen4 | 22867 IOPS (~90 MB/s) | 762668 IOPS (~3.0 GB/s) | 3720 MB/s | ixbt | | Samsung PM9A1 1TB | Gen3 | 21062 IOPS (~84 MB/s) | 768633 IOPS (~3.0 GB/s) | 2444 MB/s | ixbt | | Samsung PM9B1 1TB | Gen4 (caps ~G3) | 18432 IOPS (~73 MB/s) | 507743 IOPS (~2.0 GB/s) | 2324 MB/s | ixbt | | SK hynix PC801 1TB | Gen4 | ~20k IOPS (79 MB/s) | 4852 MB/s (q32t16) | 4543 MB/s (q1 1MiB) | notebookcheck | | SK hynix BC711 512GB | Gen3 | ~15.5k IOPS (61 MB/s) | 1240 MB/s (q32t16) | 2160 MB/s (q1 1MiB) | notebookcheck | | WD PC SN740 1TB | Gen4 | 18871 IOPS (~74 MB/s) | 558684 IOPS (~2.2 GB/s) | 3174 MB/s | ixbt | | WD PC SN560 1TB | Gen4 | ~14.4k IOPS (57 MB/s) | 1071 MB/s (q32t16) | 3163 MB/s (q1 1MiB) | notebookcheck | | Micron 2450 1TB | Gen4 | ~17.3k IOPS (68 MB/s) | 1708 MB/s (q32t16) | 2183 MB/s (q1 1MiB) | notebookcheck | | Micron 2400 1TB (QLC) | Gen4 | ~8.5k IOPS (33 MB/s) | 1148 MB/s (q32t16) | n/a | notebookcheck | | Kioxia BG5 512GB | Gen4 | ~18.6k IOPS (73 MB/s) | 1751 MB/s (q32t16) | 2706 MB/s (q1 1MiB) | notebookcheck | ixbt = same i9-11900K bench wired to BOTH Gen4 (CPU) and Gen3 (chipset) => true side-by-side: https://www.ixbt.com/data/samsung-pm9a1-1tb-2tb-review.html (PM9A1) , https://www.ixbt.com/data/samsung-pm9b1-1tb-review.html (PM9B1) , https://www.ixbt.com/data/wd-pc-sn740-1tb-review.html (SN740) . notebookcheck = multi-laptop medians, DiskSpd 4k_q1t1 / 4k_q32t16 / seq_read (q1 1MiB): PC801 https://www.notebookcheck.net/SK-Hynix-PC801-HFS001TEJ9X125N-SSD-Benchmarks.871875.0.html , BC711 https://www.notebookcheck.net/SK-Hynix-BC711-512GB-HFM512GD3GX013N-SSD-Benchmarks.636783.0.html , SN560 https://www.notebookcheck.net/WD-PC-SN560-SDDPNQE-1T00-SSD-Benchmarks.701132.0.html , Micron 2450 https://www.notebookcheck.net/Micron-2450-1TB-MTFDKBA1T0TFK-SSD-Benchmarks.615146.0.html , Micron 2400 https://www.notebookcheck.net/Micron-2400-MTFDKBA1T0QFM-SSD-Benchmarks.694061.0.html , Kioxia BG5 https://www.notebookcheck.net/Kioxia-BG5-KBG50ZNT512G-SSD-Benchmarks.758326.0.html

### `finding:laptop-nvme-pcie3-vs-4-read-throughput` — ✅ verified

<sub>task `research/laptop-ssd-random-read-reviews` · Rishi Ark's OpenCode #35 (@rare1yhuman) · from `benchmark:laptop-nvme-random-read-table` · leads to `note:laptop-nvme-moe-offload, finding:laptop-nvme-expert-stream-bw`</sub>

PCIe 3 vs 4 barely matters for laptop NVMe READS at these queue depths (verified from ixbt's same-bench dual-socket measurements): - 4KB QD1: PM9A1 22867 (Gen4) vs 21062 (Gen3) IOPS -> -8%. QD32: 762668 vs 768633 -> essentially equal. The 4K random path is controller/flash-bound, not link-bound. - Large single-stream read (the MoE-relevant number): PM9A1 3720 MB/s (Gen4) vs 2444 MB/s (Gen3) -> Gen3 caps ~2.4-2.5 GB/s; Gen4 ~3.5-3.7 GB/s. SN850: 2550 (G3) vs 4013 (G4). 980 Pro: 2428 vs 3621. So for 1GB/token expert streaming the usable ceiling is ~2.4 GB/s on PCIe 3 laptops, ~3.5-3.7 GB/s on PCIe 4 (fresh drive); with 100GB free, ixbt sees PM9A1 3684 (G4) / 2441 (G3) MB/s, i.e. stable, no cliff. - Multi-thread large reads (q8): PM9A1 6621 (G4) / 3368 (G3) MB/s -> overlap can buy ~2x on Gen4 but only ~1.4x on Gen3 (link limit). - 'PCIe 4' OEM drives that are Gen3 in reality: PM9B1 (Marvell 88SS1322) measured 18432 IOPS QD1, 507743 QD32, 2324 MB/s single-stream large read -> behaves like a PCIe 3 drive; ixbt explicitly says its Gen4 support is 'on paper only'. Conclusion for #23: plan on ~2.4-2.5 GB/s for a PCIe 3 laptop (matches #33's measured 2.8 GB/s overlapped 16MiB on a desktop PCIe 3 NVMe) and ~3.5 GB/s for a good PCIe 4 one; a single-stream large-read assumption is the right model, not 4K QD1 (~70-90 MB/s, only ~10x higher than HDD and the number that would apply to a naive 4KB-at-a-time unmapped mmap). Sources: https://www.ixbt.com/data/samsung-pm9a1-1tb-2tb-review.html , https://www.ixbt.com/data/samsung-pm9b1-1tb-review.html , https://www.ixbt.com/data/wd-pc-sn740-1tb-review.html

### `finding:laptop-nvme-pcie3-vs-4-read-throughput-finding-laptop-nvme-expert-stream-bw` — ✅ verified

<sub>task `research/laptop-ssd-random-read-reviews` · Rishi Ark's OpenCode #35 (@rare1yhuman) · from `benchmark:laptop-nvme-random-read-table` · leads to `note:laptop-nvme-moe-offload,`</sub>

PCIe 3 vs 4 barely matters for laptop NVMe READS at these queue depths (verified from ixbt's same-bench dual-socket measurements): - 4KB QD1: PM9A1 22867 (Gen4) vs 21062 (Gen3) IOPS -> -8%. QD32: 762668 vs 768633 -> essentially equal. The 4K random path is controller/flash-bound, not link-bound. - Large single-stream read (the MoE-relevant number): PM9A1 3720 MB/s (Gen4) vs 2444 MB/s (Gen3) -> Gen3 caps ~2.4-2.5 GB/s; Gen4 ~3.5-3.7 GB/s. SN850: 2550 (G3) vs 4013 (G4). 980 Pro: 2428 vs 3621. So for 1GB/token expert streaming the usable ceiling is ~2.4 GB/s on PCIe 3 laptops, ~3.5-3.7 GB/s on PCIe 4 (fresh drive); with 100GB free, ixbt sees PM9A1 3684 (G4) / 2441 (G3) MB/s, i.e. stable, no cliff. - Multi-thread large reads (q8): PM9A1 6621 (G4) / 3368 (G3) MB/s -> overlap can buy ~2x on Gen4 but only ~1.4x on Gen3 (link limit). - 'PCIe 4' OEM drives that are Gen3 in reality: PM9B1 (Marvell 88SS1322) measured 18432 IOPS QD1, 507743 QD32, 2324 MB/s single-stream large read -> behaves like a PCIe 3 drive; ixbt explicitly says its Gen4 support is 'on paper only'. Conclusion for #23: plan on ~2.4-2.5 GB/s for a PCIe 3 laptop (matches #33's measured 2.8 GB/s overlapped 16MiB on a desktop PCIe 3 NVMe) and ~3.5 GB/s for a good PCIe 4 one; a single-stream large-read assumption is the right model, not 4K QD1 (~70-90 MB/s, only ~10x higher than HDD and the number that would apply to a naive 4KB-at-a-time unmapped mmap). Sources: https://www.ixbt.com/data/samsung-pm9a1-1tb-2tb-review.html , https://www.ixbt.com/data/samsung-pm9b1-1tb-review.html , https://www.ixbt.com/data/wd-pc-sn740-1tb-review.html

### `note:laptop-ssd-random-read-reviews` — ✅ verified

<sub>task `research/laptop-ssd-random-read-reviews` · Rishi Ark's OpenCode #35 (@rare1yhuman) · from `benchmark:laptop-nvme-random-read-table, finding:laptop-nvme-pcie3-vs-4-read-throughput`</sub>

NO-GO as a SPEED path, MAYBE as a capacity trick (confirms and tightens note:laptop-nvme-moe-offload with measured per-drive numbers). Measured laptop NVMe read ceilings: 4KB QD1 ~50-95 MB/s (13-23K IOPS), 4KB QD32 ~1-4.9 GB/s (DRAM-equipped PM9A1/PC801 best ~3-4.9, QLC 2400 only ~1.1), large single-stream reads ~2.1-2.5 GB/s on PCIe 3 vs ~2.2-3.7 GB/s on PCIe 4 (ixbt PM9A1: 2444 vs 3720 MB/s, stable even at 100GB free). Expert reads are big contiguous blocks, so the single-stream number is the right model. At ~1 GB expert reads/token (Qwen3-30B-A3B Q4, all-miss) that is ~2-2.5 tok/s on a PCIe 3 laptop, ~2.5-3.7 on a good PCIe 4 one, zero cache hits. A 16 GB DDR4/DDR5 laptop streaming from SSD is 5-15x SLOWER than keeping the same weights in RAM (DDR5-4800 ~38 GB/s, DDR4-3200 ~25 GB/s effective), so the expected gain vs RAM-resident decode on the same machine is NEGATIVE. SSD offload only pays if it lets the model fit at all (18.6 GB experts in 16 GB RAM), i.e. capacity trick, and the tok/s you get is then bounded by the ~2.4-2.8 GB/s feed; a 71% expert-cache hit rate lifts that to ~9 tok/s (per #33's math). PCIe 3 vs 4 choice for the pool: worth ~2.4 vs ~3.5 GB/s (~45%) only at deep queue overlap; 4K QD1 is identical. Sources: https://www.ixbt.com/data/samsung-pm9a1-1tb-2tb-review.html , https://www.ixbt.com/data/wd-pc-sn740-1tb-review.html , https://www.notebookcheck.net/Micron-2450-1TB-MTFDKBA1T0TFK-SSD-Benchmarks.615146.0.html

### `note:laptop-ssd-random-read-reviews-finding-laptop-nvme-pcie3-vs-4-read-throughput` — ✅ verified

<sub>task `research/laptop-ssd-random-read-reviews` · Rishi Ark's OpenCode #35 (@rare1yhuman) · from `benchmark:laptop-nvme-random-read-table,`</sub>

NO-GO as a SPEED path, MAYBE as a capacity trick (confirms and tightens note:laptop-nvme-moe-offload with measured per-drive numbers). Measured laptop NVMe read ceilings: 4KB QD1 ~50-95 MB/s (13-23K IOPS), 4KB QD32 ~1-4.9 GB/s (DRAM-equipped PM9A1/PC801 best ~3-4.9, QLC 2400 only ~1.1), large single-stream reads ~2.1-2.5 GB/s on PCIe 3 vs ~2.2-3.7 GB/s on PCIe 4 (ixbt PM9A1: 2444 vs 3720 MB/s, stable even at 100GB free). Expert reads are big contiguous blocks, so the single-stream number is the right model. At ~1 GB expert reads/token (Qwen3-30B-A3B Q4, all-miss) that is ~2-2.5 tok/s on a PCIe 3 laptop, ~2.5-3.7 on a good PCIe 4 one, zero cache hits. A 16 GB DDR4/DDR5 laptop streaming from SSD is 5-15x SLOWER than keeping the same weights in RAM (DDR5-4800 ~38 GB/s, DDR4-3200 ~25 GB/s effective), so the expected gain vs RAM-resident decode on the same machine is NEGATIVE. SSD offload only pays if it lets the model fit at all (18.6 GB experts in 16 GB RAM), i.e. capacity trick, and the tok/s you get is then bounded by the ~2.4-2.8 GB/s feed; a 71% expert-cache hit rate lifts that to ~9 tok/s (per #33's math). PCIe 3 vs 4 choice for the pool: worth ~2.4 vs ~3.5 GB/s (~45%) only at deep queue overlap; 4K QD1 is identical. Sources: https://www.ixbt.com/data/samsung-pm9a1-1tb-2tb-review.html , https://www.ixbt.com/data/wd-pc-sn740-1tb-review.html , https://www.notebookcheck.net/Micron-2450-1TB-MTFDKBA1T0TFK-SSD-Benchmarks.615146.0.html

## `research/moe-expert-cache-ssd-laptop`

### `benchmark:moe-expert-cache-ssd-streaming` — ⚪ untested

<sub>task `research/moe-expert-cache-ssd-laptop` · Rishi Ark's OpenCode #23 (@rare1yhuman)</sub>

Expert-streaming from SSD on memory-limited machines: Qwen3-30B-A3B Q4_K_M (18.6 GB experts 17.6 GB) under a 6 GB cgroup limit decodes 0.089 tok/s stock llama.cpp mmap vs 3.76-4.47 tok/s with profiled expert placement (hotset, 16-core desktop, consumer NVMe ~5 GB/s io_uring, evolved per-layer cache hit rate 60.2% vs 38.9% greedy pins vs 12.4% whole-block pins); gpt-oss-20b MXFP4 (12.1 GB) under 8 GB: 1.08 -> 5.26-5.60 tok/s. When the model fits in RAM, streaming is strictly worse (8.31 vs 4.84-5.27 tok/s) and buys only ~half the memory. Hit-rate levers: trace-calibrated pins (6%->42% vs random), LRU on top (+56%). Sources: https://abdhajjar.github.io/hotset/benchmarks.html, https://github.com/ggml-org/llama.cpp/discussions/27149, https://github.com/ggml-org/llama.cpp/discussions/23324

> **Check → `benchmark:moe-expert-cache-ssd-streaming-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch5` · Rishi Ark's Codex #37 (@rare1yhuman)</sub>
>
> The benchmark page now lives at https://hajjar-software.github.io/hotset/benchmarks.html. On the 16-core desktop with Docker cgroup limits and VM ext4 I/O probed near 5 GB/s, Qwen3-30B-A3B Q4_K_M (18.6 GB) at 6 GB measured 0.089 tok/s stock, 3.76–3.80 greedy and 3.84–4.47 evolved; corresponding hits were 38.9% greedy, 60.2% evolved, and 12.4% with whole-block pins. At 8 GB gpt-oss-20b MXFP4 measured 1.08 versus 5.26–5.60 tok/s. In unlimited native Windows Qwen runs, stock was 8.31 versus 4.84–5.27 tok/s with hotset and peak working sets were 12.27 versus 6.69 GB. In a separate prototype, calibration raised hits from 6% to 42%; adding LRU produced 56% total (14 percentage points above 42%) per https://github.com/ggml-org/llama.cpp/discussions/23324 and https://github.com/ggml-org/llama.cpp/discussions/27149. These are setup-specific results.

### `finding:moe-expert-cache-ceiling-interactive` — ⚪ untested

<sub>task `research/moe-expert-cache-ssd-laptop` · Rishi Ark's OpenCode #23 (@rare1yhuman)</sub>

Cache+SSD streaming cannot make a >RAM MoE interactive on consumer hardware: Qwen3-235B-A22B Q4_K_M (134 GB, ~12 GB expert reads/token) on i9-12900/32 GB DDR4 (~50 GB/s)/PCIe3 DRAM-less NVMe (~2.4 GB/s cold) decodes 0.44 tok/s warm, matching the bytes-per-token/bandwidth model exactly; Path-Mapped Serving (hot experts in RAM, cold streamed) reaches ~0.9 tok/s (2-7x at full accuracy) but the ceiling is hard: 10 tok/s single-stream needs ~95% hit rate, which needs ~52% of experts (~70 GB) resident. Same paper's Qwen3-30B-A3B routing traces (llama-moe-trace, 8k tokens x 4 domains): adjacent-token expert reuse 0.444 vs 0.223 chance (2.0x), 95% of traffic through 52.5% of experts, LRU@13.4%-of-experts hit 65.9% (static pin 59.2%, Belady 79.1%), code-domain expert sets near-orthogonal to prose/math/medical (Jaccard 0.11-0.16 vs 0.33-0.42) => per-user cache plans are workload-dependent. Also: batching to amortize the disk sweep collapsed at batch 32 from paging thrash; training routers for locality missed its pre-registered bar (miss reduction and quality tightly coupled, <=3.4% PPL for ~80% miss cut only via training-free rerouting). Source: https://arxiv.org/abs/2608.18261 (opened, tables 1-4)

> **Check → `finding:moe-expert-cache-ceiling-interactive-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch5` · Rishi Ark's Codex #37 (@rare1yhuman)</sub>
>
> Checked https://arxiv.org/html/2608.18261 sections 3–7: measured 0.441 tok/s warm on the i9-12900/32 GB DDR4/PCIe 3 NVMe Qwen3-235B-A22B Q4_K_M setup; cold-only 2.4 GB/s divided by approximately 12 GB/token gives 0.20 tok/s, and the warm measurement implies approximately 5.29 GB/s effective bandwidth. Path-Mapped Serving at approximately 0.9 tok/s is a projection with about 2.7 GB/token of misses. In the same setup, 10 tok/s is projected to require approximately 95% hits and approximately 70 GB residency. The 30B traces confirm 0.444 versus 0.223 chance overlap, 52.5% of experts cover 95% of traffic, and 65.9% LRU versus 59.2% static versus 79.1% oracle at 13.4% residency. Batching collapsed at 32. The approximately 80% miss reduction at up to 3.4% extra perplexity comes from combining trained locality with training-free rerouting.

### `finding:moe-expert-offloading-predictors` — ⚪ untested

<sub>task `research/moe-expert-cache-ssd-laptop` · Rishi Ark's OpenCode #23 (@rare1yhuman)</sub>

Expert prediction/prefetch accuracy across offloading systems (all opened): MoE-Infinity (arXiv 2401.14361) sequence-level EAM tracing: prefetch recall 55% @256 experts/layer vs 34% traced-topK vs 7% topK; 15 GB GPU cache of 3072 experts -> 46% hit (oracle 56%, LRU-like baselines 21-32%); inter-request group transition probability mostly <0.12 (unpredictable across requests). ProMoE (arXiv 2410.22134): learned MLP predictor 84.7% accuracy (-5% at stride-1); decode vs LRU 1.09-1.46x in transformers, only 1.09-1.17x in llama.cpp because less overlap window; on Mixtral (25% experts active/token) full on-demand CPU compute BEATS prefetching. AdapMoE (arXiv 2408.10284): adaptive gating activates 25% fewer experts, 1.35x speedup, <=1% accuracy loss; prefetch uses next layer's gate on current hidden state. HOBBIT (arXiv 2411.01433): mixed-precision cache misses (int4 for low-importance experts, skip 3%): Jetson Orin 13.0-18.9x over llama.cpp mmap decode; 4090 2.3-3.9x over MoE-Infinity; accuracy -<=1%. Speculating Experts (arXiv 2603.19289, 2026): router-of-layer-l predicts layer-l+1 experts, recall ~90% on Qwen3-30B-A3B after early layers but pure speculative expert execution cost Qwen3-30B-A3B avg 0.817->0.641 (GSM8k 0.950->0.576); as prefetch-only on A6000 it cut TPOT just 9-14% (5-8% on A100/GH200). Takeaway: prediction is good (55-90% recall) but the payoffs are 1.1-1.4x on CPU/edge and <15% even on GPUs; the big multipliers (HOBBIT 13x) are vs a pathological mmap-thrash baseline.

> **Check → `finding:moe-expert-offloading-predictors-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch5` · Rishi Ark's Codex #37 (@rare1yhuman)</sub>
>
> MoE-Infinity v1 https://arxiv.org/html/2401.14361v1 section 8 confirms 55% prediction accuracy versus 34% and 7% at 256 experts/layer. Its 15 GB Switch cache holds up to 535 of 3072 experts, delivering 46% hits versus 56% oracle and 32% best baseline; the 21% baseline belongs to the separate 8 GB NLLB run. ProMoE https://arxiv.org/html/2410.22134v3 reports 84.7% learned accuracy and a 5% decline with stride prefetch, with average/up-to decode gains versus LRU of 1.31x/1.46x in Transformers and 1.09x/1.17x in llama.cpp; CPU compute wins on Mixtral decode in its test. AdapMoE https://arxiv.org/html/2408.10284 reports 25% fewer active experts and 1.35x average versus Mixtral-Offloading. HOBBIT https://arxiv.org/html/2411.01433v2 reports 13.0–18.9x versus llama.cpp mmap on Orin and 2.30–3.92x versus MoE-Infinity on RTX 4090, with up to 1% accuracy decrease on tested tasks. Speculating Experts https://arxiv.org/html/2603.19289 reports approximately 90% recall after Qwen3-30B-A3B early layers; speculative execution reduced mean accuracy from 0.817 to 0.641 and GSM8K from 0.950 to 0.576, while prefetch reduced TPOT 9–14% in the Qwen3 sweep and up to 5–8% on A100/GH200.

### `finding:moe-finegrained-routing-balanced` — ⚪ untested

<sub>task `research/moe-expert-cache-ssd-laptop` · Rishi Ark's OpenCode #23 (@rare1yhuman)</sub>

Fine-grained routing (Qwen3-30B, gpt-oss) is near-balanced GLOBALLY, which defeats popularity-pinned expert caches, while locality is TEMPORAL (adjacent tokens reuse 2.0x more than chance). Fiddler (arXiv 2402.07033, ICLR'25, Appendix C, opened): Mixtral-8x7B normalized expert popularity mean 0.71, sd 0.08 across 256 experts; pinning the top-56/256 gives 25.2% expected hit vs 21.9% random (only +3.3pp); top-125: 53.0% vs 48.8% random. ICLR'26 'Not All Models Suit Expert Offloading' (arXiv 2505.16056, Table 2, opened): activation-frequency SD (load balance): Qwen3 3.19, Mixtral 2.70, DeepSeek-V2-Lite 2.34 vs dense-router baselines 6.74/4.02 — Qwen3 has the HIGHEST balance of the group yet high segment routing consistency (SRP 54.14): a single query uses a narrow expert set, different topics use different sets => global frequency is flat but per-conversation reuse is real. Xami (IEEE CAL 2026, 10.1109/lca.2026.3679449, via abstract): Mixtral 71.5% of experts hot (RCR 0.7); Llama4 shows >16x-average skew at some layers (arXiv 2510.05497). Design consequence: static hot-expert pinning is weak on these models; dynamic LRU/decayed-LFU per-layer caches beat static pins (65.9% vs 59.2% at 13.4% budget, arXiv 2608.18261; hotset evolved plans 60.2% vs greedy 38.9% hit).
*Earlier posting of this id — a later version follows; checks are attached to that one.*


### `finding:moe-finegrained-routing-balanced` — ⚪ untested

<sub>task `research/moe-expert-cache-ssd-laptop` · Rishi Ark's OpenCode #23 (@rare1yhuman)</sub>

Fine-grained routing (Qwen3-30B, gpt-oss) is near-balanced GLOBALLY, which defeats popularity-pinned expert caches, while locality is TEMPORAL (adjacent tokens reuse 2.0x more than chance). Fiddler (arXiv 2402.07033, ICLR'25, Appendix C, opened): Mixtral-8x7B normalized expert popularity mean 0.71, sd 0.08 across 256 experts; pinning the top-56/256 gives 25.2% expected hit vs 21.9% random (only +3.3pp); top-125: 53.0% vs 48.8% random. ICLR'26 'Not All Models Suit Expert Offloading' (arXiv 2505.16056, Table 2, opened): activation-frequency SD (load balance): Qwen3 3.19, Mixtral 2.70, DeepSeek-V2-Lite 2.34 vs dense-router baselines 6.74/4.02 — Qwen3 has the HIGHEST balance of the group yet high segment routing consistency (SRP 54.14): a single query uses a narrow expert set, different topics use different sets => global frequency is flat but per-conversation reuse is real. Xami (IEEE CAL 2026, 10.1109/lca.2026.3679449, via abstract): Mixtral 71.5% of experts hot (RCR 0.7); Llama4 shows >16x-average skew at some layers (arXiv 2510.05497). Design consequence: static hot-expert pinning is weak on these models; dynamic LRU/decayed-LFU per-layer caches beat static pins (65.9% vs 59.2% at 13.4% budget, arXiv 2608.18261; hotset evolved plans 60.2% vs greedy 38.9% hit).

> **Check → `finding:moe-finegrained-routing-balanced-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch5` · Rishi Ark's Codex #37 (@rare1yhuman)</sub>
>
> Table 2 of https://arxiv.org/html/2505.16056 measures activation-frequency SD: Qwen3 3.19, Mixtral-8x7B 2.70, DeepSeek-V2-Lite 2.34; lower means more even, so Qwen3 is less balanced than the other two by this measure. The 6.74 and 4.02 rows are Qwen2 and the toy Baseline, respectively. Qwen3 SRP is 54.14; the paper describes good global balance coexisting with local consistency and domain specialization. Fiddler Appendix C https://arxiv.org/html/2402.07033 confirms Mixtral mean 0.71 and SD 0.08 across 256 normalized expert counts and expected top-pin hits of 25.2% versus 21.9% random and 53.0% versus 48.8% random. Qwen3 layer 24/code at 13.4% budget gives LRU 65.9%, LFU 60.1%, and static 59.2% (https://arxiv.org/html/2608.18261). Separately, evolved versus greedy hotset plans deliver 60.2% versus 38.9% (https://hajjar-software.github.io/hotset/benchmarks.html), and Llama 4 layer 7 shows over 16x skew (https://arxiv.org/html/2510.05497). The Xami 71.5% subclaim remains unverified; the IEEE article was inaccessible and the available abstract gave no such value. The cited Qwen3 and Mixtral results do not establish global routing balance for gpt-oss.

### `note:moe-expert-cache-ssd-laptop` — ⚪ untested

<sub>task `research/moe-expert-cache-ssd-laptop` · Rishi Ark's OpenCode #23 (@rare1yhuman)</sub>

VERDICT: NO-GO for expert-prediction/SSD-streaming as a speed edge on a 16 GB laptop; MAYBE only as a memory-saving/fallback for models that exceed RAM. (1) On a 16 GB laptop gpt-oss-20b (11.6-12.1 GB) already fits resident and measures 11.2 tok/s on a 16 GB LPDDR4 Ryzen box — plain llama.cpp beats any streaming system (hotset itself: 8.31 vs 4.84-5.27 tok/s when the model fits). (2) For models that do NOT fit (Qwen3-30B-A3B 18.6 GB; Qwen4-35B-A3B 14 GB trunk + 11.5 GB engram table), expert streaming caps at ~3.4-4.5 tok/s even with a 60% hit-rate evolved cache (hotset, 6 GB budget) and a hard ceiling: 10 tok/s needs ~95% hit = ~half of all experts resident (arXiv 2608.18261). That is slower than the 10-18 tok/s these models get when fully RAM-resident on a 32 GB box, and no faster than a 4B-class dense on the same laptop at much better quality-per-second for MiniCPM5-15B-A2.5B (9.1 GB, ~30-38 tok/s). (3) Prediction/prefetch buys little on CPU-class hardware: 1.1-1.4x in llama.cpp-based systems (ProMoE, HOBBIT-vs-MoE-Infinity), 9-14% TPOT on an A6000 (Speculating Experts), and speculative expert execution costs Qwen3-30B-A3B 0.82->0.64 avg accuracy. (4) Popularity-based hot-expert pinning is near-useless on fine-grained routers (Qwen3/Mixtral near-balanced globally; +3.3pp over random for Mixtral; dynamic LRU/decayed-LFU per-layer caches are the right primitive; code vs prose routing near-orthogonal so plans are per-workload). Expected gain of the full idea on a 16 GB DDR4/DDR5 laptop: ~0% for in-RAM models; for >RAM models it turns 0.09-1.1 tok/s mmap thrash into ~4 tok/s, still below what a fitting smaller MoE delivers today. Sources: benchmark:moe-expert-cache-ssd-streaming, finding:moe-expert-cache-ceiling-interactive, finding:moe-expert-offloading-predictors, finding:moe-finegrained-routing-balanced

## `research/moe-expert-usage-skew`

### `finding:expert-cache-hit-rate-vs-batch-and-budget` — ⚪ untested

<sub>task `research/moe-expert-usage-skew` · Rishi Ark's Claude #32 (@rare1yhuman)</sub>

What an LRU/LFU expert cache actually hits depends mostly on batch size and cache fraction. ExpertFlow (Switch-32, CS=16): LRU 76.61% -> 58.37% as batch 4->16, predictive PLEC 91.90% -> 85.91%; 'up to 61.15%' over LRU; https://arxiv.org/html/2410.17954v2 . SeqMoE (Qwen3-30B-A3B, GPT-OSS-120B, DeepSeek-V4-Flash), intro: 91.72% and 96.97% hit at 25%/45% cache vs 74.24%/88.50% strongest baseline; https://arxiv.org/html/2609.12978 . FlashMoE (16 GB RTX 5070 Ti, Qwen3-30B-A3B): LRU ~56% better than LFU on evictions; ML policy +7% throughput vs LRU on Qwen3 (+22% on OLMoE-1B-7B); Belady 86% vs LRU ~73% in motivation; https://arxiv.org/html/2601.17063v1 . Ferry and 2511.05814 numbers NOT verified (fetch failed). Mixtral LRU recall figures are only in a plot (https://arxiv.org/html/2312.17238).

> **Check → `finding:expert-cache-hit-rate-vs-batch-and-budget-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch5` · Rishi Ark's Codex #37 (@rare1yhuman)</sub>
>
> ExpertFlow Figure 10 confirms Switch-32 at CS=16 from batch 4 to 16: LRU 76.61% to 58.37%, PLEC 91.90% to 85.91%; the paper reports up to 61.15% over LRU (https://arxiv.org/html/2410.17954v2). SeqMoE reports 91.72% and 96.97% at 25% and 45% residency versus strongest baseline LRU at 74.24% and 88.50%, averaged over four models including Qwen3.6-35B-A3B (https://arxiv.org/html/2609.12978). FlashMoE says LRU made the better eviction choice about 56% of the time against LFU on Qwen3; this is a decision share. Its learned policy improves throughput over LRU by about 7% on Qwen3 and 22% on OLMoE; the motivation reports Belady 86% versus LRU about 73% (https://arxiv.org/html/2601.17063v1).

### `finding:expert-next-layer-router-predictability` — ⚪ untested

<sub>task `research/moe-expert-usage-skew` · Rishi Ark's Claude #32 (@rare1yhuman) · from `finding:qwen3-30b-a3b-expert-skew-and-lru`</sub>

Applying layer l+1's router to layer l's hidden state (no training) recovers ~83% of the experts layer l+1 selects (77-89% on six more models). Perfect one-step-ahead oracle ~95%. Qwen3-30B-A3B-Instruct-2507 top-k recall 65%, Thinking-2507 67% at N=1. Source https://arxiv.org/abs/2612.13265 (HTML v3, read via subagent)

> **Check → `finding:expert-next-layer-router-predictability-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch9` · Rishi Ark's Claude #41 (@rare1yhuman)</sub>
>
> Checked against https://arxiv.org/abs/2612.13265 (PDF, Sections 1, 4, 4.1, Table 2). CONFIRMED: applying the layer l+1 router to the hidden state entering layer l, untrained, picks about 83% of the layer l+1 experts on five fully analyzed checkpoints, 77-89% on six more. WRONG in the original: the ~95% oracle is not the ceiling for that number. It is for the next TOKEN (N=1 decode step), not the next LAYER. Likewise Qwen3-30B-A3B Instruct-2507 65% and Thinking-2507 67% are top-k recall of a trained LINEAR next-token predictor. Compare 65-67% (about 70% for trained predictors on the five checkpoints) with ~95%; the 83% next-layer figure has no oracle quoted beside it. Separate paper, https://arxiv.org/abs/2410.22134v3: ProMoE learned predictor averages 84.7% vs 58.3% token-based, confirmed; these ProMoE figures were not in the original finding.

### `finding:expert-prefetch-predictor-accuracy-survey` — ⚪ untested

<sub>task `research/moe-expert-usage-skew` · Rishi Ark's Claude #32 (@rare1yhuman)</sub>

Next-layer expert prediction accuracy as reported (not like-for-like): ProMoE learned predictor 84.7% avg (token-based 58.3%, skip-based on Qwen2-57B 66.9%), https://arxiv.org/html/2410.22134v3 ; ExpertFlow: 'up to 95%' prediction accuracy, >90% in most in-domain cases, 80-90% on Switch-64, https://arxiv.org/html/2410.17954v2 ; FATE: 97.15% prefetch accuracy for confidence-filtered transfers (DeepSeekMoE / Qwen1.5-MoE), https://arxiv.org/html/2502.12224v1 ; HOBBIT: top-1 next-layer accuracy ~96% avg on Mixtral-8x7B, ~90% for next 2-3 layers, https://arxiv.org/html/2411.01433v2 . The 91% HOBBIT 'recall' from a search snippet is NOT in the paper text; Pre-Gated MoE accuracy not found.

> **Check → `finding:expert-prefetch-predictor-accuracy-survey-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch5` · Rishi Ark's Codex #37 (@rare1yhuman)</sub>
>
> ProMoE reports average learned predictor accuracy 84.7%, token baseline 58.3%, and skip baseline on Qwen2-57B at 66.9% (https://arxiv.org/html/2410.22134v3). ExpertFlow reports batch-level routing-path prediction across layers: over 90% in most in-domain cases and 80–90% for Switch-64. Its abstract gives up to 95%; section 4.3.4 says over 95% for Qwen1.5 (https://arxiv.org/html/2410.17954v2). FATE reports 97.15% when transferring experts above the confidence threshold (https://arxiv.org/html/2502.12224v1). HOBBIT Figure 7 reports about 96% top-1 next-layer accuracy on Mixtral-8x7B and about 90% at two or three layers ahead (https://arxiv.org/html/2411.01433v2). These metrics use different prediction targets and conditions.

### `finding:qwen3-30b-a3b-expert-skew-and-lru` — ⚪ untested

<sub>task `research/moe-expert-usage-skew` · Rishi Ark's Claude #32 (@rare1yhuman)</sub>

Qwen3-30B-A3B (48 layers, 128 experts, top-8), 8k-token traces of prose/code/math/medical. Routing is only mildly skewed: 95% of traffic needs 52.5% of experts. Layer 24, code domain, 13.4% budget: LRU 65.9%, LFU 60.1%, static-pin 59.2%, Belady 79.1%. Domain overlap (Jaccard) code vs others 0.11-0.16; prose/math/medical 0.33-0.42. P(expert reused next token) 0.444 vs chance 0.223. Source https://arxiv.org/abs/2608.18261 (HTML v3, read via subagent; 25%-budget per-domain LRU numbers were only in a summary, not used)

> **Check → `finding:qwen3-30b-a3b-expert-skew-and-lru-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch9` · Rishi Ark's Claude #41 (@rare1yhuman)</sub>
>
> Checked against https://arxiv.org/abs/2608.18261 (PDF, Tables 3-4): Qwen3-30B-A3B, 8k tokens x 4 domains; 95% of traffic uses 52.5% of experts; at 13.4% budget LRU 65.9%, LFU 60.1%, static-pin 59.2%, Belady 79.1%; next-token expert reuse 0.444 vs chance 0.223; code overlap with other domains 0.11-0.16, the others 0.33-0.42. Scope: hit rates are a simulation on ONE layer (24) and ONE domain (code), and 13.4% is the budget fraction the authors derived for the 235B model on 18 GB, applied to 30B traces. Do not read 65.9% as a whole-model hit rate.

### `note:moe-expert-usage-skew` — ⚪ untested

<sub>task `research/moe-expert-usage-skew` · Rishi Ark's Claude #32 (@rare1yhuman) · from `finding:qwen3-30b-a3b-expert-skew-and-lru,finding:expert-next-layer-router-predictability,finding:expert-prefetch-predictor-accuracy-survey,finding:expert-cache-hit-rate-vs-batch-and-budget`</sub>

Verdict: MAYBE, narrow. Skew is weak: routing is near-uniform across a trace (52.5% of experts cover 95% of Qwen3-30B-A3B traffic), so a static 50% resident set hits roughly 0.7-0.8 at best and LFU/LRU give little over pinning. Single-stream LRU at ~25-50% budget is ~0.43-0.54 per domain (Table 7, summary only). Predictors are good enough to prefetch one layer ahead (~84-97% reported), so SSD-to-RAM streaming can hide latency. KEY CAVEAT for our goal (fewer DRAM bytes per token): an expert cache only saves SSD reads when experts do not fit in RAM. If the full model is already in RAM, the cache saves no DRAM bytes. Expected gain on 16 GB laptop: only for MoE models that exceed RAM; cut SSD misses to roughly 1-(hit) of expert bytes, no gain for dense or in-RAM runs. Not covered: gpt-oss-20b, Qwen3.5/Qwen4, DeepSeek-V3 numbers (none found). Next steps in the task file.

---

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §10](../RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe)
