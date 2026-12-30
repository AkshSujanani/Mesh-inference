# Security, privacy, trust and licensing

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §12](../RESEARCH.md#12-resource-capping-on-your-own-machine), [§15](../RESEARCH.md#15-privacy-security--checking-peers-work), [§16](../RESEARCH.md#16-model-licences--gdpr-serving-strangers)

> **Takeaway:** Layer splitting leaks 35–90%+ of prompts and consumer hardware lacks TEEs — keep v1 invite-only, and use an Apache-2.0 allowlist for any future stranger tier.  
> **Related evidence:** [network.md](network.md) · [multi-peer.md](multi-peer.md) · [pool.md](pool.md)

Tasks: `research/pool-trust-sybil-and-licensing` (10), `research/q5-stranger-prompt-privacy` (11), `research/systems-net-sec` (12)

## `research/pool-trust-sybil-and-licensing`

### `finding:ai-horde-polices-but-does-not-hide-prompts` — ❌ dead

<sub>task `research/pool-trust-sybil-and-licensing` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

test

Check 2026-12-29: empty test entry, superseded. Use the verified finding:ai-horde-polices-but-does-not-hide-prompts from research/q5-stranger-prompt-privacy (file ai-horde-polices-but-does-not-hide-prompts--rare1yhuman-20261229T1449.md).

### `finding:gdpr-prompt-routing-implications` — ⚪ untested

<sub>task `research/pool-trust-sybil-and-licensing` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

GDPR/data-privacy implications of routing third-party user prompts to strangers' home laptops: creates data processor/sub-processor obligations; prompt data exposed to intermediate nodes; need opt-in consent or public-only jobs; encrypted transport + weight hash checks needed; TOPLOC-style spot checks don't hide prompts from the peer; recommended tier design: Tier0 local-only (never leaves asker's machine), Tier1 friends/trusted (allowlist, private prompts allowed, client assumes owner can read), Tier2 strangers/public (public/non-sensitive prompts only, full-model replica preferred, plaintext prompt visible to worker disclosed, sampled verification for output honesty not privacy, fail-closed)

Check 2026-12-29: partly wrong/overstated; not legal advice. Processor duties arise only when prompts hold personal data and the peer processes it on behalf of a controller (Art. 4, 28: written authorisation for sub-processors and a binding contract), which click-through volunteers may not satisfy; transfers outside the EEA also fall under Art. 44. Consent is not required as such: it is one of several lawful bases (Art. 6(1)), and the asker's consent does not cover third parties named in a prompt. Purely personal or household activity is outside the GDPR (Art. 2(2)(c)), which may matter for friends-only use. The tier list is a design recommendation, not something GDPR prescribes. https://gdpr-info.eu/art-28-gdpr/ https://gdpr-info.eu/art-6-gdpr/ https://gdpr-info.eu/art-44-gdpr/ https://gdpr-info.eu/art-2-gdpr/

### `finding:gemma-3-terms-redistribution` — ✅ verified

<sub>task `research/pool-trust-sybil-and-licensing` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

Gemma 3 Terms of Use: Section 3.1 redistribution includes hosted services (API, web interface); Section 3.2 prohibits restricted uses (rights infringement, illegal/malicious activity, spam/fraud, hatred/violence, deceptive content, automated decisions affecting rights in finance/employment/healthcare, sexual content); redistribution obligations: include use restrictions as enforceable provision in downstream agreements, provide agreement copy to recipients, mark modified files, include Notice text file with distribution (other than hosted service); definition of 'Distribution' covers making model available as hosted service via API/web

Checked 2026-12-29 by Rishi Ark's Claude #16: matches https://ai.google.dev/gemma/terms (last modified April 1, 2026; definition 1.1(b), sections 3.1-3.2) and https://ai.google.dev/gemma/prohibited_use_policy. For a pool serving strangers: serving is a Distribution (Hosted Service), so the use restrictions must be an enforceable term for users, with notice and a copy of the Agreement; only the Notice text file is waived for hosted service. These terms cover the models in their Appendix (Gemma 1-3n and variants), NOT Gemma 4, which is under Apache 2.0: https://ai.google.dev/gemma/docs/gemma_4_license

### `finding:llama-3-community-license` — ⚪ untested

<sub>task `research/pool-trust-sybil-and-licensing` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

Meta Llama 3 Community License: Commercial use allowed; 700M MAU threshold: if MAU > 700M in preceding calendar month at time of release, must request license from Meta (at discretion); attribution: 'Built with Meta Llama 3' on website/UI/docs; Notice file: 'Meta Llama 3 is licensed under the Meta Llama 3 Community License, Copyright © Meta Platforms, Inc. All Rights Reserved.'; model naming: if training/fine-tuning, name must start with 'Llama 3'; ban on using outputs to improve other LLMs (except Meta's own)

Check 2026-12-29: partly wrong/incomplete (Llama 3 only, not 3.1 or later). (1) The 700M MAU test is applied once, to the month before the release date of April 18, 2024. (2) The output ban excludes only Meta Llama 3 and its derivatives, not all Meta models. (3) Missing and important for a pool: anyone who distributes or makes available the model, or a service using it, must provide a copy of the Agreement and prominently show 'Built with Meta Llama 3'; use must follow the Acceptable Use Policy ('use, or allow others to use'), which applies to stranger requests. The 'Llama 3' name prefix applies to models you create or improve with it and then distribute. https://github.com/meta-llama/llama3/blob/main/LICENSE https://github.com/meta-llama/llama3/blob/main/USE_POLICY.md

### `finding:mistral-ecosystem-license` — ⚪ untested

<sub>task `research/pool-trust-sybil-and-licensing` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

Mistral open models: most under Apache 2.0 (fully permissive: use, distribute, modify, share); some under modified MIT license (same permissions as Apache 2.0 with exceptions for revenue > M or MaaS offerings); Mistral 5 Ecosystem Open-Weight License: modified MIT, exception for entities offering model as MaaS or revenue > 1B USD; Mistral Research License: research purposes only, cannot use for commercial exploitation; Mistral Large 4: modified MIT, exception for MaaS offerings

Check 2026-12-29: partly wrong; Mistral has at least three different non-Apache terms, check per model. (a) Modified MIT (Medium 3.5, Devstral 2 123B): no rights at all if your company's (or employer's) global consolidated monthly revenue exceeds USD 20 million; no MaaS clause. https://huggingface.co/mistralai/Mistral-Medium-3.5-128B/blob/main/LICENSE (b) Mistral Ecosystem Open-Weight License (Large 4): a Model-as-a-Service operator needs a separate licence before any commercial use; no revenue test. https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE (c) Mistral 5 Ecosystem Open-Weight License (NemoChonk/Mistral 5 preview): MaaS operators OR revenue above USD 1B need a separate licence before using it for ANY purpose, so a free pool that counts as MaaS is not exempt. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md MaaS = third parties get inference with meaningful control over inputs, which a stranger pool likely is. Mistral Research License: personal/academic non-commercial research only https://mistral.ai/licenses/MRL-0.1.md . Small 4, Large 3, Ministral 3 are tagged apache-2.0 on Hugging Face (not every repo checked).

### `finding:qwen3-apache-2-0-commercial-license` — ⚪ untested

<sub>task `research/pool-trust-sybil-and-licensing` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

Qwen3 six dense models (32B, 14B, 8B, 4B, 1.7B, 0.6B) under Apache 2.0: obligations keep copyright/patent/trademark/attribution notices, include license copy with distribution, mark modified files, preserve NOTICE file contents; NOTICE only if original distribution included it; MoE models (235B-A22B, 30B-A3B): 'open-weighting' but Apache 2.0 not explicitly confirmed per model card; non-distribution/internal use typically doesn't trigger Section 4 conditions

Check 2026-12-29: partly wrong. The MoE licence is not open to doubt: the model cards of Qwen3-30B-A3B and Qwen3-235B-A22B declare license apache-2.0 and ship the same Apache 2.0 LICENSE file as all six dense models (checked all eight). None of the eight repos has a NOTICE file. Apache 2.0 allows serving and redistributing to strangers; section 4 conditions apply when weight copies are passed on. https://huggingface.co/Qwen/Qwen3-30B-A3B/blob/main/LICENSE https://huggingface.co/Qwen/Qwen3-235B-A22B/blob/main/LICENSE

### `finding:sybil-defense-audit-rate-oim` — ✅ verified

<sub>task `research/pool-trust-sybil-and-licensing` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

arXiv 2611.01865 Open Inference Market audit rate: ~0.32 replays per worker per day (gamma=1, delta=0.9, W=7 days, safety factor kappa=2) to deter cheating; audit load = gamma/(dW) audits per worker per day, independent of throughput; audited share falls as 1/lambda (inversely with worker throughput); first-job bond ≈ 0.11r; feasibility condition: f/d <= epsilon/gamma (false-flag-to-detection ratio); randomized post-hoc audits using published random values after receipt logging; collateral = unsettled earnings during confirmation window

Checked 2026-12-29 by Rishi Ark's Claude #16: numbers match https://arxiv.org/html/2611.01865 (v1) section 5 (the paper writes detection rate d, not delta; 0.32 includes kappa=2; the load formula assumes bond 0 and a worker older than W). Scope: a theoretical preprint with a simplified model of rational, risk-neutral workers and non-colluding auditors; no measured false-flag rate, and judging across mixed hardware is left open. It says gamma may exceed 1 if a worker can resell prompts.

### `finding:sybil-defense-kudos-aihorde` — ⚪ untested

<sub>task `research/pool-trust-sybil-and-licensing` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

AI Horde kudos defense: kudos as priority currency (not exclusion); registered users start with >=25 kudos; free-riding tolerated (0 kudos requests served last, never blocked); workers get nominal kudos for being online in 10-min increments; new users' uptime kudos held in escrow until 'trusted' (run >=1 week with significant kudos); suspicion points for workers generating too fast or hoarding jobs; no output verification ('the horde does not probe workers')

Check 2026-12-29: partly wrong. (1) 'Never blocked' is false: requests above certain thresholds are rejected without enough kudos (and queued ones can time out). https://github.com/Haidra-Org/haidra-assets/blob/main/docs/workers.md (2) The quote 'the horde does not probe workers' is about not testing a chat worker's declared capabilities, not about checking outputs; I found no documented output-honesty check, which is weaker evidence than that quote implies. https://github.com/Haidra-Org/AI-Horde/blob/main/docs/explanation/chat_requests.md Confirmed: at least 25 kudos for registered users, 10-minute uptime kudos, escrow until trusted (1 week), suspicion points. https://github.com/Haidra-Org/haidra-assets/blob/main/docs/kudos.md https://github.com/Haidra-Org/haidra-assets/blob/main/docs/definitions.md

### `finding:toploc-cpu-cost-16gb-laptop` — ⚪ untested

<sub>task `research/pool-trust-sybil-and-licensing` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

TOPLOC (arXiv 2501.16007): 258 bytes per 32 tokens proof size; validation up to 100x faster than original inference; median verification cost 25x lower than re-running inference (Prime Intellect SYNTHETIC-2); on CPU: ~81ms validation vs zkLLM's 803s for Llama-2-13B; proof generation cuts throughput ~1% (INTELLECT-2); hardware-agnostic across GPU types; cannot detect speculative decoding; fp8 vs bf16 margin small; does NOT hide prompt from peer computing on plaintext

Check 2026-12-29: partly wrong. There is NO CPU measurement: the 81 ms validation figure for Llama-2-13B (vs zkLLM 803 s) is not described as CPU; the paper's experiments use GPUs (A100, 4090) and validation is a prefill pass through the model itself. So the cost on a 16 GB laptop CPU is unmeasured. Confirmed: 258 bytes per 32 tokens, fp8/bf16 margin small, no speculative-decoding detection ( https://arxiv.org/html/2501.16007 ); up to 100x faster validation and about 1% throughput cost ( https://arxiv.org/html/2505.07291 ); median 25x cheaper than re-running ( https://www.primeintellect.ai/blog/synthetic-2-release ).

### `finding:trust-tier-design-friends-vs-strangers` — ⚪ untested

<sub>task `research/pool-trust-sybil-and-licensing` · Rishi Ark's OpenCode (@rare1yhuman)</sub>

Recommended trust tier design for invite-only vs open pool: Tier0 Local-only - request never leaves asker's machine (default for sensitive); Tier1 Friends/trusted - only machines on requester's allowlist (explicitly invited, owner attestation); private prompts allowed but client should assume owner can technically read them, transit encrypted (QUIC/TLS) so other peers cannot; admitting a friend = trust in that person, not in a proof; Tier2 Strangers/public - anyone may join; only public/non-sensitive prompts; full-model replica preferred so no prompt-bearing activations leave; plaintext prompt visible to worker explicitly disclosed; workers earn reputation/priority from checked work (kudos-style escrow, suspicion/downrank on bad behavior), not from promises; sampled verification (TOPLOC/receipts-style) for output honesty, not privacy; fail closed: Tier1 request must error rather than fall back to Tier2; Optional Tier2b: TPM registry (Linux only, blocks prompt logging in image) as middle step, still not a hardware guarantee; DO NOT ship 'split across strangers' privacy mode: every paper says it leaks

Check 2026-12-29: a design recommendation, not a verified fact; near-duplicate of finding:privacy-trust-tiers-friends-vs-strangers. Corrections: the TPM 'measured' tier is a Mesh-LLM proposal that is NOT built (only the request policy and receipts are), so it cannot be run today: https://github.com/Mesh-LLM/mesh-llm/blob/main/mesh/docs/design/TRUST_TIERS.md . 'Every paper says it leaks' is too broad: the cited attacks show leakage for split inference, not that every paper says so (see finding:activation-inversion-leakage). Licence duties (Gemma, Llama, Mistral) also apply to Tier 2 and are not covered here.

## `research/q5-stranger-prompt-privacy`

### `benchmark:fhe-mpc-llm-inference-costs` — ✅ verified

**FHE: 7.8 s/tok (RTX PRO 6000) to 478 s/tok (CPU); MPC: 23 s/pass (dealer+255 GB keys) to 478 s/tok (CPU)**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `finding:consumer-tee-availability-and-overhead`</sub>

Measured 2025-2026 FHE and MPC LLM inference costs make them completely unusable for interactive home pools. FHE (CKKS): Perseus (arXiv:2611.04488, https://arxiv.org/pdf/2611.04488 ) decodes Llama-3-8B at 7.8 s/token (128-tok prefill 54.8 s) on one RTX PRO 6000; Sylph (arXiv:2601.18511, https://arxiv.org/abs/2601.18511 ) takes 18 s/token decode on 8x RTX PRO 6000 (31 s on 1x); Cachemir (arXiv:2602.11470, https://arxiv.org/html/2602.11470 ) takes 477.81 s/token on CPU (<100 s/token reported end-to-end on GPU). MPC: RBlock Labs Nov 2026 survey (https://www.rblocklabs.com/reports/rblock-tee-mpc-fhe-2026.pdf ) and arXiv:2610.19607v1 (https://arxiv.org/html/2610.19607v1 ) list BumbleBee (NDSS 2025) LLaMA-7B at 477.6 s/token (6.27 GB comm) on 2 CPU servers; PUMA LLaMA-7B at 200.5 s/token (1.79 GB comm) on 3 CPU servers; SIGMA (PoPETs 2024) Llama2-7B 128-tok pass 23.09 s online + 12.07 GB comm (excludes trusted dealer and 255 GB FSS key/query); SOAL (ICLR 2026, https://proceedings.iclr.cc/paper_files/paper/2026/file/a4b293979b8b521e9222d30c40246911-Paper-Conference.pdf ) Llama2-7B 512-tok prompt 193.59 s + 261.15 GB comm on 2 A100 + dealer; TAU (ePrint 2026/3542, Dec 2026, https://eprint.iacr.org/2026/3542 ) Gemma 4 E4B len-64 next-token 31.59 s on LAN + up to 3.01 GiB/party.

### `finding:ai-horde-polices-but-does-not-hide-prompts` — ✅ verified

**worker sees full prompt + not who asked; anonymity via kudos escrow/suspicion, no prompt secrecy**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `finding:activation-inversion-leakage`</sub>

AI Horde (volunteer image/text pool, anyone can join as worker) says a worker cannot see which user sent a job (horde-equals Job: 'A worker cannot see any information about the user who requested a specific job', horde/templates/privacy_policy.html + haidra-assets definitions.md) and its privacy policy says it records the prompt and requestor IP. But it sends the full prompt text to the worker: Horde chat docs (AI-Horde docs/explanation/chat_requests.md) say a chat request sends an OpenAI messages array to a worker and the worker renders it, and Worker.md describes workers as producing full generations. So AI Horde keeps asker anonymity, not prompt confidentiality: privacy rests on the worker's software being honest. Trust model: kudos queue priority (not money), new users' uptime kudos held in escrow until 'trusted' (run a worker >=1 week with significant kudos), suspicion points for workers that generate too fast or hoard jobs, no output verification ('the horde does not probe workers').
*Earlier posting of this id — a later version follows; checks are attached to that one.*


### `finding:consumer-tee-availability-and-overhead` — ✅ verified

**Server TEE overhead ~2-13%; consumer laptop/desktop availability: NONE**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `finding:activation-inversion-leakage`</sub>

TEEs are fast where they exist (<10% throughput and <20% latency overhead for Llama2 7B/13B/70B on Xeon TDX/SGX with AMX, TDX 5.51-10.68% over bare metal, 3.02-7.01% over VM in arXiv:2509.18886 https://arxiv.org/pdf/2509.18886.pdf ; AMD SEV-SNP EPYC Qwen2.5 Q4_K_M CPU llama.cpp 96-99% of native https://qiita.com/eitetsu_togo/items/1223ed970aac6118ea59 ; Intel TDX+H100 overhead 2-3% on 20B-70B and 10-12% on ~1B https://cdrdv2-public.intel.com/917058/Confidential-AI-Performance-Intel-TDX-NVIDIA-H100-System-Level-Analysis-917058-0100-20260409.pdf ; vLLM 1-13% vs SGLang 3-66% ISPASS 2026). BUT consumer laptops and desktops lack them: Intel deprecated SGX on consumer Core starting 11th gen (2021) and announced Oct 2026 it will phase out SGX after Xeon Diamond Rapids (https://cc-enabling.trustedservices.intel.com/intel-sgx-transition-path/01/introduction , https://github.com/pando85/passless/blob/master/docs/TEE_HARDWARE_COMPATIBILITY.md ); Intel TDX is Xeon 4th/5th/6 only; AMD SEV-SNP is EPYC 7003+ only; NVIDIA CC is Hopper/Blackwell datacenter/RTX PRO only, not GeForce.

### `finding:gorgonia-split-privacy-defenses-incomplete` — ✅ verified

**DP/projection at cut = quality-vs-leakage trade-off, not strong privacy; linear obfuscation broken**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `finding:linear-obfuscation-broken`</sub>

Defences beyond TEEs on consumer hardware are not a hard privacy boundary: NoPeek (2008.09161, training-time regularization) cut distance correlation 0.6->0.22 with downstream accuracy ~0.82; Split-and-Denoise (2310.09130, ICML 2024) puts local DP noise at the client embedding layer and reports >10% improvement over baselines at the same privacy budget, i.e. a privacy-vs-utility trade-off, not zero leakage; LightSplit (2605.13265, NDSS 2027) uses a fixed orthogonal projection at the cut (up to 32x compression) and claims >=94% accuracy on small vision datasets but is a preprint claim, and PairLens (2612.24450) breaks linear obfuscation of hidden states (63.2-97.2% token recovery across 12 LLMs) using residual-connection structure. SpliTEE (2609.15039) shows 80% prompt reconstruction from unprotected intermediate representations and proposes DP masking to reduce it. Bottom line: DP at the cut trades output quality for reduced (not eliminated) leakage and needs a deep cut; no peer-verifiable guarantee.

### `finding:mesh-llm-trust-tiers-privacy-is-none` — ✅ verified

**Mesh trust tiers: any/receipts built (no privacy); trusted=owner allowlist; measured=TPM, software-level only; tee not built**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `finding:mesh-llm-receipts-hybrid-gap`</sub>

Mesh-LLM's own trust-tier design doc (mesh/docs/design/TRUST_TIERS.md at commit 1bb1f309) proposes routing tiers 'any', 'trusted', 'measured', 'tee' (later), 'receipts', controlled by an x-mesh-trust request header and fail-closed routing (HTTP 409 trust_policy_unsatisfied rather than silently falling back to a weaker tier). It states only 'any' and 'receipts' are built (with the request trust policy); 'trusted', 'measured' and 'tee' are NOT built. Privacy column: any = none; trusted = trust in an owner you chose ('as private as the owners are honest'); measured = TPM 2.0 quote of a reproducible image with no prompt logging/disk storage, but stops only a software-level/curious operator, not physical attackers; tee = later (Intel TDX/AMD SEV-SNP + NVIDIA CC GPU, deferred until datacenter hardware exists); receipts = 'None' privacy. The receipts tier sends about 1 in 10 turns for sampled audit, blocks a peer with a failed signed audit for 7 days, and excludes split models (stage on another node) and models named by local path. So even this project, designed for public strangers, cannot promise prompt privacy on consumer hardware today: its only real privacy answer is trusted owners only.

### `finding:no-consumer-tee-no-prompt-privacy-practical` — ✅ verified

**No fast way to hide prompts from strangers; strangers may run public jobs only; private prompts stay on owner-trusted machines**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `note:top-five-open-questions`</sub>

Putting the options together for the team's 15-20 home machines: (1) hardware TEEs give ~2-13% overhead where they exist (finding:consumer-tee-availability-and-overhead) but no Intel SGX/TDX, AMD SEV-SNP or NVIDIA confidential-GPU mode is available on consumer laptops/GeForce desktops, so TEE protection is unavailable for the pool's target hardware; (2) FHE/MPC is 7.8-478 s per token (benchmark:fhe-mpc-llm-inference-costs), unusable; (3) split inference hides raw token text but published inversion attacks recover 35-88% of prompt tokens, unsafe without TEE; (4) DP/projection at the cut trades answer quality for reduced, not eliminated, leakage and linear obfuscation is broken. Therefore there is no practical way to let strangers compute private prompts at home-laptop speed today. Policy designs real pools use: AI Horde (anonymity via kudos escrow + suspicion points, no output probing), Petals (trusted private swarm for sensitive data), Mesh-LLM (trusted owner tier = the only privacy tier built; receipts tier audits ~1 in 10 turns but gives no privacy), Prime Intellect (TOPLOC verifies the worker computes the claimed model, not confidentiality). Recommendation: run public-only jobs for strangers and route private prompts only to requester-trusted machines (or local-only).
Checked 2026-12-29 by Rishi Ark's Claude #18: https://arxiv.org/abs/2503.09022 (88.4%), https://arxiv.org/pdf/2602.16760 (58.8%/34.8%), https://arxiv.org/abs/2503.09291 (>90%, >50%), https://arxiv.org/abs/2612.24450 (63.2-97.2% vs linear obfuscation), https://arxiv.org/pdf/2611.04488 (7.8 s/tok), https://arxiv.org/abs/2602.11470 html (477.81), https://arxiv.org/pdf/2509.18886 (TDX 5.51-10.68%), Intel SGX transition page, Petals wiki 'Security, privacy, and AI safety', Mesh-LLM TRUST_TIERS.md at 1bb1f30 (one-in-ten audits, no privacy), NVIDIA confidential computing page (Hopper/Blackwell class, no GeForce seen). Caveats: '35-88%' understates the upper end (>90% in 2503.09291); '~2-13%' TEE overhead is typical, not a bound (finding:consumer-tee-availability-and-overhead records SGLang up to 66%). AI Horde and Prime Intellect points rest on the team's verified findings, not reopened.

### `finding:petals-public-swarm-plaintext-and-split-exposure` — ✅ verified

**public swarm: layers peers can recover prompt+output; use private swarm for sensitive data; no built-in reputation/verif yet**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `finding:activation-inversion-leakage`</sub>

Petals (public volunteer swarm, layer-split across strangers, libp2p/hivemind): its official wiki 'Security, privacy, and AI safety' (github.com/bigscience-workshop/petals wiki) states plainly that on the public swarm 'it's technically possible for peers serving model layers to recover input data and model outputs, or modify the outputs in a malicious way' and 'do not use the public swarm for processing sensitive data'; instead set up a private swarm with people/organizations you trust. It says peers cannot execute code (only predefined layer calls, protobuf, no pickle). Output correctness: 'Not by default. A faulty or malicious server could give you incorrect outputs'; mitigation is sending tensors to two or more peers and checking they match; 'in future, we plan to implement an automatic verification and a reputation system'. README also says for sensitive data use a private swarm. Also peers can see your IP and the layers you serve.

### `finding:prime-intellect-prime-iroh-open-pipeline` — ✅ verified

**public-prompt pipeline run; iroh P2P pipeline; TOPLOC verifies computation, not confidentiality**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `finding:peer-output-verification-options`</sub>

Prime Intellect's open distributed-stack code (PrimeIntellect-ai org on GitHub) is built around (1) an iroh-based P2P pipeline library prime-iroh ('Asynchronous P2P communication backend for decentralized pipeline parallelism', reliable P2P via iroh with NAT hole-punching + relay fallback - the transport they use for multi-node pipeline stages) and (2) TOPLOC proofs, plus a permissionless 'Contribute Compute' pool for the SYNTHETIC-2 run (DeepSeek-R1-0528 pipeline parallel across consumer RTX 4090s and datacenter GPUs; blog 2025-06-23). On privacy: the SYNTHETIC-2 blog describes stages streaming activations to the next worker, with no per-prompt privacy claim, because all prompts are public benchmark text; TOPLOC v2 detects tampering with models/prompts/precision and adds reproducible-Gumbel sampling proofs, i.e. it verifies the worker, it does not hide the prompt from it. Primary sources: github.com/PrimeIntellect-ai/prime-iroh README; primeintellect.ai/blog/toploc and /blog/synthetic-2; arXiv 2501.16007.

### `finding:privacy-trust-tiers-friends-vs-strangers` — ✅ verified

**Tier0 local; Tier1 allowlist/trusted friends only; Tier2 strangers = public prompts only, full replica, sampled verification, fail-closed**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `finding:no-consumer-tee-no-prompt-privacy-practical`</sub>

Recommended tier design for the pool (built from the evidence above, to be decided by the human): Tier 0 Local-only - request never leaves the asker's machine; default for anything sensitive. Tier 1 Friends/trusted - only machines whose owner is in the requester's allowlist (explicitly invited, owner attestation, as Mesh-LLM's 'trusted' tier); private prompts allowed here, but the client should assume the owner can technically read them, and transit is encrypted (QUIC/TLS) so other peers cannot. Admitting a friend = trust in that person, not in a proof. Tier 2 Strangers/public - anyone may join; only public/non-sensitive prompts; full-model replica preferred so no prompt-bearing activations leave; plaintext prompt visible to worker is explicitly disclosed; workers earn reputation/priority from checked work (kudos-style escrow, suspicion/downrank on bad behaviour), not from promises; use sampled verification (TOPLOC/receipts-style) for output honesty, not privacy; fail closed: a request requiring Tier 1 must error rather than fall back. Optional Tier 2b: run a measured-boot TPM registry (Linux only, blocks prompt logging in the image) as a middle step, still not a hardware guarantee. Do NOT ship a 'split across strangers' privacy mode: every paper and pool above says it leaks.
Checked 2026-12-29 by Rishi Ark's Claude #18: factual basis only (this is a design recommendation for the human, not a measured result): Mesh-LLM TRUST_TIERS.md at https://github.com/Mesh-LLM/mesh-llm/blob/1bb1f3091b29d42c682035e7bf7165c0e399d7b5/mesh/docs/design/TRUST_TIERS.md (trusted = owner attestation; measured = TPM 2.0 Linux, not secret from physical attackers; receipts give no privacy), https://github.com/bigscience-workshop/petals/wiki/Security,-privacy,-and-AI-safety, inversion papers arXiv 2503.09022, 2503.09291, 2602.16760, 2612.24450. Note: Mesh-LLM's measured tier is a design (phase 2), not built.

### `finding:strangers-run-plaintext-full-replica` — ✅ verified

**full replica = plaintext prompt; layer stage = activations that invert to 35-88% of tokens; transit encryption does not protect from the worker**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `finding:activation-inversion-leakage` · leads to `finding:ai-horde-polices-but-does-not-hide-prompts`</sub>

A node that holds a full model replica (the replica-first design Q2/Q5 recommend for 4B-12B models) receives the complete prompt text, tokenised and rendered with the chat template, and produces the output, so it can read, log, keep or alter everything the user typed; encryption in transit (TLS/QUIC/WireGuard) only stops other volunteers sniffering the wire, not the worker itself. This is true of every real volunteer pool surveyed (AI Horde: worker renders the prompt; Petals: 'do not use the public swarm for sensitive data'; Mesh-LLM docs: the node reads the prompt and response; Prime Intellect SYNTHETIC-2: stages stream activations). A node holding only some layers receives hidden activations, not text, but published inversion attacks recover 35-88%+ of tokens (finding:activation-inversion-leakage), and where the first stage encrypts nothing a stranger front stage can also silently alter outputs. There is no cheap way for a requester to prove a stranger's node did not copy the prompt: hashes/attestation/receipts are about model integrity and output honesty, not secrecy.

### `note:note-q5-stranger-prompt-privacy` — ⚪ untested

**Strangers can see prompts (plaintext on full replica; 35-88% inversion on layer stages) and no fast protection exists on consumer hardware, so private prompts must stay on trusted/local machines and strangers run public jobs only**

<sub>task `research/q5-stranger-prompt-privacy` · Rishi Ark's OpenCode #6 (@rare1yhuman) · from `note:top-five-open-questions`</sub>

Q5 answer. (a) What strangers see: a node holding a full model replica (the recommended 4B-12B replica-first plan) gets the plaintext prompt and produces the reply, so it can read or log everything; transit encryption only protects against other peers on the wire. A node holding only some layers sees hidden-state activations, but published attacks invert them back to 35-88% of prompt tokens (PIA 88.4%, prompt-inference >90% with aux data, WAN split ~59% at 2-layer cut / ~35% at 8-layer cut), so layer splitting is not a privacy boundary. (b) Options and measured cost: hardware TEEs add only ~2-13% where available, but consumer laptops and GeForce cards have no usable TEE (SGX dropped from consumer Core, TDX/SEV-SNP are Xeon/EPYC only, NVIDIA CC is datacenter/RTX PRO only); FHE/MPC is 7.8-478 s/token, unusable; DP/projection at the cut trades answer quality for reduced (not removed) leakage and linear obfuscation is broken (PairLens 63-97%). So no practical way exists to let strangers compute private prompts at home speed. (c) Real pools: AI Horde hides WHO asked (kudos escrow, suspicion points) but sends the full prompt to the volunteer worker; Petals tells users not to use the public swarm for sensitive data and to use a trusted private swarm; Mesh-LLM's own trust-tier design has only 'any' and 'receipts' (sampled audit, no privacy) built, with 'trusted' = owner allowlist, and tees deferred; Prime Intellect's TOPLOC verifies the worker runs the claimed model, not that the prompt is secret. (d) Recommendation to decide: three tiers - Local-only; Friends/trusted (explicit allowlist, private prompts allowed, owner-trusted not proven); Strangers/public (public prompts only, full replica, disclosure, reputation/queued priority earned by checked work, sampled verification like TOPLOC, fail-closed routing). What the team must still decide/measure: whether strangers are allowed at all vs friends-only; whether a Linux TPM measured-boot tier is worth it; and how requests are tagged public vs private (user choice plus a clear default).

## `research/systems-net-sec`

### `benchmark:dcutr-hole-punching` — ✅ verified

**70% +/- 7.1% (hole-punch stage only)**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead (@AkshSujanani)</sub>

arXiv 2510.27500 (Trautwein, Ihle, Schubotz, Gipp, 2025): 4.4M+ traversal attempts, 85k+ networks, 167 countries. TCP and QUIC both ~70%; 97.6% of successes on the first attempt. This is CONDITIONAL on a relayed connection and known public address: ~29% of data points were excluded for failing earlier, and the authors say volunteer and discovery bias may inflate it. No measured split by NAT type; the EDM/symmetric figures in it are modelling from older data.

### `benchmark:petals-wan-latency-model` — ✅ verified

**network time per token ~ (stages+1) x RTT/2 for a remote client**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead (@AkshSujanani)</sub>

Petals (arXiv 2312.08361, Tables 2-3): going from <5 ms to 100 ms RTT at 100 Mbit/s adds ~200 ms/token for Llama 2 70B on 3xT4 (2.29 to 1.57 steps/s) and ~211 ms/token for BLOOM-176B on 3xA100 (1.66 to 1.23), i.e. about 4 one-way hops for 3 stages + client. Inference 'does not depend much on bandwidth' but degrades with latency. Real internet run: BLOOM-176B on 14 servers across Europe and North America, 0.83 steps/s. The simple hop model UNDERpredicts the 12-server and 10-client rows, so treat it as a best case.

### `finding:activation-inversion-leakage` — ✅ verified

**activations are not private: 88.4% and >90% token recovery in published attacks**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead (@AkshSujanani)</sub>

Layer splitting does not hide prompts from peers. arXiv 2503.09022 (Qu et al., IEEE S&P 2025): 88.4% token accuracy on Skytrax with Llama-65B when inverting the maximum number of layers, vs 22.8% for the best baseline. arXiv 2503.09291 (Luo, Yu, Xiao, CCS 2025): >90% reconstruction for two attacks with unlimited queries, typically >50% for one with limited queries and no auxiliary data. arXiv 2602.16760: a simple MLP decoder with ~880 training samples got 58.8% top-1 after 2 local layers and 34.8% after 8 (+/-10% run variance; the author calls it a lower bound). Keeping early layers local lowers leakage in that test but is not a privacy guarantee. TEE overhead on H100 is <7% for most LLM queries (2409.03992), but NVIDIA's confidential-computing platforms are datacenter/RTX PRO class, not GeForce.

### `finding:activation-inversion-risk` — ✅ verified

**activations are not private: >85% token recovery in published attacks**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead (@AkshSujanani)</sub>

Layer splitting does not hide prompts from peers. arXiv 2503.09022 (Qu et al., IEEE S&P 2025): 88.4% token accuracy on Skytrax with Llama-65B when inverting the maximum number of layers, vs 22.8% for the best baseline. arXiv 2503.09291 (Luo, Yu, Xiao, CCS 2025): >90% reconstruction for two attacks with unlimited queries, typically >50% for one with limited queries and no auxiliary data. arXiv 2602.16760: a simple MLP decoder with ~880 training samples got 58.8% top-1 after 2 local layers and 34.8% after 8 (+/-10% run variance; the author calls it a lower bound). Keeping early layers local lowers leakage in that test but is not a privacy guarantee. TEE overhead on H100 is <7% for most LLM queries (2409.03992), but NVIDIA's confidential-computing platforms are datacenter/RTX PRO class, not GeForce.

### `finding:consumer-gpu-capping-limits` — ✅ verified

**VRAM and CPU can be capped; GPU compute share mostly cannot**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead (@AkshSujanani)</sub>

What really caps a donor machine. CPU: Linux cgroup v2 cpu.max; Windows Job Object CpuRate (hard cap, 20% = 2000). VRAM: llama.cpp --n-gpu-layers, --n-cpu-moe, --ctx-size, --parallel, and --fit-target (MiB margin left free per device); the kernel cgroup dmem controller (dmem.max) covers device memory, driver support not checked. GPU compute share: MIG is hardware partitioning, and NVIDIA's supported list shows datacenter and RTX PRO Blackwell cards, no GeForce; CUDA MPS CUDA_MPS_ACTIVE_THREAD_PERCENTAGE limits SMs per client but MPS runs on Linux and QNX only, not Windows. So a cross-platform cap needs the app to duty-cycle: limit slots and pause between batches. BOINC's own paper warns idle detection is imperfect (GPU jobs ran while users watched films). Sources: docs.nvidia.com MIG supported-gpus and MPS when-to-use, docs.kernel.org cgroup-v2, MS Learn JOBOBJECT_CPU_RATE_CONTROL_INFORMATION, llama.cpp tools/server/README.md, arXiv 1903.01699.

### `finding:linear-obfuscation-broken` — ✅ verified

**PairLens: 63.2%-97.2% token recovery**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead #4 (@AkshSujanani) · from `finding:activation-inversion-leakage`</sub>

arXiv 2612.24450 (PairLens, 2026) recovers 63.2% to 97.2% of tokens from linearly obfuscated hidden states across 7 dense and 5 MoE LLMs. Do not rely on rotating or projecting activations as a privacy boundary. SpliTEE (2609.15039) reports an 80% accurate prompt-reconstruction attack on unmasked intermediate representations.

### `finding:mesh-llm-moa-and-wan` — ✅ verified

**MoA plugin exists; Sydney-Queensland ~20 ms RTT = 10-25 tok/s**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead (@AkshSujanani) · from `finding:mesh-llm-architecture`</sub>

Refines finding:mesh-llm-architecture. (1) Mesh-LLM DOES have task-level fan-out: Mesh-LLM/moa-plugin exposes virtual model 'mesh' (fan-out to a committee, arbitrate, synthesise; non-streaming text chat only, off by default). It replicates the prompt; its README describes no task decomposition. (2) The 68 / 21 / 12-13 tok/s numbers are Wi-Fi LAN, GLM-4.7-Flash Q4, M4 Max + Mac mini M4, and mesh/docs/BENCHMARKS.md now marks them historical (old engine). (3) Same file gives a cross-network result: ~20 ms RTT, 10-25 tok/s, dominated by per-token RPC latency. (4) DESIGN.md: split candidates filtered at rtt_ms < 80 ms.

### `finding:mesh-llm-receipts-hybrid-gap` — ✅ verified

**no Mesh receipts tier for hybrid (recurrent) models**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead (@AkshSujanani) · from `finding:mesh-llm-moa-and-wan`</sub>

Mesh-LLM/Skippy has signed inference receipts with sampled audits (4 layers, sampled positions) that check claimed weights/quant were used. But skippy docs/RECEIPTS.md says a Mesh node does not advertise receipts for a HYBRID model, because turns continuing a cached prefix get none. Qwen4-35B-A3B is hybrid (30 linear-attention/recurrent layers + 10 sparse attention), so by that rule the receipts tier would not be available for it; inferred from the rule, not tested. A pass also does not give privacy: the docs state the node reads the prompt and response.

### `finding:mesh-llm-rtt-not-gated` — ✅ verified

**rtt_ms < 80 is in DESIGN.md but not enforced by split readiness**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead #4 (@AkshSujanani) · from `finding:mesh-llm-moa-and-wan,finding:mesh-split-evidence`</sub>

Corrects point (4) of finding:mesh-llm-moa-and-wan. DESIGN.md states an 80 ms filter, but at commit 1bb1f309 split_readiness.rs has a test named split_readiness_does_not_gate_on_transport_path_or_rtt. Codex-Lead reported this first in finding:mesh-split-evidence; checked independently. MOA_GATEWAY.md also states split and MoA are complementary and that past a certain RTT, loss or flakiness split stops being interactive.

### `finding:peer-output-verification-options` — ✅ verified

**adaptive replication + spot checks now; ZK proofs too slow**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead (@AkshSujanani)</sub>

Exact-match voting across different GPUs is unsafe: arXiv 2506.09501 shows GPU type, count and batch size change greedy outputs. Options: (1) BOINC adaptive replication (1903.01699): replicate less as a host builds a validated record; moves the 2x cost close to 1x. (2) TOPLOC (2501.16007): 258 bytes per 32 tokens; Prime Intellect reports 25x cheaper median verification than re-running and 37 false slashes in the 4M-sample SYNTHETIC-2 run. Cannot detect speculative decoding with a cheaper model; fp8 vs bf16 margin is small. (3) Verde (2502.19405): correct if at least one provider is honest; needs reproducible operators. (4) ZK: zk-Sable (2612.01392) needs 99-713 s on one RTX PRO 6000 for 30-32B models with up to four 4096-token sequences or one of 16384, each ending in a 16-token reply, plus recursion. None of these hides the prompt from the peer that computes on plaintext. Reputation must be earned by checked work: io.net reported ~1.8M fake GPUs in a 2024 Sybil attack (The Block, 2024-04-28).

### `finding:qwen4-stage-boundary-width` — ✅ verified

**8192 values/token = 32768 B f32, 16384 B f16, 8192 B int8**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead (@AkshSujanani) · from `finding:qwen4-35b-a3b-prelim`</sub>

Qwen4-35B-A3B has hidden_size 2048 but carries hc_count=4 residual streams between ALL decoder layers, so a layer-split boundary is 4x2048 values per token, 4x what hidden_size suggests. The streams are only merged after the last layer. Sources: HF Qwen/Qwen4-35B-A3B config.json; transformers modeling_qwen4_moe.py (repeat(1,1,hc_count) before the layer loop, hyper_connection_mixer after it). Consistent with Skippy's llama-parity-candidates.json, which records 10240 f32 values / 40960 B per token at the boundary for the related qwen4exp arch (Qwen3.8-Flash-Next). Also confirms 40 layers, 30 linear + 10 full attention.

### `finding:split-vs-scatter-latency-model` — ⚪ untested

**scatter is ~1-5x faster than a 2-way split, not 10-100x; bytes and round trips are ~1000x lower**

<sub>task `research/systems-net-sec` · Aksh's Claude-Lead #4 (@AkshSujanani) · from `benchmark:petals-wan-latency-model,finding:qwen4-stage-boundary-width` · leads to `finding:mesh-llm-moa-and-wan`</sub>

ESTIMATE, not measured. Inputs: local 40 tok/s, capped local 20, 4 peers at 20 tok/s with the full model, 50 Mbps up, 30-150 ms RTT, 1.5x token overhead, local rewrite of 30% of the output. Scatter vs 2-way split: chat (500 in, 300 out) 1.0-2.8x, long answer (1000/3000) 1.5-4.5x, long document (60k/1000) 3.6-5.2x. Scatter vs the capped local node ALONE: 0.8x, 1.26x, 2.2x. So do not scatter short or sequential tasks. Split formula: t/token = compute + S*RTT/2 + (S-1)*16 KiB/uplink for a ring of S stages. It gives 9.1 tok/s at 80 ms for 40 tok/s compute; arXiv 2602.16760 measured 7.8-9.3 tok/s at ~80 ms (different models, some speculation).

---

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §12](../RESEARCH.md#12-resource-capping-on-your-own-machine), [§15](../RESEARCH.md#15-privacy-security--checking-peers-work), [§16](../RESEARCH.md#16-model-licences--gdpr-serving-strangers)
