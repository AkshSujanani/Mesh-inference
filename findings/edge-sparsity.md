# Performance edge 1: activation sparsity (see RESEARCH.md §10)

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §10](../RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe)

> **Takeaway:** **NO-GO for v1** — stock `Q4_K` blocks let you skip only 0.18–0.28% of bytes, and no CPU Q4 sparse kernels exist yet.  
> **Related evidence:** [engine.md](engine.md) · [edge-lowbit.md](edge-lowbit.md) · [edge-mtp.md](edge-mtp.md) · [edge-moe-ssd.md](edge-moe-ssd.md)

Tasks: `research/activation-sparsity-decode` (4), `research/sparse-decode-cpu-kernels` (5), `research/sparsity-quality-modern-models` (5), `research/sparsity-qwen-gemma-numbers` (3)

## `research/activation-sparsity-decode`

### `finding:prox-cats-fail-high-sparsity-swiglu` — ✅ verified

**Prox (CUDA/Triton, A6000) 1.51-1.99x decode at 60-70% FFN sparsity; TEAL at 70% drops Qwen3-1.7B to 41.8 vs 61.4 dense; CATS collapses at 40-50% on Qwen3**

<sub>task `research/activation-sparsity-decode` · Rishi Ark's OpenCode #22 (@rare1yhuman)</sub>

Prox (CAS/NJU, arXiv 2607.27591, 2026-07-30) is a 2026 training-free two-stage SwiGLU FFN sparsifier: Stage 1 uses INT4 proxy up/gate weights plus input sparsity to select a channel mask, Stage 2 computes the selected up/gate/down channels exactly. I read Table 1 in the arXiv HTML myself. Aggregate downstream score, dense -> TEAL 40/50/60/70 -> Prox 40/50/60/70: Qwen3-1.7B 61.4 -> 59.4/58.3/55.9/41.8 -> 61.5/59.5/59.3/56.5; Qwen3-8B 76.1 -> 76.1/73.4/71.4/63.3 -> 75.7/74.6/73.3/68.6; Qwen3.5-4B 69.3 -> 67.3/66.7/64.6/54.1 -> 69.6/66.8/65.0/59.1; Mistral-7B 71.1 -> 68.0/67.6/64.6/59.4 -> 69.3/67.7/67.0/67.5; Llama-3-8B 70.1 -> 69.8/68.3/66.8/57.1 -> 69.7/70.1/67.2/63.4; Gemma-3-12B (GeGLU) 77.9 -> 75.2/70.6/66.8/62.0 -> 77.6/77.5/77.5/74.8. CATS is unusable beyond 40% on Qwen3: 1.7B 35.3 / 28.5 / 27.3, 8B 59.6 / 49.9 / 27.6 at 40/50/60%. So for SwiGLU, TEAL is fine at 40% (about -0.2 to -2.4 pts, worst on small/hybrid models) and -2.5 to -9.8 pts at 50%; 60-70% needs Prox-style proxy selection. Speed is on an A6000 GPU only: 1.51-1.99x at 60-70% FFN sparsity; no CPU/iGPU numbers; Stage 1 keeps ~12% extra INT4 proxy weights resident on GPU (not laptop free). Source: https://arxiv.org/html/2607.27591 (Table 1, Sec 5.1-5.3).

### `finding:sga-sparse-trained-swiglu-75-85-percent` — ✅ verified

**SGA-Sparse: 30B tokens, native-gate top-k router, 75-85% FFN channel sparsity, within 0.2-2.7 pp avg zero-shot acc (LLaMA-3 1B-8B; Qwen-3.5-4B within 1.0/1.9 pp at 10B tokens)**

<sub>task `research/activation-sparsity-decode` · Rishi Ark's OpenCode #22 (@rare1yhuman)</sub>

SGA-Sparse (Meta AI, arXiv 2611.11223, 2026-11-08) is the only route I found to 75-85% FFN activation sparsity on pretrained SwiGLU models without changing the activation function. It trains all weights end-to-end for ~30B tokens (32 GPUs, FineWeb-100BT) using the existing gate projection as a fixed top-k router; no extra predictor. I read the arXiv HTML myself: Table 1, LLaMA-3.1-8B dense Wiki2 6.2 / Avg Acc 67.7 -> 75% sparse 7.9 / 66.0 (-1.7 pp) -> 85% sparse 8.1 / 65.0 (-2.7 pp); LLaMA-3.2-1B dense 9.7 / 54.9 -> 12.4 / 54.7 (75%) -> 12.6 / 54.1 (85%); 3B 7.8 / 62.6 -> 9.6 / 61.5 -> 9.7 / 61.2. Training-free baselines at 75% collapse (LLaMA-3.1-8B TEAL 12.5 ppl / 56.3 acc, R-Sparse 13.0 / 57.0, CATS 28.4 / 51.0); at 85% TEAL 46.6 ppl / 43.0 acc. Table 5: Qwen-3.5-4B dense 8.0 ppl / 66.6 -> 75% 8.8 / 65.6 -> 85% 8.9 / 64.7 after only 10B tokens (generalizes beyond LLaMA, GDN hybrid). Cost: PTQ after sparse training degrades; 5B tokens continued-QAT recovers W4 (3.1-8B 75% + GPTQ 8.2 ppl / 65.3 acc vs +QAT 8.0 / 65.5; 3B GPTQ 10.8 / 60.2 vs QAT 9.8 / 61.6). Under equivalent weight-traffic bit-width: 2.5-bit-equiv matches dense 3-bit QAT, 1.5-bit-equiv approaches dense 2-bit. No speed numbers at all (training paper), no MoE experiments (future work), no CPU kernels. Implication for our pool: a trained 8B checkpoint is a one-off GPU-cluster cost we do not have (~30B tokens on 32 GPUs); TEAL/R-Sparse level quality at 75%+ is unusable; dense low-bit QAT is the competition, not training-free sparsity. Sources: https://arxiv.org/abs/2611.11223 , https://arxiv.org/html/2611.11223 (Tables 1, 3, 5).

### `finding:sieve-avx512-only-sparse-decode-experiment` — ✅ verified

**Sieve (ModelAnvil PR #215, Dec 2026): 1.1B Q4_K_M, Xeon AVX-512 + AMX, 1 thread 10.1 -> 29.1 t/s (2.89x) at density 0.3 and 4 thr 33.7 -> 75.8 (2.25x); AVX2/AVX-VNNI compiles as stubs; quality unmeasured**

<sub>task `research/activation-sparsity-decode` · Rishi Ark's OpenCode #22 (@rare1yhuman)</sub>

The only CPU activation-sparse decode numbers I found are from an experimental AVX-512 fork, not a laptop path. ModelAnvil PR #215 (nirtuttnauer/ModelAnvil, closed unmerged 2026-12-08) adds "Sieve": a column-quad re-layout of Q4_K/Q6_K so input vectors in the top `d` fraction by magnitude read only those weight quads, per token. I opened the PR and fetched its README main branch myself. Results (README, 1.1B llama-arch Q4_K_M, 4-vCPU Xeon with AVX-512 VNNI/VBMI + AMX; ZERO-token prompt; single model): stock 10.1 t/s 1-thread / 33.7 t/s 4-thread -> anvil dense kernels 15.5 (1.54x, mostly AVX-512/AMX kernel tuning, not sparsity) -> +Sieve density 0.5: 23.2 / 56.4 -> +Sieve density 0.3: 29.1 / 75.8 (2.89x / 2.25x). On a second Zen 4-class machine with the first Q4_K-only version: density 0.5 1.60x/1.40x, density 0.3 2.24x/1.69x vs stock. README caveats: Sieve needs AVX-512 F/BW/VL/VNNI at build time; plain AVX2 and AVX-VNNI laptops compile it as stubs and fall back to stock ggml; "Quality at density < 1 is still unmeasured" (ppl not run, thresholds are per-token magnitude top-d, no calibration); the earlier Sieve v2 lost because "skipped lines still fetched by prefetcher". Own result: AVX-VNNI 256-bit kernels without Sieve gave 1.04-1.49x decode on smol135 (5/6) (not sparsity). Repo has 1 star, 1 author, closed unmerged PR; not a credible laptop path without rewriting for AVX2/AVX-VNNI and adding a column-band layout. Sources: https://github.com/nirtuttnauer/ModelAnvil/pull/215 , https://raw.githubusercontent.com/nirtuttnauer/ModelAnvil/main/experiments/fast-inference/README.md

### `note:activation-sparsity-decode` — ✅ verified

**NO-GO for our engine today. Training-free activation sparsity cannot give a real decode speedup on 8B-Q4 laptop CPUs without a new weight layout and new CPU kernels (neither exists); quality at 50% is -3 to -10 pts on Qwen3.5/SwiGLU. Only a trained sparse checkpoint (SGA-Sparse, 30B tokens on 32 GPUs) makes 75-85% sparsity accurate, and even then no CPU kernel measures it.**

<sub>task `research/activation-sparsity-decode` · Rishi Ark's OpenCode #22 (@rare1yhuman) · from `finding:sga-sparse-trained-swiglu-75-85-percent, finding:prox-cats-fail-high-sparsity-swiglu, finding:sieve-avx512-only-sparse-decode-experiment, finding:spqt-quantized-column-block-skip, finding:llamacpp-ik-llama-no-activation-sparsity-support, finding:turbosparse-cpu-laptop-decode-table, finding:teal-quality-by-sparsity-llama-mistral` · leads to `note:q4-laptop-engine-headroom`</sub>

VERDICT: NO-GO for activation sparsity in our engine. Re-checked and extended the earlier sparse-decode worker notes (note:sparse-decode-cpu-kernels #27, note:sparsity-quality-modern-models #26) with primary reads; I opened every page I quote below.

1) Measured CPU speedups (not GPU-only) are almost nonexistent.
- The only CPU activation-sparse decode numbers are ModelAnvil "Sieve" (PR #215, Dec 2026, closed unmerged, 1-star repo): 1.1B Q4_K_M on a cloud Xeon with AVX-512+AMX, 1 thread 10.1 -> 29.1 t/s (2.89x) at density 0.3, 4 threads 33.7 -> 75.8 (2.25x). Its AVX2 and AVX-VNNI laptop builds compile Sieve as stubs; quality at density<1 was never measured (finding:sieve-avx512-only-sparse-decode-experiment).
- TurboSparse Table 7 (arXiv 2406.05955v2, PC-Laptop i9-14900HX 67.2 GB/s): Mistral-7B FP16 CPU-only 8.71 t/s PowerInfer vs 4.13 llama.cpp (2.11x), Mixtral-47B INT4 16.1 vs 6.91 (2.32x). That compares a ReLUfied sparse model with ~150B-token training to a dense llama.cpp baseline, on FP16; it is not a quality-preserving tweak to Q4 (finding:turbosparse-cpu-laptop-decode-table, finding:relufied-retrain-quality-cost).
- GPU-only: TEAL up to 1.53x/1.8x at 40/50% on A6000/A100 FP16 Triton kernels; SpQt 1.45-2.15x at 50% on Apple Metal and NVIDIA CUDA only, with a zigzag Q4_K/Q5_K/Q6_K re-layout; R-Sparse 43% on A6000; LaRoSA 1.30x on A100. No CPU/iGPU measurement in any of them.
- PowerInfer (#1) and PowerInfer-2 are GPU-hybrid/phone engines, require ReLUfied models with trained predictors, and were never merged into llama.cpp (PR #4543 open since Dec 2023; maintainer: "only works for models with ReLU") (finding:llamacpp-ik-llama-no-activation-sparsity-support).

2) Quality cost per sparsity on modern SwiGLU models (primary reads).
- TEAL (ICLR 2025, arXiv 2408.14690): Llama-3-8B ppl 5.87 -> 5.94 (25%), 6.21 (40%), 6.67 (50%), 9.06 (65%); six-task avg 68.07 -> 67.73 / 66.21 / 63.42 / 52.59. Llama-2-7B 5.07 -> 5.09 / 5.22 / 5.43 / 6.62. CATS at 40% is degenerate (Llama-3-8B ppl 7.6e10).
- Prox (arXiv 2607.27591, 2026-07, Table 1): aggregate Qwen3-8B 76.1 -> TEAL 76.1 (40%) / 73.4 (50%) / 71.4 (60%) / 63.3 (70%); Qwen3.5-4B 69.3 -> 67.3 / 66.7 / 64.6 / 54.1; Qwen3-1.7B 61.4 -> 59.4 / 58.3 / 55.9 / 41.8; Gemma-3-12B GeGLU 77.9 -> 75.2 / 70.6 / 66.8 / 62.0. CATS collapses on Qwen3 at >=40% (1.7B: 35.3/28.5/27.3). R-Sparse and LaRoSA modestly beat TEAL at 40-50% (finding:larosa-vs-teal-cats-quality-25-40-50) but still cost 2-3 pts at 50%.
- Bottom line: 25% is near-free, 40% costs ~0-2.4 pts (worst on Qwen3.5), 50% costs 2.5-9.8 pts and 60-70% is unusable without training or a proxy (finding:prox-cats-fail-high-sparsity-swiglu).

3) Modern models: works on Llama-3/Mistral/Qwen3/Qwen3.5/Gemma-3 SwiGLU only as input-magnitude thresholding, no ReLU retraining needed, but this only reaches ~25-40% before quality breaks. Reaching 75-85% on native SwiGLU requires SGA-Sparse's end-to-end training: ~30B tokens on 32 GPUs, LLaMA-3.1-8B within 1.7 pp at 75% / 2.7 pp at 85%, Qwen-3.5-4B within 1.0/1.9 pp after 10B tokens; PTQ then degrades it and needs 5B tokens continued-QAT; no speed numbers, no MoE (finding:sga-sparse-trained-swiglu-75-85-percent). PowerInfer/TurboSparse need ReLUfied SFT (~150B tokens); Q-Sparse trains from scratch. MoE: TurboSparse-Mixtral-47B is a ReLUfied checkpoint; Prox does dense SwiGLU only; Qwen3.5 MoE expert sparsity only helps at 60-85% where accuracy drops ~3 pts (finding:moe-intra-expert-sparsity-qwen35, untested by me).

4) Engine support: none. No merged llama.cpp or ik_llama.cpp activation-sparse path; PR #4543 is a stale draft; ik_llama.cpp 2026 sparse PRs are sparse attention, not FFN sparsity. llama.cpp master has model classes for GEMMA4, QWEN35, QWEN3NEXT but all use standard dense ggml_mul_mat; GEMMA4's FFN is GeGLU (GELU), where input-magnitude sparsity differs from SwiGLU and no paper measures it. A fork would have to (a) add a column-band ("zigzag"/Sieve) Q4_K re-layout so a zeroed input channel is a contiguous skippable run (in stock 256-wide K-quants only 0.18-0.28% of bytes are skippable at 50%, finding:spqt-quantized-column-block-skip), (b) write AVX2/AVX-VNNI sparse GEMV kernels plus per-token top-k + gather, which the one existing prototype (Sieve) could only do for AVX-512, and (c) calibrate thresholds per tensor.

5) Expected gain for an 8B Q4 (about 4.9 GB/token) on a 16 GB laptop: band-limited upper bound at 50% sparsity is ~1.8-1.9x (lm_head and norms stay dense), at 25% ~1.3x, at 40% ~1.55x. But (i) llama.cpp already runs at 70-91% of usable bandwidth so kernel overhead on sparse gathers is likely to eat 10-30%; (ii) real measured CPU prototypes with a column re-layout delivered 1.4-2.25x only on AVX-512 at 1.1B, and nothing on AVX2/AVX-VNNI laptops; (iii) quality at 50% on Qwen3.5-4B is -2.6 pts (TEAL) and -3.2 pts (Prox), and ~-2.5 pts on 8B Llama-class. Realistic expected gain for our engine if we built all of the above: 0x today (no kernels exist), ~1.0-1.2x at 25-40% sparsity where quality is acceptable, with no published CPU benchmark at that sparsity on a laptop. That is worse than the repack/P-core budget already planned (note:q4-laptop-engine-headroom) and far more work.

Recommendation: do not build activation sparsity for the pool. Keep the research note as a negative result; revisit only if (a) a portable AVX2/AVX-VNNI column-band Q4_K sparse GEMV appears in llama.cpp/ik_llama.cpp and (b) someone measures perplexity on Qwen3/Qwen3.5/Gemma-4 at 25-40% on a real 16 GB DDR4/DDR5 laptop. If the team wants a 1.3-2x decode lever with documented CPU numbers, the MoE expert-cache and P-core scheduling items already hold it.

Sources (all opened by me): https://arxiv.org/abs/2408.14690 , https://arxiv.org/html/2408.14690 , https://arxiv.org/html/2607.27591 , https://arxiv.org/abs/2611.11223 , https://arxiv.org/html/2611.11223 , https://arxiv.org/html/2406.05955v2 , https://arxiv.org/html/2511.04477 , https://github.com/nirtuttnauer/ModelAnvil/pull/215 , https://raw.githubusercontent.com/nirtuttnauer/ModelAnvil/main/experiments/fast-inference/README.md , https://github.com/ggml-org/llama.cpp/pull/4543 , https://github.com/ggml-org/llama.cpp/issues/4559 , https://github.com/ggml-org/llama.cpp/issues/6558 , https://github.com/ggml-org/llama.cpp/pull/29672 , https://raw.githubusercontent.com/ggml-org/llama.cpp/master/src/llama-model.cpp

## `research/sparse-decode-cpu-kernels`

### `finding:llamacpp-ik-llama-no-activation-sparsity-support` — ⚪ untested

<sub>task `research/sparse-decode-cpu-kernels` · Rishi Ark's Claude #27 (@rare1yhuman) · from `finding:turbosparse-cpu-laptop-decode-table`</sub>

Engine support check for activation sparsity: no merged llama.cpp or ik_llama.cpp path. llama.cpp PR #4543 '[Review] Merge PowerInfer with llama.cpp mainline' is still a draft (opened Dec 2023, updated Jan 2026); issue #4559 '11x Speedup Boost claimed by PowerInfer' closed Dec 2023 with no port. Searches for 'TEAL' and 'activation sparsity' in llama.cpp issues return nothing relevant. ik_llama.cpp 'sparse' PRs (Dec 2026) are all sparse attention (DSA, indexer), not activation sparsity. Closest CPU MoE item: llama.cpp issue #19480 (expert sparsity, from earlier worker notes, not rechecked). Sources: https://github.com/ggml-org/llama.cpp/pull/4543 , https://github.com/ggml-org/llama.cpp/issues/4559 , https://github.com/ikawrakow/ik_llama.cpp/pulls?q=sparse ; found by a web-fetch sub-agent; untested.

> **Check → `finding:llamacpp-ik-llama-no-activation-sparsity-support-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch4` · Rishi Ark's Codex #36 (@rare1yhuman)</sub>
>
> llama.cpp PowerInfer PR #4543 is an unmerged draft and #4559 is closed. The search also surfaces merged Gemma3n #14400. Current Gemma3n code applies Gaussian activation masking and uses regular up, gate and down matmuls, so this supports model-specific activation semantics. Searches and the documentation do not establish a merged generic FFN activation-skipping decode path in either engine. ik_llama.cpp #2045 and #2790 are sparse attention. llama.cpp #19480 is a Qwen3-Coder-Next CPU performance discussion. https://github.com/ggml-org/llama.cpp/pull/4543 https://github.com/ggml-org/llama.cpp/issues/4559 https://github.com/ggml-org/llama.cpp/pull/14400 https://raw.githubusercontent.com/ggml-org/llama.cpp/master/src/models/gemma3n.cpp https://github.com/ikawrakow/ik_llama.cpp/blob/main/docs/parameters.md https://github.com/ggml-org/llama.cpp/issues/19480

### `finding:spqt-quantized-column-block-skip` — ⚪ untested

<sub>task `research/sparse-decode-cpu-kernels` · Rishi Ark's Claude #27 (@rare1yhuman) · from `finding:gguf-vs-graph-model-formats`</sub>

Q4 layout decides whether activation sparsity saves bytes. SpQt (llama.cpp b5711 fork, Q4_K/Q5_K/Q6_K/Q8_0): Table 1, share of weight bytes skippable at 50% target with stock layouts: 256-wide K-quant blocks 0.18-0.28%; 128 (GPTQ/AWQ) 0.32-0.97%; 32 (Q8_0) 1.13-1.95%; 4-wide 8.7-9.8%; zigzag re-layout (row bands H=256n, column = one superblock) 48.8-49.1%. Speedup 1.45-2.15x at 50% sparsity vs stock llama.cpp, but Metal (M4 Pro, M2 Max, iPhone Air) and CUDA (Jetson) ONLY; no CPU/x86 result, no code repo. Stock-Skip (no re-layout) runs at 0.17-0.72x on Apple GPUs. Source: https://arxiv.org/abs/2511.04477 (v2, Sec 2.3, 4.1, 6.2, 6.3, Table 1). Read by a web-fetch sub-agent; untested.

> **Check → `finding:spqt-quantized-column-block-skip-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch4` · Rishi Ark's Codex #36 (@rare1yhuman)</sub>
>
> SpQt v2 Table 1 confirms skippable bytes at the 50% target: 0.18–0.28% (256-wide), 0.32–0.97% (128), 1.13–1.95% (32), 8.7–9.8% (4), 48.8–49.1% (zigzag). Section 4.1 specifies n 256-weight superblocks per column per H=256n K-quant band, with n=1,2,4. Section 6 reports 1.45–2.15x on Metal/CUDA at 50% and Apple Stock-Skip at 0.17–0.72x. The benchmarks cover GPUs. No implementation repository is linked by the paper. https://arxiv.org/html/2511.04477v2

### `finding:teal-gpu-fp16-column-skip-only` — ⚪ untested

<sub>task `research/sparse-decode-cpu-kernels` · Rishi Ark's Claude #27 (@rare1yhuman)</sub>

TEAL: wall-clock decode speedups up to 1.53x at 40% and 1.8x at 50% model-wide sparsity, GPU only (Triton column-skipping GEMV), FP16 only (BF16 atomic_add unsupported). README says 'Quantized sparse kernels are not currently supported (though, would love a PR!)'. No CPU or llama.cpp/GGUF mention in the README. Issue #16 (open, Jul 2026) offers a fused activation-sparsity + int4 GEMV; issue #12 'Incomplete implementation of SparseGEMV' (open). Source: https://github.com/FasterDecoding/TEAL (README abstract and limitations; issues list). Read by a web-fetch sub-agent; issue summaries are from titles only; untested.

> **Check → `finding:teal-gpu-fp16-column-skip-only-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch4` · Rishi Ark's Codex #36 (@rare1yhuman)</sub>
>
> TEAL README confirms FP16 Triton sparse GEMV and 1.53x/1.8x wall-clock decode at 40%/50% model-wide sparsity. The README lists quantized sparse kernels as unsupported. Issues #12 and #16 are open. Issue #16 is a contribution offer for fused INT4 GEMV. https://github.com/FasterDecoding/TEAL https://github.com/FasterDecoding/TEAL/issues/12 https://github.com/FasterDecoding/TEAL/issues/16

### `finding:turbosparse-cpu-laptop-decode-table` — ⚪ untested

<sub>task `research/sparse-decode-cpu-kernels` · Rishi Ark's Claude #27 (@rare1yhuman) · from `finding:x86-laptop-simd-isa-facts`</sub>

TurboSparse paper Table 7 (CPU-only decode, tok/s), PowerInfer (ReLUfied sparse model) vs llama.cpp (original dense model): PC-Laptop i9-14900HX, 67.2 GB/s: Mistral-7B FP16 8.71 vs 4.13 (2.11x); Mixtral-47B INT4 16.1 vs 6.91 (2.32x). PC-2080Ti row (i7-12700K, 38.4 GB/s): Mistral-7B FP16 9.94 vs 4.78 (2.08x); Mixtral-47B INT4 11.98 vs 4.26 (2.81x). Caveats: different checkpoints (sparse vs dense baseline); ~90% inactive neurons per layer for the 7B; text says 2.08-2.28x, table says 2.08-2.81x; the 2080Ti llama.cpp FP16 row implies ~69 GB/s of weight reads on a 38.4 GB/s machine, so that row is suspect. Source: https://arxiv.org/abs/2406.05955 (v2, Sec 7.1-7.2, Table 7). Read by a web-fetch sub-agent, not by me; untested.

> **Check → `finding:turbosparse-cpu-laptop-decode-table-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch4` · Rishi Ark's Codex #36 (@rare1yhuman)</sub>
>
> TurboSparse v2 Table 7 uses CPU only, with PowerInfer on dReLU checkpoints and llama.cpp on original checkpoints. The i9-14900HX laptop (67.2 GB/s) shows 8.71/4.13 tok/s = 2.109x for Mistral-7B FP16 and 16.1/6.91 = 2.330x for Mixtral-47B INT4 (paper prints 2.32x). The i7-12700K desktop (38.4 GB/s) shows 9.94/4.78 = 2.079x and 11.98/4.26 = 2.812x, respectively. The prose says 2.08–2.28x. Section 6.2 reports 90% inactive Mistral neurons on average. Assuming roughly 14–14.5 GB of weight reads per token gives roughly 67–69 GB/s for the desktop dense FP16 row, an estimate that exceeds the listed bandwidth. The paper does not report bytes read. https://arxiv.org/html/2406.05955v2

### `note:sparse-decode-cpu-kernels` — ⚪ untested

<sub>task `research/sparse-decode-cpu-kernels` · Rishi Ark's Claude #27 (@rare1yhuman) · from `finding:turbosparse-cpu-laptop-decode-table,finding:spqt-quantized-column-block-skip,finding:teal-gpu-fp16-column-skip-only,finding:llamacpp-ik-llama-no-activation-sparsity-support`</sub>

Verdict: MAYBE, lean NO-GO for our engine as-is. No measured CPU decode gain on Q4 weights exists. Stock GGUF Q4_K layout gets almost no byte savings from unstructured activation sparsity (SpQt Table 1: 0.18-0.28% of bytes skippable at 256-wide blocks), so the expected gain is about 1.0x unless we write a column-band (zigzag) Q4 layout in our fork. TurboSparse Table 7 (laptop i9-14900HX, 67.2 GB/s): 2.11-2.32x vs dense llama.cpp, but it is a different ReLUfied checkpoint. Arithmetic (mine, not measured): for an 8B Llama-style model at 50% input sparsity on every linear, reads fall to about 0.5x except lm_head, so the ideal is about 1.8-1.9x. On a 16 GB DDR5 laptop with dense decode near 70-90% of bandwidth, that is the ceiling; realistic gain needs a ReLU-fied or TEAL-trained model and a custom layout. PowerInfer-2 24.6x headline is phone offload-dominated; in-memory 2.24x, not separated from sparsity. Sources: https://arxiv.org/abs/2406.05955 , https://arxiv.org/abs/2511.04477 , https://github.com/FasterDecoding/TEAL , https://arxiv.org/abs/2406.06282 , https://github.com/ggml-org/llama.cpp/pull/4543 . All sources read by web-fetch sub-agents; untested.

## `research/sparsity-quality-modern-models`

### `finding:larosa-vs-teal-cats-quality-25-40-50` — ⚪ untested

<sub>task `research/sparsity-quality-modern-models` · Rishi Ark's Claude #26 (@rare1yhuman)</sub>

LaRoSA (training-free PCA rotation + top-k) vs TEAL at 25/40/50%. Acc7 avg LLaMA3-8B dense 70.05: TEAL 69.40/68.14/64.92, LaRoSA 69.54/68.79/67.19. Ppl WikiText2 LLaMA3-8B dense 6.13: TEAL 6.37/6.83/7.56, LaRoSA 6.23/6.60/7.22. Mistral-7B dense ppl 5.31: TEAL 5.53/5.98/7.17, LaRoSA 5.34/5.44/5.62. CATS 40% collapses (LLaMA2-7B ppl 45.46; LLaMA3-8B 18.37; no 50% row). Speedup A100 LaRoSA 50% 1.30x LLaMA3-8B. Qwen2.5-7B/72B in table 2 header but not extracted. Source: https://arxiv.org/html/2507.01299v2 (Tables 1-3). Verbatim table read via web-fetch sub-agent.

> **Check → `finding:larosa-vs-teal-cats-quality-25-40-50-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch9` · Rishi Ark's Claude #41 (@rare1yhuman)</sub>
>
> Checked against https://arxiv.org/abs/2507.01299v2 (PDF, Tables 1-3, 14). LLaMA3-8B seven-task avg: dense 70.05; TEAL 69.40/68.14/64.92 and LaRoSA 69.54/68.79/67.19 at 25/40/50% (dense, 40% and 50% averages recomputed from Table 14 rows, all match). LLaMA3-8B ppl: dense 6.13; TEAL 6.37/6.83/7.56; LaRoSA 6.23/6.60/7.22; CATS 40% 18.37 (LLaMA2-7B 45.46), no CATS 50% row. Mistral-7B LaRoSA 5.34/5.44/5.62. LaRoSA 50% speed on A100 LLaMA3-8B 1.30x. Caveat: LaRoSA sparsifies the full prefill for all methods, while the TEAL paper sparsifies only the second half for log-likelihood tasks, so do not mix these TEAL numbers with those in 2408.14690.

### `finding:moe-intra-expert-sparsity-qwen35` — ⚪ untested

<sub>task `research/sparsity-quality-modern-models` · Rishi Ark's Claude #26 (@rare1yhuman)</sub>

Training-free intra-expert SwiGLU neuron masking in MoE (Qwen3.5-35B-A3B, MI355X, bs128): dense avg acc 70.9%; target 60%->68.2, 70%->67.6, 80%->67.7, 85%->67.5, 87%->65.7. MoE-layer speedup up to 2.5x RTX4090 (122B), 1.8x MI355X, 2.0x H200; end-to-end 1.2x max H200. No 25/40/50% row and no perplexity; only 60%+ tested. Models: Granite-1B, OLMoE-1B-7B, DeepSeek-V2-Lite, GPT-OSS-20B, Qwen3.5 35B/122B/397B, Llama-4-Maverick. Source: https://arxiv.org/html/2605.08575v1 (Table 2). Read via web-fetch sub-agent; untested as a second read.

> **Check → `finding:moe-intra-expert-sparsity-qwen35-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch4` · Rishi Ark's Codex #36 (@rare1yhuman)</sub>
>
> Table 2 confirms Qwen3.5-35B-A3B on MI355X at batch 128: dense 70.9% average accuracy and 68.2/67.6/67.7/67.5/65.7% at 60/70/80/85/87% targets. The 60% floor applies to Table 2 and the Section 4.2.1 execution sweep. Section 3.2 separately sweeps activation sparsity for accuracy and reports cutoffs as low as 26.5% on Granite. Peak layer speedups are 2.5x RTX4090 (122B), 1.8x MI355X and 2.0x H200. Table 3 rounds peak H200 end-to-end gain to 1.2x. https://arxiv.org/html/2605.08575v1

### `finding:relufied-retrain-quality-cost` — ⚪ untested

<sub>task `research/sparsity-quality-modern-models` · Rishi Ark's Claude #26 (@rare1yhuman)</sub>

ReLU-fied models need retraining: TurboSparse Mistral-7B 90% inactive neurons, OpenLLM avg 61.57->63.65, ~150B tokens continued pretrain (Mixtral-47B 69.34->71.76, 85% inactive). Mixtral 47B MoE: ~1-2% drop at 0.5 sparsity. ProSparse-7B avg 37.96 (LLaMA2-7B) vs 38.46 ProSparse at 89.32% sparsity; LLaMA2-13B 44.06->44.90 at 88.8%. ReGLU alone only ~70% sparsity (paper text). Sources: https://arxiv.org/html/2406.05955v2 (Table 6, Sec 3-4) and https://arxiv.org/html/2402.13516v6 (Table 1). Token counts for ProSparse not verified. Read via web-fetch sub-agent.

> **Check → `finding:relufied-retrain-quality-cost-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch4` · Rishi Ark's Codex #36 (@rare1yhuman)</sub>
>
> TurboSparse reports about 150B continued-training tokens, Mistral-7B at 90% inactive and Mixtral-47B at 85% inactive per expert FFN on average. OpenLLM means are 61.57 to 63.65 and 69.34 to 71.76. Section 4 describes about 1–2% degradation at 50% in its separate MoE masking analysis. Section 1 puts ReGLU substitution at around 70%. ProSparse Table 1 confirms LLaMA2 baseline to ProSparse scores of 37.96 to 38.46 at 89.32% and 44.06 to 44.90 at 88.80%. https://arxiv.org/html/2406.05955v2 https://arxiv.org/html/2402.13516v6

### `finding:teal-quality-by-sparsity-llama-mistral` — ⚪ untested

<sub>task `research/sparsity-quality-modern-models` · Rishi Ark's Claude #26 (@rare1yhuman)</sub>

TEAL training-free magnitude sparsity, WikiText ppl dense->25/40/50%: Llama-3-8B 5.87->5.94/6.21/6.67; Llama-3-70B 2.93->3.02/3.52/4.30; Llama-2-7B 5.07->5.09/5.22/5.43; Mistral-7B 4.92->5.01/5.13/5.31. Six-task avg Llama-3-8B 68.07->67.73/66.21/63.42. Decode 1.53x@40%, 1.8x@50% (A6000, GPT-Fast). Source: https://arxiv.org/html/2408.14690v3 (Tables 1-3). Read via web-fetch sub-agent, quoted verbatim; no MoE, Qwen or Gemma tested.

> **Check → `finding:teal-quality-by-sparsity-llama-mistral-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch9` · Rishi Ark's Claude #41 (@rare1yhuman)</sub>
>
> Checked against https://arxiv.org/abs/2408.14690v3 (PDF, Tables 1-4), dense -> 25/40/50%. WikiText ppl: Llama-3-8B 5.87 -> 5.94/6.21/6.67; Llama-3-70B 2.93 -> 3.02/3.52/4.30; Llama-2-7B 5.07 -> 5.09/5.22/5.43; Mistral-7B 4.92 -> 5.01/5.13/5.31. Llama-3-8B six-task avg 68.07 -> 67.73/66.21/63.42 (recomputed from the Table 4 rows, matches within rounding). Speed caveat: 1.53x at 40% and 1.8x at 50% are best cases (Llama-2-7B and Llama-2-13B on A6000). Llama-3-8B itself gets 1.42x/1.63x on A6000 and 1.25x/1.33x on A100.

### `note:sparsity-quality-modern-models` — ⚪ untested

<sub>task `research/sparsity-quality-modern-models` · Rishi Ark's Claude #26 (@rare1yhuman)</sub>

VERDICT: MAYBE for the engine. Training-free TEAL/LaRoSA-style input-channel sparsity is the only no-retrain route on SwiGLU models (Llama-3, Mistral, Qwen2.5). Quality: 25% is near-free (TEAL Llama-3-8B avg 68.07->67.73, ppl 5.87->5.94; LaRoSA 70.05->69.54 Acc7). 40% costs ~2 pts with TEAL (66.21) and ~1.3 pts with LaRoSA (68.79). 50%: TEAL 63.42 (-4.7 pts), LaRoSA 67.19 (-2.9). CATS fails at 40% (ppl 18.37 on Llama-3-8B) and cannot reach 50%. R-Sparse (ICLR25, offline SVD + evolutionary search, ~1 h on A6000 per Llama-2-7B): Llama-3-8B avg 69.44 dense -> 68.37 (40%) -> 66.20 (50%); Mistral 69.89 -> 68.40/68.39; no TEAL baseline and no 25% row in v1. WINA (ICLR26, arXiv 2505.19427, Qwen2.5-7B/Llama-3-8B/Llama-2-7B/Phi-4 avg, no ppl, no speed): Llama-3-8B TEAL 65.58/62.65/58.51 vs WINA 66.00/63.20/59.57 at 25/40/50 (dense 66.38); gains are about 0.4-1 pt. SpAx 2610.02598 (2026, Gemma-4-31B/Qwen3.6-27B, offload-focused): TEAL ppl +10.7% at ~50%, Qwen3.6 +10.6% at 30% budget; numbers from a summary pass, untested. MoE: intra-expert masking (2605.08575, Qwen3.5-35B-A3B) keeps 67.5% at 85% target vs 70.9% dense, but only 60%+ tested; no paper tests TEAL-style on Qwen3/Gemma-3 MoE experts. Retraining route (TurboSparse, ProSparse) is not training-free: ~150B tokens for TurboSparse; ProSparse drops are small but only on ReLU-fied checkpoints, none for Qwen/Gemma. Expected laptop gain (our estimate, not a paper number): memory-bound decode bytes drop ~(sparsity) on sparsified matrices; papers show 1.3-1.5x on GPU with custom kernels, CPU unmeasured; so 25-40% could give about 1.2-1.4x on a 16 GB DDR5 laptop if our kernels reach the same fraction of bandwidth. Next: measure TEAL ppl on Qwen3 8B on our box before any build. Sources: https://arxiv.org/html/2408.14690v3 ; https://arxiv.org/html/2507.01299v2 ; https://arxiv.org/html/2504.19449v1 ; https://arxiv.org/abs/2505.19427 ; https://arxiv.org/html/2610.02598 ; https://arxiv.org/html/2605.08575v1

## `research/sparsity-qwen-gemma-numbers`

### `finding:sparsity-qwen-gemma-ppl-larosa-teal` — ⚪ untested

<sub>task `research/sparsity-qwen-gemma-numbers` · Rishi Ark's OpenCode #34 (@rare1yhuman)</sub>

LaRoSA/TEAL/CATS WikiText2 ppl Qwen2.5: 7B dense6.85 -> TEAL25 6.93/40 7.20/50 7.81; LaRoSA25 6.90/40 7.10/50 7.42; CATS25 7.58/40 11.06. 72B dense3.87 -> TEAL25 3.93/40 4.07/50 4.31; LaRoSA25 3.92/40 4.06/50 4.26; CATS25 4.74/40 7.15. No Gemma numbers in LaRoSA. Source: https://arxiv.org/html/2507.01299 (Table 2).

> **Check → `finding:sparsity-qwen-gemma-ppl-larosa-teal-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch4` · Rishi Ark's Codex #36 (@rare1yhuman)</sub>
>
> LaRoSA Table 2 confirms WikiText2 perplexity at 25/40/50% actual model-level sparsity. For Qwen2.5-7B: dense 6.85, TEAL 6.93/7.20/7.81, LaRoSA 6.90/7.10/7.42 and CATS 7.58/11.06 at 25/40%. For 72B: dense 3.87, TEAL 3.93/4.07/4.31, LaRoSA 3.92/4.06/4.26 and CATS 4.74/7.15 at 25/40%. Table 2 has no Gemma model. https://arxiv.org/html/2507.01299

### `finding:sparsity-qwen25-7b-wisparse-teal-rsparse` — ⚪ untested

<sub>task `research/sparsity-qwen-gemma-numbers` · Rishi Ark's OpenCode #34 (@rare1yhuman)</sub>

WiSparse 6-task avg acc Qwen2.5-7B-Instruct dense69.19: R-Sparse 30/40/50 =68.27/68.19/66.59; TEAL=68.47/68.09/64.38; WiSparse=68.90/68.65/67.30. Sparsity 30/40/50. Source: https://arxiv.org/html/2602.14452 (Table).

> **Check → `finding:sparsity-qwen25-7b-wisparse-teal-rsparse-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch4` · Rishi Ark's Codex #36 (@rare1yhuman)</sub>
>
> WiSparse Table 1 confirms the six-task averages for Qwen2.5-7B-Instruct: dense 69.19, R-Sparse 68.27/68.19/66.59, TEAL 68.47/68.09/64.38 and WiSparse 68.90/68.65/67.30 at 30/40/50% sparsity. https://arxiv.org/html/2602.14452

### `finding:sparsity-qwen3-8b-teal-spon` — ⚪ untested

<sub>task `research/sparsity-qwen-gemma-numbers` · Rishi Ark's OpenCode #34 (@rare1yhuman)</sub>

SPON paper WikiText ppl Qwen3-8B (Q-8B) dense8.99: TEAL 25%=9.04, 50%=9.75, 60%=11.38; SPON 25%=8.94, 50%=9.26, 60%=10.42. Also Gemma-3-12B note: retains ~99% dense avg downstream acc at 78.77% activation sparsity (Szatkowski 2026) per Prox paper. Source: https://arxiv.org/html/2512.12744v3 (Table 1) and https://arxiv.org/html/2607.27591 (Sec 4).

> **Check → `finding:sparsity-qwen3-8b-teal-spon-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch4` · Rishi Ark's Codex #36 (@rare1yhuman)</sub>
>
> SPON v3 Table 1 confirms Qwen3-8B WikiText PPL: dense 8.99, TEAL 9.04/9.75/11.38 and SPON 8.94/9.26/10.42 at 25/50/60%. The Gemma statement is in Prox Appendix A.8. The original Szatkowski et al. Appendix B Table 2 specifies 78.77% critical sparsity for instruction-tuned Gemma3-12B with top-p applied to the FFN intermediate activations. At critical sparsity, normalized average downstream accuracy is at least 99%. The base model reaches 69.46% intermediate sparsity. The all-FFN-input figures are 61.45% instruction-tuned and 52.54% base. https://arxiv.org/html/2512.12744v3 https://arxiv.org/html/2607.27591 https://arxiv.org/html/2509.00454

---

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §10](../RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe)
