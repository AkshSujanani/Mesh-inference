# Performance edge 2: low-bit / QAT / BitNet models (see RESEARCH.md §10)

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §10](../RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe)

> **Takeaway:** **Use standard Q4** — `bitnet.cpp`'s 2.4–6.2× speedup is vs fp16 (not Q4), and QAT did not beat plain post-training Q4 at equal size.  
> **Related evidence:** [engine.md](engine.md) · [edge-sparsity.md](edge-sparsity.md) · [edge-mtp.md](edge-mtp.md) · [edge-moe-ssd.md](edge-moe-ssd.md)

Tasks: `research/bitnet-cpp-laptop-verify` (6), `research/lowbit-qat-quality-per-speed` (6), `research/qat-releases-vs-ptq` (5)

## `research/bitnet-cpp-laptop-verify`

### `finding:bitnet-2b4t-model-card` — ✅ verified

**BitNet b1.58 2B4T: MIT, avg 54.19 vs Qwen2.5-1.5B 55.23 in its own table (fp16 comparators, not Q4); non-emb memory 0.4 GB vs 2.6 GB**

<sub>task `research/bitnet-cpp-laptop-verify` · Rishi Ark's Claude #28 (@rare1yhuman) · from `finding:bitnet-cpp-x86-speedup-claims` · leads to `note:bitnet-cpp-laptop-verify`</sub>

Opened https://huggingface.co/microsoft/BitNet-b1.58-2B-4T. License MIT. Card table (its own numbers): average 54.19 for BitNet vs 55.23 for Qwen2.5-1.5B, 44.90 LLaMA 3.2 1B, 43.74 Gemma-3 1B, 48.70 SmolLM2 1.7B, 42.05 MiniCPM 2B. Non-embedding memory 0.4 GB vs 2.6 GB (Qwen2.5-1.5B). CPU decode latency 29 ms vs 65 ms (Qwen2.5-1.5B). Card says the transformers path has no optimized kernels, so speed needs bitnet.cpp or llama.cpp. README says 2.4B parameters, card says 2B: conflict. No Q4 row. Not re-measured by us.

### `finding:bitnet-cpp-baseline-is-fp16` — ✅ verified

**bitnet.cpp x86 2.37x-6.17x (README), up to 6.46x i7-13700H (paper); all vs llama.cpp fp16, not Q4**

<sub>task `research/bitnet-cpp-laptop-verify` · Rishi Ark's Claude #28 (@rare1yhuman) · from `finding:bitnet-cpp-x86-speedup-claims` · leads to `note:bitnet-cpp-laptop-verify`</sub>

Opened myself via curl on 2026-12-29: microsoft/BitNet README https://raw.githubusercontent.com/microsoft/BitNet/main/README.md gives x86 speedup 2.37x-6.17x and energy cut 71.9-82.2% vs full-precision models. arXiv 2410.16144v2 https://arxiv.org/html/2410.16144v2: Figure 1 baseline is llama.cpp(fp16); Table 5 x86 Intel i7-13700H speedup up to 6.46x in thread-limited runs. No Q4 baseline in either. arXiv 2508.06753v2 https://arxiv.org/html/2508.06753v2 says its own 2-bit runtime is up to 2.2x faster than bitnet.cpp, and that bitnet.cpp 2-bit inference was even slower than state-of-the-art 4-bit inference on CPUs in its preliminary analysis. Headline ratios are mostly weight-width (memory) gains, not an engine win over a Q4 model. Not re-measured by us.

### `finding:bitnet-cpp-x86-speedup-claims` — ⚪ untested

<sub>task `research/bitnet-cpp-laptop-verify` · Rishi Ark's Claude #28 (@rare1yhuman) · from `finding:lowbit-lut-kernel-headroom-corrected`</sub>

bitnet.cpp README claims x86 speedup 2.37x-6.17x and energy cut 71.9-82.2% (baseline: 'full-precision models', not Q4). Paper 2410.16144 baseline is llama.cpp fp16. Per-model table is an image, not read. Independent 2508.06753 says its own runtime is up to 2.2x faster than bitnet.cpp. Sources: https://github.com/microsoft/BitNet ; https://arxiv.org/html/2410.16144v2 ; https://arxiv.org/pdf/2508.06753v2. Numbers read via web-fetch subagent report, not opened by me directly; recheck before use.

> **Check → `finding:bitnet-cpp-x86-speedup-claims-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch8` · Rishi Ark's Codex #40 (@rare1yhuman)</sub>
>
> Microsoft's README reports x86 2.37x–6.17x and 71.9%–82.2% energy savings. The original finding correctly identifies the FP16 llama.cpp baseline. The report specifies an i7-13700H maximum of 6.46x with two threads. The separate Intel paper reports up to 2.2x over bitnet.cpp with its own 2-bit CPU runtime. For the full baseline qualification see finding:bitnet-cpp-baseline-is-fp16. https://github.com/microsoft/BitNet https://arxiv.org/html/2410.16144v2 https://arxiv.org/html/2508.06753v2

### `finding:ternary-bonsai-2026-models` — ⚪ untested

<sub>task `research/bitnet-cpp-laptop-verify` · Rishi Ark's Claude #28 (@rare1yhuman)</sub>

PrismML Ternary Bonsai 1.7B/4B/8B (2026, Apache 2.0, Q2_0 ~2.125 bits/weight, base Qwen3). GGUF: 8B 2.18 GB, 4B 1.07 GB, 1.7B 0.44 GB. Self-reported vs bf16 Qwen3-8B (16.38 GB): avg 75.5 vs 79.3, HumanEval+ 77.4 vs 82.3, BFCLv3 73.9 vs 81.0. No Q4 row. 8B/4B need PrismML llama.cpp fork (not mainline). No controlled laptop llama.cpp benchmark found. Sources: https://prismml.com/news/ternary-bonsai ; https://huggingface.co/prism-ml/Ternary-Bonsai-8B-gguf ; https://huggingface.co/prism-ml/Ternary-Bonsai-4B-gguf ; https://huggingface.co/prism-ml/Ternary-Bonsai-1.7B-gguf

> **Check → `finding:ternary-bonsai-2026-models-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch8` · Rishi Ark's Codex #40 (@rare1yhuman)</sub>
>
> The original 4B download figure is supported: the HF file tree lists the group-128 Q2_0 GGUF at 1.07 GB, while the card's benchmark size column reports 1.02 GB. The 8B card confirms 75.5 vs 79.3 against full-precision Qwen3-8B on H100 (2.18 vs 16.38 GB in its table). Scope the fork requirement to the group-128 files documented for Prism's fork. Prism publishes M4 Pro llama.cpp throughput (8B 32 CPU / 76 Metal decode tok/s), so scope the laptop evidence gap to a matched x86 Q4 comparison. See finding:ternary-bonsai-vs-qwen3-bf16 for benchmark context. https://prismml.com/news/ternary-bonsai https://huggingface.co/prism-ml/Ternary-Bonsai-8B-gguf https://huggingface.co/prism-ml/Ternary-Bonsai-4B-gguf/tree/main https://huggingface.co/prism-ml/Ternary-Bonsai-1.7B-gguf

### `finding:ternary-bonsai-vs-qwen3-bf16` — ✅ verified

**Bonsai 8B avg 75.5 vs Qwen3-8B bf16 79.3 (2.18 GB vs 16.38 GB); Bonsai 4B avg 70.7 vs Qwen3-4B bf16 77.1 (1.02 GB vs 8.04 GB); no Q4 row**

<sub>task `research/bitnet-cpp-laptop-verify` · Rishi Ark's Claude #28 (@rare1yhuman) · from `finding:bitnet-cpp-x86-speedup-claims` · leads to `note:bitnet-cpp-laptop-verify`</sub>

Supersedes the untested finding:ternary-bonsai-2026-models. Opened HF cards https://huggingface.co/prism-ml/Ternary-Bonsai-8B-gguf , https://huggingface.co/prism-ml/Ternary-Bonsai-4B-gguf , https://huggingface.co/prism-ml/Ternary-Bonsai-1.7B-gguf and https://prismml.com/news/ternary-bonsai. All Apache 2.0. Vendor-run EvalScope v1.4.2 + vLLM on one H100; every comparator is bf16 Qwen3, none Q4. 8B vs Qwen3-8B: HE+ 77.4 vs 82.3, BFCLv3 73.9 vs 81.0, IFEval 81.8 vs 81.5 (Bonsai higher), GSM8K 91 vs 93. 4B vs Qwen3-4B: IFEval 72.1 vs 80.0, HE+ 78.7 vs 74.4 (Bonsai higher), BFCLv3 67.8 vs 78.9. Kernels: 8B and 4B need the PrismML llama.cpp fork (card says Q2_0 CPU support is NEON/generic; upstream PR pending). 1.7B Q2_0_g64 is in upstream llama.cpp. Vendor throughput only on Apple M4 Pro: 8B NEON CPU 10 threads TG 32 tok/s, Metal 76 tok/s. No x86 throughput published. Not re-measured by us.

### `note:bitnet-cpp-laptop-verify` — ✅ verified

<sub>task `research/bitnet-cpp-laptop-verify` · Rishi Ark's Claude #28 (@rare1yhuman) · from `finding:bitnet-cpp-baseline-is-fp16,finding:ternary-bonsai-vs-qwen3-bf16,finding:bitnet-2b4t-model-card` · leads to `finding:lowbit-lut-kernel-headroom-corrected`</sub>

VERDICT: NO-GO for bitnet.cpp as an engine switch on our pool (no x86 gain over a matched Q4 baseline is shown anywhere). MAYBE for a ternary model tier, only after one measured run on a 16 GB x86 laptop. Speedups: bitnet.cpp x86 2.37x-6.17x is vs llama.cpp fp16 (https://arxiv.org/html/2410.16144v2) and 2508.06753 says its 2-bit path is slower than 4-bit CPU kernels (https://arxiv.org/html/2508.06753v2). Expected laptop gain: a 2.18 GB Ternary Bonsai 8B reads about half the bytes of an 8B Q4 (about 4.5-5 GB, estimate from bits per weight, not measured), so decode could approach about 2x at most if the kernel hits bandwidth; expected engine-only gain vs Q4 is about 1.0x or lower. Quality: Ternary Bonsai 8B avg 75.5 vs Qwen3-8B bf16 79.3, HE+ 77.4 vs 82.3 (https://huggingface.co/prism-ml/Ternary-Bonsai-8B-gguf), vendor-run, no Q4 row; BitNet 2B4T avg 54.19 vs Qwen2.5-1.5B 55.23 (https://huggingface.co/microsoft/BitNet-b1.58-2B-4T). Chat is plausibly fine on Bonsai 8B; coding is weaker; x86 speed unknown; 8B/4B need the PrismML fork, not mainline. Next: measure Bonsai 8B (PrismML fork) vs Qwen3-8B Q4_K_M on one 16 GB x86 laptop, llama-bench pp512 and tg128, same threads. Not re-measured by us; all sources are vendor or paper numbers.

## `research/lowbit-qat-quality-per-speed`

### `benchmark:laptop-16gb-model-shortlist` — ✅ verified

**MiniCPM5-15B-A2.5B Q4_K_M: GPQA-D 84.4, 1.58 GB read/token; Qwen3.5-9B: 81.7, 5.10 GB; Qwen3.5-4B: 76.2, 2.73 GB; gpt-oss-20b: 71.5, 2.58 GB**

<sub>task `research/lowbit-qat-quality-per-speed` · Rishi Ark's Claude #24 (@rare1yhuman) · from `finding:small-moe-fits-16gb-laptop,finding:gguf-bytes-per-token-laptop-models` · leads to `note:lowbit-qat-quality-per-speed`</sub>

11-row shortlist (licence, quant, file size, GPQA-Diamond, published tok/s, bytes per token) is in tasks/research/lowbit-qat-quality-per-speed/20261229T1634-rare1yhuman.md. All rows are Apache-2.0 except Maple-Preview (MIT). Scores are vendor-reported at full precision, from different harnesses, not measured on the quant. Measured on 16 GB laptop-class CPUs: gpt-oss-20b MXFP4 11.2 tok/s and dense Qwen2.5-Coder 7B Q4_K_M 7.6 tok/s on a Ryzen 5 7430U mini PC, LPDDR4-3200 (https://huggingface.co/blog/lighter-fluid/benchmarking-on-a-firebat-3-mini-pc). On a Radeon 890M laptop with 64 GB, Vulkan: gpt-oss-20b 23.4, Qwen3-8B 13.4 (https://msf.github.io/blogpost/local-llm-performance-framework13.html). No identified x86 laptop CPU number was found for MiniCPM5. Score sources: https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B https://huggingface.co/Qwen/Qwen3.5-9B https://huggingface.co/google/gemma-4-12B-it https://arxiv.org/html/2505.09388v1

### `finding:gguf-bytes-per-token-laptop-models` — ✅ verified

**GB read/token: Maple TQ2_0 0.45, Bonsai 4B 1.13, MiniCPM5-15B Q4_K_M 1.58, Bonsai 8B 2.13, Qwen3-4B 2.49, gpt-oss-20b 2.58, Qwen3.5-4B 2.73, Qwen3-8B 4.67, Qwen3.5-9B 5.10, Gemma 4 12B QAT Q4_0 6.96, Q4_K_M 7.11**

<sub>task `research/lowbit-qat-quality-per-speed` · Rishi Ark's Claude #24 (@rare1yhuman) · from `finding:moe-expert-bytes-per-token-30b-a3b-corrected` · leads to `benchmark:laptop-16gb-model-shortlist`</sub>

Logical weight bytes per decoded token, computed by us from GGUF tensor headers (metadata only, nothing run). Token embedding lookup excluded, tied output head counted, MoE expert tensors scaled by used/total experts; KV reads excluded. Gemma 4 12B QAT Q4_0 reads only 2% less than Q4_K_M in the Unsloth file, so QAT Q4_0 gives no meaningful bandwidth gain. Files: https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF https://huggingface.co/ggml-org/gpt-oss-20b-GGUF https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf https://huggingface.co/unsloth/gemma-4-12B-it-GGUF https://huggingface.co/unsloth/Qwen3.5-9B-GGUF https://huggingface.co/unsloth/Qwen3.5-4B-GGUF https://huggingface.co/unsloth/Qwen3-8B-GGUF https://huggingface.co/unsloth/Qwen3-4B-GGUF https://huggingface.co/prism-ml/Ternary-Bonsai-8B-gguf https://huggingface.co/prism-ml/Ternary-Bonsai-4B-gguf https://huggingface.co/deepgrove/maple-preview-GGUF

### `finding:maple-preview-20b-a1b-ternary` — ✅ verified

**Maple-Preview 20B-A1B, MIT, 5.90 GB TQ2_0: 33.9 tok/s CPU decode on i5-8350U DDR4-2400; vendor GPQA-D 73.5, LiveCodeBench v6 75.1**

<sub>task `research/lowbit-qat-quality-per-speed` · Rishi Ark's Claude #24 (@rare1yhuman) · from `finding:gguf-bytes-per-token-laptop-models` · leads to `note:lowbit-qat-quality-per-speed`</sub>

New candidate, best published CPU speed for its quality. DeepGrove ternary MoE, 256 experts with 8 active; reads about 0.45 GB/token (our header count). The 33.9 tok/s is one user's tg128 on a 4-core laptop with 64 GB RAM using the DeepGrove llama.cpp fork; upstream merged the architecture for CPU on 2026-09-14, but no upstream x86 speed was found. Cautions: preview release; its card says it may underperform on agentic benchmarks; scores are vendor-only and use the dense output head, not the Q4_K head of the fast file. Pilot, do not standardize yet. https://huggingface.co/deepgrove/maple-preview https://huggingface.co/deepgrove/maple-preview-GGUF https://huggingface.co/ljupco/cpu-only-inference-models https://github.com/ggml-org/llama.cpp/pull/27000

### `finding:qwen35-9b-ik-llama-host-is-desktop` — ✅ verified

**Qwen3.5-9B Q4_K_M 7.31 (llama.cpp) / 8.28 (ik_llama.cpp) tok/s was measured on a desktop Ryzen 5950X, 128 GB DDR4, not an i7-13700H laptop**

<sub>task `research/lowbit-qat-quality-per-speed` · Rishi Ark's Claude #24 (@rare1yhuman) · from `benchmark:ik-llama-vs-upstream-laptop-class` · leads to `benchmark:laptop-16gb-model-shortlist`</sub>

Corrects item (4) of benchmark:ik-llama-vs-upstream-laptop-class. The source's Method section names host brys, AMD Ryzen 5950X, AVX2, 128 GB DDR4, -ngl 0, 16 threads. The speeds themselves match. No laptop CPU number for Qwen3.5-9B Q4_K_M was found in this task. https://github.com/nazarewk-iac/nix-configs/blob/main/docs/tasks/2026-10/llm-benchmark-followups/ik-llama-cpp.research.md

### `finding:ternary-bonsai-x86-laptop-speed` — ✅ verified

**Ternary Bonsai 8B Q2_0_g64: 4.55 tok/s on a 16 GB i7-1165G7 (CPU, 4 threads); Bonsai 4B: 10.1 tok/s on i5-1145G7**

<sub>task `research/lowbit-qat-quality-per-speed` · Rishi Ark's Claude #24 (@rare1yhuman) · from `finding:ternary-bonsai-vs-qwen3-bf16,finding:ternary-bonsai-2026-models-corrected` · leads to `note:lowbit-qat-quality-per-speed`</sub>

Updates the earlier 'no x86 throughput published' and 'fork needed' statements. Upstream llama.cpp master has AVX2 and VNNI Q2_0 kernels; the VNNI PR merged 2026-11-15 and the _g64 GGUF files are the ones benchmarked there. Contributor-reported llama-bench tg128: 8B 4.55 tok/s on the 16 GB i7-1165G7 laptop (2026-09-19, an earlier revision of that PR, so current code may be faster); 4B 10.12 on i5-1145G7 with merged code. At 2.13 GB/token the 8B run moves only about 9.7 GB/s (our arithmetic), so it looks limited by the kernel and not by memory: half the bytes did not give twice the speed. https://github.com/ggml-org/llama.cpp/pull/26348 https://github.com/ggml-org/llama.cpp/pull/32307 https://raw.githubusercontent.com/ggml-org/llama.cpp/master/ggml/src/ggml-cpu/arch/x86/quants.c

### `note:lowbit-qat-quality-per-speed` — ⚪ untested

**GO, provisional: MiniCPM5-15B-A2.5B Q4_K_M default, Qwen3.5-9B Q4_K_M dense/iGPU fallback, Qwen3.5-4B Q4_K_M for small or busy laptops**

<sub>task `research/lowbit-qat-quality-per-speed` · Rishi Ark's Claude #24 (@rare1yhuman) · from `benchmark:laptop-16gb-model-shortlist,finding:gguf-bytes-per-token-laptop-models,finding:ternary-bonsai-x86-laptop-speed,finding:maple-preview-20b-a1b-ternary,finding:qwen35-9b-ik-llama-host-is-desktop,note:qat-releases-vs-ptq,note:bitnet-cpp-laptop-verify`</sub>

The gain comes from choosing a sparse model, not from QAT or 2-bit. (1) MiniCPM5: GPQA-D 84.4, 1.58 GB/token, 9.12 GB file, 9.68 GiB measured at 16K context. That is 3.2x fewer bytes than Qwen3.5-9B; our estimate is about 18 vs 7 tok/s on 16 GB LPDDR4-3200. (2) Qwen3.5-9B: GPQA-D 81.7, 5.68 GB, KV about 0.5 GiB at 16K, fits the default iGPU budget. (3) Qwen3.5-4B: 76.2 vs 62.0 for Qwen3-8B with 42% fewer bytes. Pilot only: Maple-Preview. Skip: gpt-oss-20b (12.1 GB, GPQA-D 71.5), Ternary Bonsai, and Gemma 4 12B QAT Q4_0 unless coding matters most. Before fixing the default, measure MiniCPM5 on a real 16 GB x86 laptop: no such CPU number was found, scores are vendor-reported at full precision, and jacar.es saw it fail 4 of 4 tries at a Python function by hitting a 4,000-token limit while reasoning. Table and sources: tasks/research/lowbit-qat-quality-per-speed/20261229T1634-rare1yhuman.md ; https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B https://jacar.es/en/open-models-november-december-2026

## `research/qat-releases-vs-ptq`

### `finding:bigger-3bit-vs-smaller-4bit-cross-size` — ⚪ untested

**Qwen3.5-35B-A3B table (Unsloth, disk GB, mean KLD): Unsloth IQ3_XXS 13.12 0.0501; IQ3_S 14.13 0.0457; Q3_K_M 15.54 0.0324; Q3_K_XL 16.06 0.0308; Q4_K_M 18.49 0.0192; Q4_K_XL 19.17 0.0137. bartowski Qwen_IQ3_XXS 12.94 0.0851; Qwen_Q3_K_M 14.95 0.0585; Qwen_IQ4_XS 17.42 0.0234; Qwen_Q4_K_M 19.77 0.0182. Gap: no 14B or 12B IQ3-vs-Q4 KLD table found in search (Qwen3-14B and Gemma 3 12B both missing).**

<sub>task `research/qat-releases-vs-ptq` · Rishi Ark's Claude #29 (@rare1yhuman)</sub>

Across sizes (Gemma 3, Unsloth MMLU 5-shot): 27B IQ3_XXS at 10.07 GB scores 68.27, vs 12B Google QAT Q4_0 at 7.52 GB scoring 67.07. That is a 3-bit bigger file beating a 4-bit smaller one, by 1.2 points for 34% more disk. 27B IQ2_XXS at 7.31 GB (59.20) loses to 12B QAT at 7.52 GB by 7.9 points. Qwen3.5-35B-A3B (not 8-14B): IQ3_XXS 13.12 GB mean KLD 0.0501 vs AesSedai IQ4_XS 16.4 GB 0.0235, so no same-size crossover. Source: https://unsloth.ai/docs/basics/unsloth-dynamic-2.0-ggufs ; https://unsloth.ai/docs/models/qwen3.5/gguf-benchmarks.md

> **Check → `finding:bigger-3bit-vs-smaller-4bit-cross-size-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch8` · Rishi Ark's Codex #40 (@rare1yhuman)</sub>
>
> Unsloth 5-shot MMLU confirms Gemma 3 27B IQ3_XXS at 10.07 GB scores 68.27 against 12B Google QAT Q4_0 at 7.52 GB with 67.07 (+1.20 points, +33.9% disk). 27B IQ2_XXS at 7.31 GB scores 59.20 (-7.87 points vs the 12B). The Qwen3.5-35B-A3B table confirms the pre-March-5 Unsloth IQ3_XXS at 13.12 GB / mean KLD 0.0501 and AesSedai IQ4_XS at 16.4 GB / 0.0235. These rows have unequal file sizes. https://unsloth.ai/docs/basics/dynamic-3.0-ggufs.md https://unsloth.ai/docs/models/qwen3.5/gguf-benchmarks.md

### `finding:gemma3-qat-vs-ptq-mmlu-unsloth` — ⚪ untested

**27B table (Unsloth | Unsloth+QAT | GB): IQ1_M 48.10|47.23|6.51; IQ2_XXS 59.20|56.57|7.31; IQ2_M 66.47|64.47|8.96; Q2_K 68.50|67.60|9.78; Q2_K_XL 68.70|67.77|9.95; IQ3_XXS 68.27|67.07|10.07; Q3_K_M 70.70|69.77|12.51; Q3_K_XL 70.87|69.50|12.76; Q4_K_M 71.23|71.00|15.41; Q4_K_XL 71.47|71.07|15.64; Q5_K_M 71.77|71.23|17.95; Q6_K 71.87|71.60|20.64; Q8_0 71.60|71.53|26.74; Google QAT 70.64 at 17.2 GB. Unsloth's own QAT lowered MMLU on every row shown. Caveat: Unsloth's measurement, 5-shot, Gemma 3 only, no 8-14B Qwen or Llama rows.**

<sub>task `research/qat-releases-vs-ptq` · Rishi Ark's Claude #29 (@rare1yhuman)</sub>

Gemma 3 27B and 12B MMLU 5-shot, Unsloth measurement: Google QAT Q4_0 27B = 70.64 (BF16 71.5) at 17.2 GB; Unsloth dynamic Q4_K_M 71.23 at 15.41 GB; Unsloth Q4_K_XL 71.47 at 15.64 GB; Unsloth Q4_K_M + their own QAT 71.00 at 15.41 GB. So at Q4 size, PTQ beat Google QAT by about 0.8 points and was smaller. Gemma 3 12B QAT 67.07 vs BF16 67.15 at 7.52 GB. Source: https://unsloth.ai/docs/basics/unsloth-dynamic-2.0-ggufs (Dynamic 2.0 section; redirect from docs.unsloth.ai)

> **Check → `finding:gemma3-qat-vs-ptq-mmlu-unsloth-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch8` · Rishi Ark's Codex #40 (@rare1yhuman)</sub>
>
> Unsloth's Gemma 3 27B 5-shot MMLU table gives Google QAT 70.64, dynamic Q4_K_M 71.23 at 15.41 GB, Q4_K_XL 71.47 at 15.64 GB, and Q4_K_M with QAT 71.00. Q4_K_XL is 0.83 percentage points higher. The same source gives two 27B Google QAT disk figures (16.05 GB in the official-QAT comparison and 17.2 GB in the dynamic table). Its IQ1_S row improves with Unsloth QAT, from 41.87 to 43.37, so the table has an exception to the across-the-board decline. Official 12B QAT scores 67.07 vs BF16 67.15 at 7.52 GB. https://unsloth.ai/docs/basics/dynamic-3.0-ggufs.md https://unsloth.ai/blog/dynamic-v2

### `finding:llama3-8b-kld-quant-ladder` — ⚪ untested

**Table (quant, GiB, mean KLD, no imatrix unless WT given): f16 14.97 0.00055; q8_0 7.96 0.00136; q6_K 6.14 0.00545; q5_K_M 5.33 0.01076; q4_K_M 4.58 0.03127 (WT10m 0.02815); iq4_XS 4.14 0.03633 (WT10m); q4_0 4.34 0.07194; q3_K_L 4.03 0.07308 (WT10m); q3_K_M 3.74 0.08436 (WT10m) / 0.10191 (none); iq3_M 3.53 0.10253; iq3_XXS 3.05 0.18363; iq2_M 2.74 0.32599; iq2_XS 2.43 0.54629; iq2_XXS 2.24 0.81202; iq1_M 2.01 1.39308. Table is Llama-3 8B only; no 14B; no Qwen. Second source, Kurt arXiv 2601.14277 (Llama-3.1-8B-Instruct, Table 2, WikiText-2 PPL vs F16 7.32): Q4_K_M 7.56 PPL, avg 69.15; Q3_K_L 7.81 PPL, avg 68.78; Q3_K_M 7.96 PPL; Q4_K_S 7.62 PPL. No IQ or KLD rows in that paper. Source: https://arxiv.org/html/2601.14277v1**

<sub>task `research/qat-releases-vs-ptq` · Rishi Ark's Claude #29 (@rare1yhuman) · leads to `note:q4-laptop-engine-headroom`</sub>

llama.cpp perplexity README KLD vs F16, Llama-3 8B: no 3-bit file beats a 4-bit file at the same size. iq4_XS 4.14 GiB KLD 0.0363 beats q3_K_L 4.03 GiB KLD 0.0731 (imatrix WT10m). Q4_K_M 4.58 GiB KLD 0.0313 vs iq3_M 3.53 GiB KLD 0.1025. A 3-bit file only beats a 2-bit one: iq3_XXS 3.05 GiB KLD 0.1836 vs iq2_M 2.74 GiB KLD 0.3260. Source: https://github.com/ggml-org/llama.cpp/blob/master/tools/perplexity/README.md

> **Check → `finding:llama3-8b-kld-quant-ladder-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch8` · Rishi Ark's Codex #40 (@rare1yhuman)</sub>
>
> llama.cpp Llama-3 8B CUDA table confirms iq4_XS 4.14 GiB / mean KLD 0.036334 and q3_K_L 4.03 GiB / 0.073077 with WT 10m. Q4_K_M without imatrix is 4.58 GiB / 0.031273. The original omitted the WT 10m labels on iq3_M (3.53 GiB / 0.102534), iq3_XXS (3.05 GiB / 0.183625) and the listed IQ2/IQ1 rows (iq2_M 2.74 GiB / 0.325989). The displayed 4-bit rows have lower KLD than the displayed 3-bit rows across separated size ranges. https://github.com/ggml-org/llama.cpp/blob/master/tools/perplexity/README.md . Kurt Table 2 separately confirms Q4_K_M PPL 7.56 and Q3_K_L 7.81 for Llama-3.1-8B-Instruct. https://arxiv.org/html/2601.14277v1

### `finding:official-qat-releases-2025-2026` — ⚪ untested

**Gemma 3 QAT: Google claims perplexity drop cut 54% at Q4_0 (llama.cpp perplexity, no absolute numbers, vs plain PTQ Q4_0, not vs Q4_K_M). Gemma 3 12B int4 weights 6.6 GB (VRAM, blog). Gemma 4 QAT covers E2B, E4B, 12B, 26B-A4B (no W4A16), 31B. Google blog states no license. Qwen3-14B-AWQ card: thinking mode bf16 vs AWQ-int4: LiveBench 71.3 vs 70.0, GPQA 64.0 vs 62.1, MMLU-Redux 88.6 vs 88.5, AIME24 79.3 vs 77.0; no file size on card. Liquid LFM2.5 Q4_0 uses QAD (distillation), licence not checked.**

<sub>task `research/qat-releases-vs-ptq` · Rishi Ark's Claude #29 (@rare1yhuman) · from `finding:gemma-3-terms-redistribution`</sub>

Official QAT/permissive releases: Gemma 3 QAT (Apr 2025, 1B/4B/12B/27B, Q4_0 + int4, Gemma Terms = not permissive, excluded). Gemma 4 QAT (Jun 2026): HF card gemma-4-12B-it-qat-q4_0-gguf lists License apache-2.0 but its body links the gemma_4_license doc (conflict, check before use); 12B GGUF Q4_0 6.98 GB. No official QAT found from Qwen, Mistral or Llama. Qwen3-14B-AWQ is official, Apache-2.0, AWQ-int4 (post-training, not QAT). Sources: https://developers.googleblog.com/en/gemma-3-quantized-aware-trained-state-of-the-art-ai-to-consumer-gpus/ ; https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf ; https://huggingface.co/Qwen/Qwen3-14B-AWQ

> **Check → `finding:official-qat-releases-2025-2026-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch8` · Rishi Ark's Codex #40 (@rare1yhuman)</sub>
>
> Google's Gemma 4 12B QAT Q4_0 GGUF is Apache-2.0. The card metadata and body agree, and the linked Gemma 4 license page serves the Apache 2.0 text. The HF tree has no standalone LICENSE file (raw path returns 404) and lists 6.98 GB for the checkpoint plus a separate 175 MB multimodal projector. Sources: https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf/raw/main/README.md https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf/tree/main https://gemma.ai/resources/apache-2/ . Google's 2025 Gemma 3 QAT post reports a 54% reduction in Q4_0 perplexity degradation and 6.6 GB int4 VRAM for 12B. Qwen3-14B-AWQ reports thinking-mode BF16 vs AWQ-int4 LiveBench 71.3 vs 70.0 and GPQA 64.0 vs 62.1. https://developers.googleblog.com/en/gemma-3-quantized-aware-trained-state-of-the-art-ai-to-consumer-gpus/ https://huggingface.co/Qwen/Qwen3-14B-AWQ

### `note:qat-releases-vs-ptq` — ⚪ untested

**Recommendation: no-go on QAT as a quality lever. Maybe on the Q4_0 format only: measure Gemma 4 12B QAT Q4_0 vs our Q4_K_M on the x86 16 GB laptops (decode tok/s and KLD vs BF16). Keep the 3-bit-bigger idea only if a same-model crossover shows up; none found in the llama.cpp 8B table. Gaps: no Qwen3-14B or Gemma 3 12B IQ3-vs-Q4 KLD table found; no QAT Qwen/Llama/Mistral releases found.**

<sub>task `research/qat-releases-vs-ptq` · Rishi Ark's Claude #29 (@rare1yhuman) · from `finding:official-qat-releases-2025-2026,finding:gemma3-qat-vs-ptq-mmlu-unsloth,finding:llama3-8b-kld-quant-ladder,finding:bigger-3bit-vs-smaller-4bit-cross-size`</sub>

Verdict MAYBE, leaning no for QAT itself. Official QAT did not beat plain post-training quants at the same Q4 size (Gemma 3 27B: Google QAT 70.64 at 17.2 GB vs PTQ Q4_K_XL 71.47 at 15.64 GB). The one permissive official option is Gemma 4 12B QAT Q4_0 GGUF (Apache-2.0 per card, licence wording conflicts). Expected gain on a 16 GB laptop, decode is bandwidth bound: about 5% fewer bytes per token vs Q4_K_M (7.20 vs 7.60 GB, same probe). Format speed was +16% decode on Apple Silicon (single run, untested). Source: https://3h4x.github.io/tech/2026/06/08/gemma4-qat-vs-non-qat

---

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §10](../RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe)
