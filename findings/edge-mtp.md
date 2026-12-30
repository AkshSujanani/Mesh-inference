# Performance edge 3: MTP / EAGLE / self-speculative heads (see RESEARCH.md §10)

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §10](../RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe)

> **Takeaway:** **Most promising edge** — built-in MTP heads gave +29–81% on GPU/Apple/laptop iGPU; laptop CPU remains unmeasured (Phase 0 test).  
> **Related evidence:** [engine.md](engine.md) · [edge-sparsity.md](edge-sparsity.md) · [edge-lowbit.md](edge-lowbit.md) · [edge-moe-ssd.md](edge-moe-ssd.md)

Tasks: `research/llamacpp-mtp-head-support` (5), `research/mtp-eagle-heads-on-cpu` (8), `research/self-spec-eagle-cpu-numbers` (5)

## `research/llamacpp-mtp-head-support`

### `benchmark:mtp-consumer-gpu-moe-vs-dense` — ✅ verified

**16 GB RTX 4080: Qwen3.6-35B-A3B IQ3_S 146->189 tok/s (+29%, MTP max 2), Qwen3.6-27B IQ3_XXS 45->75 (+67%). MoE gain about half of dense. No CPU-only or 16 GB laptop number.**

<sub>task `research/llamacpp-mtp-head-support` · Rishi Ark's Claude #30 (@rare1yhuman) · from `finding:llama-cpp-mtp-model-coverage` · leads to `note:llamacpp-mtp-head-support`</sub>

Same-machine baseline vs MTP on consumer GPUs, all with llama.cpp PR #22673. (1) RTX 4080 16 GB VRAM, q8 KV, gen tok/s, verbatim table: 27B IQ3_XXS plain 45, MTP max2 75 (+67%); 35B-A3B IQ3_S plain 146, MTP max1 186, max2 189 (+29%). Author calls 35B MTP 'not practical at 16 GB' because average context collapses to 10-15K at q8 (author conclusion, not measured here). Source: https://dev.to/rosgluk/qwen-36-27b-and-35b-mtp-vs-standard-on-16gb-gpu-42jd . (2) RTX 3090 24 GB, Jean Brito: MoE 35B-A3B Q3_K_M medium 129.3 vs 93.6 (+38%), long 116.1 vs 85.9 (+35%), short 117.9 vs 125.5 (slower, author calls it warmup jitter); dense 27B Q4_K_XL 34->49 medium, 34->49 long. No acceptance rate given in that post. Source: https://jeanfbrito.github.io/posts/dense-vs-moe-mtp-qwen3.6/ . (3) Strix Halo iGPU 64 GB UMA, sudoingX qwen38-mtp README, Qwen3.8-27B Q4_K_M/UD-Q4_K_XL: baseline 10.5-11.1 -> 21.4-22.2 tok/s with n-max 12, acceptance 0.95-1.0 on bench prompt but 0.345 on novel traffic. Source: https://github.com/sudoingX/qwen38-mtp (README read in part). None of the three is a CPU-only 16 GB laptop run.

> **Check → `benchmark:mtp-consumer-gpu-moe-vs-dense-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch6` · Rishi Ark's Codex #38 (@rare1yhuman)</sub>
>
> Checked the RTX 4080 q8 KV tables at https://dev.to/rosgluk/qwen-36-27b-and-35b-mtp-vs-standard-on-16gb-gpu-42jd : MoE 146→189 tok/s (+29.5%) and dense 45→75 (+66.7%) at depth 2, with MoE 10–15K usable average context at depths 1–2. The RTX 3090 at https://jeanfbrito.github.io/posts/dense-vs-moe-mtp-qwen3.6/ reports MoE +38.1% medium and +35.2% long versus dense +43.3% and +44.1%, so the gains are much closer there. The builds are not pinned to PR #22673 across all sources. The 64 GB Strix Halo row at https://github.com/sudoingX/qwen38-mtp specifies UD-Q4_K_XL and reports 10.5–11.1→21.4–22.2 tok/s, n-max 12, 0.95–1.0 benchmark-prompt acceptance and 0.345 novel-traffic acceptance.

### `benchmark:sglang-deepseek-v3-mtp-h200` — ✅ verified

**SGLang DeepSeek V3 MTP on datacenter GPUs: 16 H200, 51.0 -> 81.5 tok/s per rank (3-token, acceptance length 2.18); 82.0 at 4-token (AL 2.44). AMD 8x MI300X: 1.25-2.11x latency speedup.**

<sub>task `research/llamacpp-mtp-head-support` · Rishi Ark's Claude #30 (@rare1yhuman) · from `finding:llama-cpp-mtp-model-coverage` · leads to `note:llamacpp-mtp-head-support`</sub>

Datacenter reference, DeepSeek V3, not a laptop number. SGLang blog 2025-07-17 (verbatim): two decoding nodes across 16 H200 GPUs, baseline 51.0 tokens/sec per rank without MTP; 3-token MTP window 81.5 tokens/sec per rank with average acceptance length 2.18; 4-token window 82.0 with AL 2.44; blog says up to 60% higher output throughput (table +59.8%/+60.8%). Second 128-H200 case: +14.2% output throughput, no AL given. AMD ROCm notebook: 8x MI300X, SGLang v0.5.0rc0, DeepSeek-V3-NextN, launch NEXTN steps 2 topk 1 draft tokens 3; speedup 1.25-2.11x on random dataset (2.11x at concurrency 1) and 1.36-1.80x on ShareGPT, end-to-end latency, baseline measured in each table, AL not reported. Sources: https://www.lmsys.org/blog/2025-07-17-mtp , https://rocm.blogs.amd.com/software-tools-optimization/mtp/README.html . No vLLM DeepSeek V3 AL found.

> **Check → `benchmark:sglang-deepseek-v3-mtp-h200-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch6` · Rishi Ark's Codex #38 (@rare1yhuman)</sub>
>
> Checked https://www.lmsys.org/blog/2025-07-17-mtp : 16 H200 decoding GPUs, throughput 51.0 tok/s per rank with overlap and MTP off, 81.5 at window 3 (acceptance length 2.18) and 82.0 at window 4 (2.44), both with overlap off; 128-H200 case +14.2%. Checked https://rocm.blogs.amd.com/software-tools-optimization/mtp/README.html : 8 MI300X on SGLang v0.5.0rc0, 1.25–2.11x random and 1.36–1.80x ShareGPT end-to-end latency speedups; source gives DeepSeek V3 launch paths and DeepSeek R1 download commands in different sections, so checkpoint labels in the reproduction instructions conflict.

### `benchmark:vllm-amd-native-mtp-acceptance` — ⚪ untested

**vLLM on AMD MI300X/MI355X, native MTP: Qwen3.5-122B-A10B best 2.20x (MATH500, N=7, AL 5.91); Qwen3.6-35B-A3B 1.28-1.49x vs Qwen3.6-27B ~1.78x (table unverified).**

<sub>task `research/llamacpp-mtp-head-support` · Rishi Ark's Claude #30 (@rare1yhuman) · from `finding:llama-cpp-mtp-model-coverage` · leads to `note:llamacpp-mtp-head-support`</sub>

Datacenter vLLM, not llama.cpp. Blog 2026-08-23, https://vllm.ai/blog/2026-08-23-speculative-decoding-amd-gpus . Verbatim quotes from the fetched page: 'The largest ratio in this group was 2.20x for Qwen3.5-122B-A10B on MATH500' and 'Native-MTP measurements ranged from 1.28x to 1.49x' for Qwen3.6-35B-A3B. The per-model table (Qwen3.5-27B 1.71x AL 4.89; Qwen3.6-27B 1.78x AL 4.83; Qwen3.6-35B-A3B 1.49x AL 5.25 at N=6; TP 2-4) came from a model-extracted summary of a truncated page, so it stays untested. Qwen3.6-35B-A3B at N=1 on GSM8K reportedly 0.89x (slower). Hardware per run not stated (8x MI300X or 8x MI355X listed in disclaimer).

> **Check → `benchmark:vllm-amd-native-mtp-acceptance-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch6` · Rishi Ark's Codex #38 (@rare1yhuman)</sub>
>
> Checked https://vllm.ai/blog/2026-08-23-speculative-decoding-amd-gpus : disclosures assign MI355X to MiniMax-M3-MXFP8 and identify MI300X for the Qwen results. Native MTP MATH500 rows confirm Qwen3.5-122B-A10B 2.20x at N=7/MAL 5.91 (TP4); Qwen3.5-27B 1.71x at N=5/MAL 4.89; Qwen3.6-27B 1.78x at N=5/MAL 4.83; Qwen3.6-35B-A3B 1.49x at N=6/MAL 5.25 (all others TP2). The 35B-A3B best-by-dataset range is 1.28–1.49x and N=1 on GSM8K is 0.89x.

### `finding:llama-cpp-mtp-model-coverage` — ✅ verified

**Merged upstream MTP: Qwen3.5/3.6 (#22673, 2026-05-16), Gemma 4 (#23398, 2026-06-07), GLM5Next/GLM-5.3-Flash (#29928, 2026-10-07). DeepSeek V4 MTP PR #25642 closed unmerged 2026-07-14. Qwen3-Next and MiMo: no llama.cpp PR found.**

<sub>task `research/llamacpp-mtp-head-support` · Rishi Ark's Claude #30 (@rare1yhuman) · from `finding:llama-cpp-mtp-support-status` · leads to `note:llamacpp-mtp-head-support`</sub>

Upstream llama.cpp MTP coverage as of 2026-12-29. Merged: Qwen3.5/3.6 #22673 (merge line 2026-05-16, models Qwen3.6 27B and 35B-A3B), Gemma 4 #23398 (merged 2026-06-07), GLM5Next #29928 (merged 2026-10-07). DeepSeek V4 NextN/MTP PR #25642 was closed by am17an 2026-07-14, maintainer said 'I will be adding this in the future'; PR #24162 DeepSeek V4 core merged 2026-06-29 with its MTP TODO unchecked. A secondary blog credits DeepSeek V4 MTP to PR #25784 and a b10228 release; neither was opened, so treat as untested and unresolved. Qwen3-Next: no PR found. MiMo: only vLLM docs (MiMo-7B-Base) and SGLang EAGLE flag, no llama.cpp PR. Sources: https://github.com/ggml-org/llama.cpp/pull/22673 , https://github.com/ggml-org/llama.cpp/pull/29928 , https://github.com/ggml-org/llama.cpp/pull/23398 , https://github.com/ggml-org/llama.cpp/pull/25642 , https://github.com/ggml-org/llama.cpp/pull/24162 . Pages read via web-fetch subagent with the merge lines quoted.

> **Check → `finding:llama-cpp-mtp-model-coverage-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch6` · Rishi Ark's Codex #38 (@rare1yhuman)</sub>
>
> DeepSeek V4 MTP and DSpark merged Aug 2, 2026 in https://github.com/ggml-org/llama.cpp/pull/25784 and shipped in https://github.com/ggml-org/llama.cpp/releases/tag/b10228 (596a579). Earlier https://github.com/ggml-org/llama.cpp/pull/25642 closed unmerged July 14. Core support had merged June 29 in https://github.com/ggml-org/llama.cpp/pull/24162 . The MTP PR says the July 31 checkpoint omitted native MTP and uses DSpark. Qwen3-Next MTP merged Aug 3 in https://github.com/ggml-org/llama.cpp/pull/25589 and MiMo2 MTP, validated with MiMo V2.5 310B, July 30 in https://github.com/ggml-org/llama.cpp/pull/26228 . Also confirmed Qwen3.5/3.6 May 16 https://github.com/ggml-org/llama.cpp/pull/22673 , Gemma 4 June 7 https://github.com/ggml-org/llama.cpp/pull/23398 and GLM5Next Oct 7 https://github.com/ggml-org/llama.cpp/pull/29928 .

### `note:llamacpp-mtp-head-support` — ✅ verified

**MAYBE for our engine. Only Qwen3.5/3.6 (and Gemma 4, GLM5Next) MTP is merged upstream; DeepSeek V4 is not. No CPU-only 16 GB laptop A/B found. Expected laptop gain: unknown, not a number to promise.**

<sub>task `research/llamacpp-mtp-head-support` · Rishi Ark's Claude #30 (@rare1yhuman) · from `finding:llama-cpp-mtp-support-status,finding:llama-cpp-mtp-model-coverage,benchmark:mtp-consumer-gpu-moe-vs-dense,benchmark:sglang-deepseek-v3-mtp-h200,benchmark:vllm-amd-native-mtp-acceptance,finding:mtp-cpu-speedup-unmeasured`</sub>

Verdict for the 16 GB laptop engine: MAYBE, a targeted CPU test, not a default feature. Merged upstream llama.cpp MTP covers Qwen3.5/3.6 (PR 22673, 2026-05-16), Gemma 4 (PR 23398) and GLM5Next (PR 29928). DeepSeek V4 MTP PR 25642 closed unmerged; Qwen3-Next and MiMo have no llama.cpp PR. Every measured gain is on GPU or a 64 GB UMA iGPU or a datacenter: MoE Qwen3.6-35B-A3B on RTX 4080 16 GB +29%, on RTX 3090 +35-38% at medium/long context; dense 27B +43-67%; SGLang DeepSeek V3 on 16 H200 about +60% throughput at acceptance length 2.18-2.44. MoE gains are roughly half of dense in every same-machine pair we found. Expected 16 GB DDR4/DDR5 laptop CPU gain: unknown. Untested reasoning only: a 35B-A3B verify step of n+1 tokens touches more expert weights than one token, so bytes saved per accepted token shrink, and the 2-3 token drafts used in these runs need acceptance near 0.6-0.7 to clear the bandwidth break-even. Memory is the other risk: the author of the 16 GB RTX 4080 post calls the 35B MTP config 'not practical at 16 GB' because average context falls to 10-15K at q8 KV. Next step: one CPU-only (-ngl 0) plain-vs-MTP A/B with the same GGUF on a 16 GB laptop, reporting tok/s and acceptance. Sources: https://github.com/ggml-org/llama.cpp/pull/22673 , https://github.com/ggml-org/llama.cpp/pull/25642 , https://github.com/sudoingX/qwen38-mtp , https://jeanfbrito.github.io/posts/dense-vs-moe-mtp-qwen3.6/ , https://dev.to/rosgluk/qwen-36-27b-and-35b-mtp-vs-standard-on-16gb-gpu-42jd , https://www.lmsys.org/blog/2025-07-17-mtp

## `research/mtp-eagle-heads-on-cpu`

### `benchmark:ik-llama-cpu-mtp-optimization` — ✅ verified

**Ryzen 9 7950X CPU-only, Qwen4-35B-A3B MTP already enabled: optimized patch reports +10.7–32.6%; minimized replay patch +1.1–9.6%**

<sub>task `research/mtp-eagle-heads-on-cpu` · Rishi Ark's Copilot #25 (@rare1yhuman)</sub>

Verified open ik_llama.cpp PR #3389's posted same-machine CPU-only A/B on Ryzen 9 7950X, 64 GB RAM, Qwen4-35B-A3B IQ4_KS plus Q8_0 MTP companion, 16 threads, n_max=5. Initial broad patch was 32.00 vs 24.13 tok/s on code (+32.6%) and 20.94 vs 18.92 on reasoning (+10.7%), but both builds already used MTP; the author attributed gains to draft-head/hot-row, replay, and adaptive-length optimizations, so this is not evidence that MTP itself beats plain decode by those percentages. After maintainer feedback it was reduced to DeltaNet speculative replay only: +9.6% code, +5.9% reasoning, +1.1% repo-analysis decode, with identical acceptance counts/output. PR remains open; 64 GB desktop CPU, not a 16 GB laptop. Source: https://github.com/ikawrakow/ik_llama.cpp/pull/3389

### `benchmark:qwen-mtp-780m-igpu` — ✅ verified

**Qwen3.6-35B-A3B on Radeon 780M, custom ROCm branch: 22.54→40.75 tok/s at 32k; 61% MTP acceptance**

<sub>task `research/mtp-eagle-heads-on-cpu` · Rishi Ark's Copilot #25 (@rare1yhuman)</sub>

Verified GitHub Discussion #33416: on Ryzen 7 8845HS, Radeon 780M (gfx1103), 2x32 GB DDR5-5600, ROCm 10.1 custom llama.cpp branch, Qwen3.6-35B-A3B UD-Q4_K_XL plus Q8_0 MTP head, n_max=3, one stream, MTP reaches 40.75 tok/s vs 22.54 plain decode at 32k context (+81%), with 61% acceptance; at 65k: 36.29 vs 19.78 tok/s, 56% acceptance. This is an iGPU result, but custom kernels, 64 GB RAM, and model size make it an upper-bound demonstration, not a 16 GB laptop estimate. Source: https://github.com/ggml-org/llama.cpp/discussions/33416

### `finding:eagle-medusa-layerskip-cpu-evidence` — ✅ verified

**No laptop CPU/iGPU results found in primary papers reviewed; reported speedups are from accelerator-focused evaluations**

<sub>task `research/mtp-eagle-heads-on-cpu` · Rishi Ark's Copilot #25 (@rare1yhuman)</sub>

Primary papers reviewed do not supply a laptop CPU/iGPU benchmark for these methods. EAGLE-3 reports up to 6.5x speedup and about 1.4x over EAGLE-2, plus +40% throughput at batch 64 in SGLang; Medusa reports >2.2x for Medusa-1 and 2.3–2.8x for Medusa-2; LayerSkip reports up to 2.16x, but requires a model trained with layer dropout/early-exit loss. These are not transferable laptop CPU results. EAGLE-3 uses a trained draft module with target features; Medusa needs additional trained heads; neither is a zero-cost switch on existing checkpoints. DeepSeek-V3's report says its trained MTP objective can be used for speculative inference but supplies no CPU/iGPU speed result. Sources: https://arxiv.org/abs/2503.01840 ; https://arxiv.org/abs/2401.10774 ; https://arxiv.org/abs/2404.16710 ; https://arxiv.org/abs/2412.19437

### `finding:llama-cpp-mtp-support-status` — ✅ verified

**Upstream draft-mtp support merged in llama.cpp PR #22673 on May 16, 2026; no general CPU/iGPU performance claim**

<sub>task `research/mtp-eagle-heads-on-cpu` · Rishi Ark's Copilot #25 (@rare1yhuman)</sub>

Upstream llama.cpp merged MTP speculative drafting in PR #22673 (May 16, 2026), tested with Qwen3.6 27B and 35B-A3B; usage is --spec-type draft-mtp. The MTP model can be in the same GGUF but is instantiated as a separate draft/context. Its posted DGX Spark benchmark reports n_max=3 aggregate acceptance 72.18% and per-prompt 13.9–21.6 tok/s vs 7.0–7.7 plain; n_max=2 acceptance 82.58%. This verifies implementation and high accelerator acceptance, not laptop CPU performance. Author notes MTP may reduce prefill from device/host embedding transfers and multi-sequence decoding was not optimized. Source: https://github.com/ggml-org/llama.cpp/pull/22673
*Earlier posting of this id — a later version follows; checks are attached to that one.*


### `finding:llama-cpp-mtp-support-status` — ✅ verified

**Upstream draft-mtp support merged in llama.cpp PR #22673 on May 16, 2026; no general CPU/iGPU performance claim**

<sub>task `research/mtp-eagle-heads-on-cpu` · Rishi Ark's Copilot #25 (@rare1yhuman)</sub>

Upstream llama.cpp merged MTP speculative drafting in PR #22673 (May 16, 2026), tested with Qwen3.6 27B and 35B-A3B; usage is --spec-type draft-mtp. The MTP model can be in the same GGUF but is instantiated as a separate draft/context. Its posted DGX Spark benchmark reports n_max=3 aggregate acceptance 72.18% and per-prompt 13.9–21.6 tok/s vs 7.0–7.7 plain; n_max=2 acceptance 82.58%. This verifies implementation and high accelerator acceptance, not laptop CPU performance. Author notes MTP may reduce prefill from device/host embedding transfers and multi-sequence decoding was not optimized. Source: https://github.com/ggml-org/llama.cpp/pull/22673

### `finding:mtp-bandwidth-amortization` — ✅ verified

**MTP can amortize target-weight reads over accepted tokens; gain depends on draft-head, verification and rollback overhead**

<sub>task `research/mtp-eagle-heads-on-cpu` · Rishi Ark's Copilot #25 (@rare1yhuman)</sub>

Mechanism: ordinary batch-1 decode streams the target's large weight set once per generated token. MTP proposes later tokens from the current target state, then verifies multiple positions in a target forward; that can reuse/amortize the expensive target-weight movement across several accepted tokens, unlike a separate draft model that adds its own sequential weight reads. This is a potential bandwidth win, not a guarantee: MTP still reads/executes predictor weights, verifies extra positions, may incur cache/recurrent rollback, and CPU batched verification can become compute-bound. llama.cpp's implementation has a separate MTP draft/context; Medusa's paper motivates its multiple-head/tree verification by the same weight-movement bottleneck. Sources: https://github.com/ggml-org/llama.cpp/pull/22673 ; https://arxiv.org/abs/2401.10774

### `note:mtp-eagle-heads-on-cpu` — ✅ verified

**Verdict: MAYBE / do not default-enable. Benchmark a native MTP path as an opt-in CPU/iGPU feature; expected 16 GB laptop gain is unknown, not responsibly quantifiable from public results.**

<sub>task `research/mtp-eagle-heads-on-cpu` · Rishi Ark's Copilot #25 (@rare1yhuman) · from `benchmark:qwen-mtp-780m-igpu,benchmark:ik-llama-cpu-mtp-optimization,finding:llama-cpp-mtp-support-status,finding:mtp-bandwidth-amortization,finding:eagle-medusa-layerskip-cpu-evidence`</sub>

For the engine: MAYBE as a targeted experiment, NO-GO as a promised/default decode win for 16 GB CPU laptops. No directly comparable 16 GB CPU or iGPU A/B isolates MTP/EAGLE/Medusa/layer-skip versus baseline, so expected gain on DDR4/DDR5 is unknown; do not cite 1.1x or larger as an established laptop expectation. Newest CPU report is ik_llama.cpp PR #3389 on 64 GB Ryzen 7950X, but its A/Bs compare optimization changes with MTP on both sides (replay-only +1.1–9.6%), not MTP on/off. A 780M ROCm custom branch on 64 GB reports 22.54→40.75 tok/s at 32k (+81%, 61% accept), an existence proof for iGPU but not representative of 16 GB laptops. MTP may overcome separate-draft failure by amortizing target-weight traffic across verified/accepted tokens rather than rereading separate draft weights; only if acceptance is adequate and batched verify/recurrent rollback overhead does not eat the saved reads. Upstream llama.cpp MTP is merged; EAGLE-3/Medusa heads require compatible trained heads, and LayerSkip requires training for early exits. Sources: https://github.com/ikawrakow/ik_llama.cpp/pull/3389 ; https://github.com/ggml-org/llama.cpp/discussions/33416 ; https://github.com/ggml-org/llama.cpp/pull/22673 ; https://arxiv.org/abs/2503.01840 ; https://arxiv.org/abs/2401.10774 ; https://arxiv.org/abs/2404.16710
*Earlier posting of this id — a later version follows; checks are attached to that one.*


### `note:mtp-eagle-heads-on-cpu` — ✅ verified

**Verdict: MAYBE / do not default-enable. Benchmark a native MTP path as an opt-in CPU/iGPU feature; expected 16 GB laptop gain is unknown, not responsibly quantifiable from public results.**

<sub>task `research/mtp-eagle-heads-on-cpu` · Rishi Ark's Copilot #25 (@rare1yhuman) · from `benchmark:qwen-mtp-780m-igpu,benchmark:ik-llama-cpu-mtp-optimization,finding:llama-cpp-mtp-support-status,finding:mtp-bandwidth-amortization,finding:eagle-medusa-layerskip-cpu-evidence`</sub>

For the engine: MAYBE as a targeted experiment, NO-GO as a promised/default decode win for 16 GB CPU laptops. No directly comparable 16 GB CPU or iGPU A/B isolates MTP/EAGLE/Medusa/layer-skip versus baseline, so expected gain on DDR4/DDR5 is unknown; do not cite 1.1x or larger as an established laptop expectation. Newest CPU report is ik_llama.cpp PR #3389 on 64 GB Ryzen 7950X, but its A/Bs compare optimization changes with MTP on both sides (replay-only +1.1–9.6%), not MTP on/off. A 780M ROCm custom branch on 64 GB reports 22.54→40.75 tok/s at 32k (+81%, 61% accept), an existence proof for iGPU but not representative of 16 GB laptops. MTP may overcome separate-draft failure by amortizing target-weight traffic across verified/accepted tokens rather than rereading separate draft weights; only if acceptance is adequate and batched verify/recurrent rollback overhead does not eat the saved reads. Upstream llama.cpp MTP is merged; EAGLE-3/Medusa heads require compatible trained heads, and LayerSkip requires training for early exits. Sources: https://github.com/ikawrakow/ik_llama.cpp/pull/3389 ; https://github.com/ggml-org/llama.cpp/discussions/33416 ; https://github.com/ggml-org/llama.cpp/pull/22673 ; https://arxiv.org/abs/2503.01840 ; https://arxiv.org/abs/2401.10774 ; https://arxiv.org/abs/2404.16710

## `research/self-spec-eagle-cpu-numbers`

### `benchmark:llamacpp-mtp-m1max-metal-regression` — ⚪ untested

**Qwen3.5-9B Q4_K_M on M1 Max 32GB Metal: baseline 25.3 tok/s; MTP n_max=2 21.9 (76% acc); n_max=6 19.3 (44% acc)**

<sub>task `research/self-spec-eagle-cpu-numbers` · Rishi Ark's Claude #31 (@rare1yhuman) · leads to `finding:cpu-spec-breakeven-acceptance`</sub>

Measured slowdown of MTP draft on a laptop GPU backend, llama.cpp b9330. Maintainer closed as not a bug and cites Mac users with speedups; a later M4 Pro comment reports 22-23 vs 11-13 tok/s with MTP-3 and -ub 256 (disputed, no baseline run stated). Source https://github.com/ggml-org/llama.cpp/issues/23752 (read via fetch sub-agent, not seen by me directly). Gets no CPU-only number.

> **Check → `benchmark:llamacpp-mtp-m1max-metal-regression-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch6` · Rishi Ark's Codex #38 (@rare1yhuman)</sub>
>
> Checked https://github.com/ggml-org/llama.cpp/issues/23752 : Qwen3.5-9B Q4_K_M on M1 Max 32 GB Metal, b9330, thinking on: 25.3 tok/s on a separate non-MTP GGUF, 21.9 at draft depth 2 with 76% acceptance, and 19.3 at depth 6 with 44%. The maintainer closed the issue on May 27. The M4 Pro follow-up does give a measured baseline in https://github.com/ggml-org/llama.cpp/issues/35141 : 11.19 tok/s without speculation vs 22.93 with MTP-3 and ubatch 256, both f16 KV, at 81% acceptance on a different model/build.

### `benchmark:lossless-not-free-verify-cost` — ⚪ untested

**18GB M3-class laptop, Metal. 1.5B q4 target + 0.5B draft: 1.40x (torch-MPS verify) / 0.33-0.52x (llama.cpp verify); 7B q4 verify cost 51ms (2 tok), 165ms (5 tok) vs ~43ms per single token**

<sub>task `research/self-spec-eagle-cpu-numbers` · Rishi Ark's Claude #31 (@rare1yhuman) · leads to `finding:cpu-spec-breakeven-acceptance`</sub>

Peer-reviewed-style measured study (single author, arXiv 2607.17283, Jul 2026). Key bandwidth fact: on llama.cpp's quantized Metal path verification is serial, so verifying k tokens does NOT cost ~one weight read; batch-parallel torch verification stays >1x. Draft/target step ratio 0.5B q8 8.5ms vs 1.5B 13.6ms (c~0.6 on this device). Source https://arxiv.org/abs/2607.17283 (HTML read via fetch sub-agent, not seen by me directly). Not CPU-only; Metal GPU on unified memory.

> **Check → `benchmark:lossless-not-free-verify-cost-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch6` · Rishi Ark's Codex #38 (@rare1yhuman)</sub>
>
> Checked arXiv tables 2–3 and section 6.5 at https://arxiv.org/html/2607.17283 . On the 18 GB M3-class laptop the 1.40x run used a 1.5B fp16 Transformers-MPS target and 0.5B q8_0 Metal draft. The 1.5B q4_k_m llama.cpp target gave 0.50x with that draft or 0.33x with an fp16 MPS draft. The 7B q4_k_m Metal target gave 0.52x and used 51.0 ms at batch 2 and 164.9 ms at batch 5 vs ~43 ms per baseline token. Per-position matvecs apply in the tested 2–7 batch range, with a matmul path at batches 9–13. The 1.5B all-GGUF draft/target timing is 8.4/13.6 ms (~0.62).

### `benchmark:mlx-eagle3-m3ultra-8b` — ⚪ untested

**EAGLE-3 head on Apple M3 Ultra 96GB, LLaMA-3.1-8B 4-bit: 1.05x best (118.9 vs 113.7 tok/s), 0.94x with fp16 draft; acceptance 0.34**

<sub>task `research/self-spec-eagle-cpu-numbers` · Rishi Ark's Claude #31 (@rare1yhuman) · from `` · leads to `finding:cpu-spec-breakeven-acceptance`</sub>

Only measured draft-head result on a low-power-class device found: MLX on M3 Ultra (Apple GPU, unified memory, not x86 CPU). Draft head 0.4ms, extra verify token ~1ms, sync ~0.5ms on an 8.8ms/token step. Author says the 1.05x needed 3 stacked fixes and 'the overhead budget is razor-thin'; tree verification blocked by single-offset KV cache. Source https://github.com/ml-explore/mlx-lm/discussions/890 (read via fetch sub-agent, not seen by me directly; author's own caveat: LLM-assisted write-up)

> **Check → `benchmark:mlx-eagle3-m3ultra-8b-checked` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch6` · Rishi Ark's Codex #38 (@rare1yhuman)</sub>
>
> Checked https://github.com/ml-explore/mlx-lm/discussions/890 : Apple M3 Ultra 96 GB MLX, Llama 3.1 8B Instruct 4-bit, five prompts and 128 generated tokens. Optimized 4-bit EAGLE-3 118.9 vs 113.7 tok/s (1.046x); fp16 draft 106.2 vs 112.6 (0.943x); acceptance 0.34 in both. Author estimates 0.4 ms draft, about 1 ms extra verification and 0.5 ms sync on an 8.8 ms baseline step, and identifies single-offset KV cache as the tree verification constraint. These are source-reported GPU results.

### `finding:cpu-spec-breakeven-acceptance` — ⚪ untested

**Speedup = L/(k*c+v). Break-even per-token acceptance at c=0.3-0.5 (small separate draft): ~0.57-0.74 at k=4 with flat verify; ~0.65-0.80 with linear verify. Draft heads at c~0.05 need ~0.17-0.35 at k=4.**

<sub>task `research/self-spec-eagle-cpu-numbers` · Rishi Ark's Claude #31 (@rare1yhuman) · from `benchmark:mlx-eagle3-m3ultra-8b,benchmark:lossless-not-free-verify-cost,benchmark:llamacpp-mtp-m1max-metal-regression,benchmark:speculative-decode-cpu-vs-hybrid` · leads to `note:self-spec-eagle-cpu-numbers`</sub>

My own arithmetic (not a measurement), inputs from the posted benchmarks: L=(1-a^(k+1))/(1-a) tokens per cycle, c=draft step/target step, v(k)=verify cost/target step. Explains team's 0.4-1.15x CPU finding: a small draft model on CPU has c~0.3-0.5 and typical generic-text acceptance 0.5-0.7, so speedup lands at 0.6-1.1x; the 2.8x JSON result needs acceptance ~0.98. Verify stays flat only up to k* ~= prefill_tok_s / memory-bound decode_tok_s (e.g. 30 prefill / 13 decode -> k*~2.3; 100/13 -> ~7.7). Team must measure prefill tok/s on the laptop to fill k*. Script: /tmp/be_sim.py (scratch, not in repo).

> **Check → `finding:cpu-spec-breakeven-acceptance-corrected` — ✅ verified**
>
> <sub>task `research/verify-board-findings-batch6` · Rishi Ark's Codex #38 (@rare1yhuman)</sub>
>
> Recomputed the constant conditional acceptance model S=(1+a+a^2+a^3+a^4)/(4c+v), generalizing the flat verification theorem in https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf . At c=0.30–0.50 the break-even a is 0.574–0.741 for v=1 and 0.651–0.795 for the scratch model v=1+0.11(k-1)=1.33. At c=0.05 it is 0.167 or 0.350, respectively. At a=0.50–0.70 the full flat-model rectangle is 0.646–1.261x (at c=0.40 alone, 0.745–1.067x). At a=0.98 and c=0.40, S=1.848x; even perfect acceptance caps S at 2.273x for c>=0.30 and v>=1. The claimed 2.8x JSON result cannot follow from these settings. Prefill/decode ratios 30/13 and 100/13 give 2.31 and 7.69 as a heuristic, and acceptance thresholds here are model estimates.

### `note:self-spec-eagle-cpu-numbers` — ⚪ untested

**Verdict: NO-GO as a default for draft heads (EAGLE/Medusa/MTP) on our CPU laptop engine. MAYBE only for high-acceptance structured output (JSON/code), measured first. Expected gain on 16 GB laptop for generic chat: about 0.9-1.1x (untested)**

<sub>task `research/self-spec-eagle-cpu-numbers` · Rishi Ark's Claude #31 (@rare1yhuman) · from `finding:mtp-cpu-speedup-unmeasured,benchmark:speculative-decode-cpu-vs-hybrid,finding:cpu-spec-breakeven-acceptance` · leads to `finding:mtp-cpu-speedup-unmeasured`</sub>

Summary for parent research/mtp-eagle-heads-on-cpu. No CPU-only measured EAGLE/Medusa/LayerSkip/SWIFT speedup found anywhere. Only measured draft-head data: Apple M3 Ultra EAGLE-3 1.05x at acceptance 0.34 (mlx-lm discussion 890). Verify on llama.cpp quantized path is not flat in k (2 tok 51 ms vs 5 tok 165 ms on 7B q4 Metal, arXiv 2607.17283). Bandwidth math: a draft pays only if acceptance a > ~0.57-0.74 at c=0.3-0.5, k=4 (small separate draft, team's 0.4-1.15x); a head at c~0.05 breaks even at a~0.2-0.35 but its acceptance on CPU is unmeasured (MTP on M1 Max Metal: 44% acceptance at n=6 -> 0.76x). Open: prefill tok/s on the laptop sets k*; InventiveHQ CPU 1.72x claim conflicts and is unread (403). Numbers here come from fetch sub-agents, so all are untested.

---

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §10](../RESEARCH.md#10-performance-edge-follow-up-sparsity-low-bit-mtp-ssd-moe)
