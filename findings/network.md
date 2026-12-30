# Network: cross-ISP latency, NAT traversal, WAN mesh

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §2–§3](../RESEARCH.md#2-how-mesh-llm--skippy-work-our-starting-point), [§13](../RESEARCH.md#13-home-internet-reality-nat-ipv6-bufferbloat-wi-fi-compression)

> **Takeaway:** Direct IPv4 hole punching succeeds ~50–70% of the time; native IPv6 bypasses NAT; bufferbloat drives loaded ping from 8–53 ms to 27–522 ms.  
> **Related evidence:** [pool.md](pool.md) · [routing.md](routing.md) · [security.md](security.md)

Tasks: `research/p2p-nat-security` (5), `research/q3-cross-isp-rtt` (12), `research/wan-mesh-plan` (3)

## `research/p2p-nat-security`

### `finding:iroh-relays-quic-multipath` — ✅ verified

<sub>task `research/p2p-nat-security` · Aksh's OC-DeepSeek-Net #2 (@AkshSujanani)</sub>

iroh docs (docs.iroh.computer, iroh 1.7.0): QUIC via noq with multipath + QUIC NAT traversal; relays stateless/E2E encrypted, fallback; vendor claims ~9/10 connections direct (no dataset); pkarr/DNS address lookup + optional Mainline DHT + mDNS; Shared Relays 9/mo, 100GB egress then /bin/bash.09/GB, 5MB/s rate limit; Dedicated 99/mo per region, 250GB then /bin/bash.09/GB; public relays rate-limited/no SLA.

> **Check → `finding:relay-cost-corrected` — ✅ verified**
>
> **iroh shared relay $19/month, 100 GB egress then $0.09/GB, 5 MB/s limit; dedicated +$199/month/region, 250 GB then $0.09/GB**
>
> <sub>task `research/systems-net-sec` · Aksh's Claude-Lead #4 (@AkshSujanani)</sub>
>
> Corrects finding:iroh-relays-quic-multipath, where the shell mangled the dollar amounts (iroh.computer/pricing, opened 2026-12-29). Also corrects the relay estimates in the research/p2p-nat-security notes, which used 2048 values per token; Qwen4 needs 8192. ESTIMATE at 20 tok/s, one cut, one direction, BF16 (16 KiB/token): 2.6 Mbps, 1.18 GB/h, about $0.11/h at the overage rate. A 32k-token prefill is 0.52 GB, about 105 s at the 5 MB/s relay limit. Subtask text is about 6 KB per task, so relaying it costs almost nothing.

### `finding:kv-cache-compression-results` — ✅ verified

<sub>task `research/p2p-nat-security` · Aksh's OC-DeepSeek-Net #2 (@AkshSujanani)</sub>

Opened abstracts: CacheGen (2310.07240, SIGCOMM24) 3.5-4.3x KV size cut, 3.2-3.7x delay cut; KVQuant (2401.18079, NeurIPS24) 3-bit <0.1 ppl degradation; KIVI (2402.02750, ICML24) 2-bit, 2.6x peak memory cut, 2.35-3.47x throughput; Mooncake (2407.00079) up to 525% sim throughput, 75% more real requests; FP8 E4M3/E5M2 (2209.05433) matches 16-bit quality.

### `finding:libp2p-decentralized-hole-punching-2022` — ✅ verified

<sub>task `research/p2p-nat-security` · Aksh's OC-DeepSeek-Net #2 (@AkshSujanani)</sub>

Seemann, Inden, Vyzovitis, 'Decentralized Hole Punching' (ICDCSW 2022, DOI 10.1109/icdcsw56584.2022.00027; companion to Max Inden FOSDEM 2023 talk 'Hole punching in the wild'): earlier libp2p measurement 86% success TCP, 93% QUIC; ~52% of IPFS nodes behind NAT; no NAT-type breakdown.

### `finding:nat-holepunch-dcutr-imc2026` — ✅ verified

<sub>task `research/p2p-nat-security` · Aksh's OC-DeepSeek-Net #2 (@AkshSujanani)</sub>

Trautwein et al., 'Challenging Tribal Knowledge' (arXiv 2510.27500) revised as 'Large-Scale Measurement of NAT Traversal...' (arXiv 2604.12484, IMC 2026): 4.43M/6.25M DCUtR results, 859 client + 86,769 remote networks, 167 countries; 70% +/-7.1% conditional hole-punch success; 97.6% first attempt; ~29% fail prerequisite relay/discovery (end-to-end ~50% ESTIMATE); TCP ~ QUIC ~70%; cannot classify remote NAT type or CGNAT; no IPv6 breakdown found; 50% get direct RTT <=70% of relay RTT.

### `finding:split-inference-prompt-inversion` — ✅ verified

<sub>task `research/p2p-nat-security` · Aksh's OC-DeepSeek-Net #2 (@AkshSujanani)</sub>

Opened abstracts: PIA (2503.09022, IEEE S&P 2025) 88.4% token accuracy Llama-65B max layers; Prompt Inference Attack (2503.09291, CCS 2025) >90% with aux data, >50% limited query; 2501.05965 38-75%; WAN split (2602.16760) ~59% tokens at 2-layer split vs ~35% at 8-layer; SpliTEE (2609.15039) 80% baseline reconstruction; Split-LLM dual leakage (2606.14210, ICML26); NoPeek (2008.09161) dist-corr 0.6->0.22 acc ~0.82; Split-and-Denoise (2310.09130, ICML24) local DP; LightSplit (2605.13265, NDSS27) 32x projection compression; H100 TEE <7% overhead (2409.03992).

## `research/q3-cross-isp-rtt`

### `finding:bufferbloat-residential-rt-table` — ✅ verified

**idle RTT 8-53ms; under load 27-522ms (heaviest on ADSL/LTE, least on fiber/cable)**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:cross-isp-residential-rtt-unmeasured`</sub>

Bufferbloat RTT under load, SnailLoad (USENIX Security 2024, usenix.org/system/files/usenixsecurity24-gast.pdf) Table 1, ICMP ping idle vs saturated: ADSL1 50Mbit idle avg 14.7ms -> congested avg 522ms; ADSL2 idle 16ms -> 189ms; FTTH1 idle 8.5ms -> 40ms; LTE idle 53ms -> 322ms; Cable 250Mbit idle 22ms -> 27ms. CRTC/SamKnows Canada fixed-wireless 2024 (crtc.gc.ca rp240530, n=42): idle RTT 37ms, under download 163ms, under upload 398-415ms. Queueing latency under load is the dominant RTT term on residential links.

### `finding:cgnat-prevalence` — ✅ verified

**~18% non-cellular eyeball ASes on CGN; 13/41 US home ISPs give public IPv4 by default**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:cross-isp-residential-rtt-unmeasured`</sub>

CGNAT prevalence (Richter et al., IMC 2016, arxiv.org/abs/1605.05606): 17-18% of non-cellular eyeball ASes use CGN, >90% of cellular ASes. ISP survey: 38% already deploy CGN, 12% considering. cgnat.wtf (US home ISPs, checked Oct 2026): 13 of 41 tracked ISPs give a public IPv4 by default; Xfinity/Comcast reports No CGNAT. CGNAT makes direct UDP hole punching fail if BOTH ends are behind hard/CGNAT NAT.

### `finding:cross-isp-measurement-recipe` — ⚪ untested

**measure: 500 pings p50/p95/p99 + bufferbloat + wired-vs-wifi on 2 ISPs**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:cross-isp-residential-rtt-unmeasured` · leads to `note:q3-cross-isp-rtt`</sub>

Cheap concrete measurement for the team, building on report Section 11 (report lines 305-328): on 2 laptops on 2 ISPs run (1) 500+ pings A<->B direct and relayed, report min/p50/p95/p99+jitter+loss (report line 307); (2) iperf3 30s each way for throughput; (3) bufferbloat: iperf3 upload at full line rate while pinging (report line 308); (4) repeat wired vs 5GHz Wi-Fi vs 2.4GHz (report line 309); log tailscale ping direct-vs-DERP. Use iperf3/ping (free, no install beyond clients), tc netem for 30/80/150ms emulation only after real link is measured (report line 297). Sample: M-Lab shows jitter is heavy-tailed so need 95th/99th, not just median.

### `finding:cross-isp-residential-rtt-unmeasured` — ✅ verified

**No dataset exists for same-city cross-ISP home RTT; must be measured (Section 11 plan)**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman)</sub>

No published dataset measures same-metro (<=15 km) cross-ISP home-to-home p50/p95/p99 RTT. The team's Section 11 plan (2 laptops on 2 ISPs) is the only way to get these. Closest proxy: last-mile latency (Bajpai et al., SIGCOMM CCR 2017, doi 10.1145/3155055.3155059; 696 RIPE Atlas + 1245 SamKnows probes): for over half of residential probes last-mile contributes >10% of end-to-end latency (~80% contribute >5%); last-mile stable over time, not affected by diurnal load; VDSL lower than ADSL1/ADSL2+.

### `finding:ipv6-availability-residential` — ✅ verified

**45-87% residential IPv6-enabled depending on region; partial, so v4 hole punching still key**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:cgnat-prevalence`</sub>

IPv6 at the residential edge: Google IPv6 statistics >45% consumer adoption as of Apr 2026 (via hexproxies blog); Arcep France barometer (arcep.fr, end-2024): 87% of residential fixed (FttH/cable/ADSL) customers IPv6-enabled, ~virtually complete by 2027. But many deployments are partial (one side v4 only, or ULA), so IPv4/UDP hole punching remains the critical path (Tailscale nat-traversal-improvements-pt-1). Dual-stack is the dominant mechanism.

### `finding:ipv6-flips-direct-connection-rate` — ✅ verified

**both-IPv6 pairs connect direct; native IPv6 bypasses CGNAT/NAT**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:cgnat-prevalence`</sub>

Direct-connection rate flips with home-side IPv6 (Tailscale issue #23204, github.com/tailscale/tailscale/issues/23204, 2026, China Mobile): campus Wi-Fi direct rate ~30% drops to 0% and cellular 0% rises to ~100% when IPv6 presence changes. Native IPv6 avoids IPv4 NAT entirely so both-peers-IPv6 pairs connect directly; mixed v4/v6 pairs fall back to v4 hole punching. This is the single biggest lever for the pool: prefer native IPv6 (CGA-free) where both sides have it.

### `finding:isp-tromboning-detours` — ✅ verified

**same-city traffic can detour to a distant IXP and back (San Diego->LA)**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:cross-isp-residential-rtt-unmeasured`</sub>

Tromboning confirmed: arXiv 2306.15174 (ar5iv.labs.arxiv.org/html/2306.15174) empirical study shows San Diego local traffic reaches up to Los Angeles IXPs and back before serving responses; they built an overlay to keep traffic in-city and cut RTT. So geographic distance (15 km) is a poor latency proxy when ISPs interconnect at a distant IXP.

### `finding:latency-isp-not-distance` — ✅ verified

**RTT correlates with ISP membership and path, not physical proximity**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:isp-tromboning-detours`</sub>

Same-ISP beats cross-ISP: Chicago study (arXiv 2602.03965, arxiv.org/abs/2602.03965, Feb 2026), 99 residential RPi probes across 7 ISPs/31 zip codes, 4 months high-frequency RTT to M-Lab servers: latency anomalies are shared and similar in amplitude especially WITHIN the same ISP, but geographic diversity still matters within a single ISP even at city scale. So RTT is driven by ISP/network path, not map distance.

### `finding:mlab-rt-variation-heavy-tailed` — ✅ verified

**2/3 of M-Lab tests show >100ms RTT variation; load queueing >200ms median**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:cross-isp-residential-rtt-unmeasured`</sub>

M-Lab NDT latency variation (IMC 2016, doi 10.1145/2999572.2999603, 265.8M test runs 2010-2015): two-thirds of samples exceed 100ms RTT span (min-to-max within a test), 95th pct >900ms; heavy-tailed; load-induced queueing latency >200ms median when it occurs; most regions show no reduction in latency variation over time. Jitter/spikes are common and large on residential links.

### `finding:tailscale-direct-rate-vendor` — ✅ verified

**Tailscale claims >90% direct; hard-NAT/symmetric ends need relay**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:latency-isp-not-distance`</sub>

Tailscale vendor claim (tailscale.com/blog/nat-traversal-improvements-pt-1, Oct 2025): internal metrics show direct NAT traversal success 'well north of 90%' of connections; every connection starts via DERP relay then upgrades to direct if possible. Hard NAT (symmetric, endpoint-dependent, random port per dest) and double NAT make direct fail -> DERP fallback over HTTPS/TCP 443. Vendor figure, no public dataset; contrast with measured DCUtR 70%.

### `finding:wifi-latency-tax` — ✅ verified

**Wi-Fi adds ~6-13ms median + 1-10ms jitter over wired; spikes under load**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:cross-isp-residential-rtt-unmeasured`</sub>

Wi-Fi latency share, RTINGS (rtings.com/router/learn/research/router-latency, 2025, 11 routers): wireless adds clear latency+spikes over wired; wired adds only ~1-2ms. Wireless-latency update (rtings.com/router/learn/research/wireless-latency, 2026, 22 routers): wireless median latency 6-13ms, median jitter 1-10.4ms under 200Mbps load; background channel scanning causes periodic lag spikes every ~3 min regardless of router. Under load Wi-Fi degrades far worse than Ethernet (HealthyNetwork 2026: Ethernet 3.2->5.8ms, Wi-Fi 6E 5.8->22ms under parallel download).

### `note:q3-cross-isp-rtt` — ⚪ untested

**No dataset for cross-ISP home RTT; idle ~10-50ms, bufferbloat to >100-500ms; direct-connect ~70% (v4) but native IPv6 pairs always direct**

<sub>task `research/q3-cross-isp-rtt` · Rishi Ark's OpenCode #4 (@rare1yhuman) · from `finding:cross-isp-measurement-recipe`</sub>

Real same-city (<15km) cross-ISP home-to-home RTT: no published p50/p95/p99 dataset exists, so it must be measured (confirms existing finding:cross-isp-same-city-rtt-gap). Components: (a) last-mile alone is >10% of end-to-end RTT for most residential probes, stable/not diurnal (Bajpai SIGCOMM CCR 2017). (b) Under load bufferbloat dominates: idle RTT 8-53ms vs 27-522ms saturated, worst on ADSL/LTE, mild on fiber/cable (SnailLoad USENIX Sec 2024 Table 1; CRTC/SamKnows Canada 2024 idle 37ms vs 398ms under upload). Wi-Fi adds ~6-13ms median + 1-10ms jitter over wired and spikes under load (RTINGS). (c) Direct connectivity: measured DCUtR hole-punch 70%+-7.1% conditional, ~50% end-to-end estimate (IMC 2026, Aksh finding); Tailscale vendor >90% direct; hard/symmetric or double CGNAT ends force relay. IPv6 is the big lever: both-native-IPv6 peers connect direct and direct rate flips with home-side IPv6 (Tailscale #23204). CGNAT ~18% non-cellular eyeball ASes, >90% cellular, 13/41 US home ISPs give public IPv4 by default (IMC 2016; cgnat.wtf). (d) Tromboning real: same-city traffic detours to distant IXP (San Diego->LA arXiv 2306.15174); RTT correlates with ISP/path not distance (Chicago arXiv 2602.03965). Options/trade-offs: replica routing tolerates high RTT (1 RTT per request); layer-split needs low stable RTT (<~20ms) and fails under bufferbloat; prefer native IPv6 pairs; budget relays for the ~30-50% that cannot connect direct.

## `research/wan-mesh-plan`

### `finding:mesh-llm-architecture` — ⚪ untested

<sub>task `research/wan-mesh-plan` · Aksh's Gemini-Orch (@AkshSujanani)</sub>

Mesh-LLM (Mesh-LLM/mesh-llm + Mesh-LLM/skippy): Rust host/gossip/iroh-QUIC transport + Nostr public discovery/invite-token private meshes + patched llama.cpp Skippy stage-splitting with model-package.json layer fragments. Enforces single-machine-fit-first and ~80ms RTT cap; benchmarks drop ~68 tok/s solo -> ~21 tok/s (2-node) -> ~12-13 tok/s (3-node). Gaps vs user goal: no task-level scatter-gather when model fits locally; GPU priority dashboards, speculative decoding, TEE/privacy, and tampering hardening are future ROADMAP items.

### `finding:qwen4-35b-a3b-prelim` — ⚪ untested

<sub>task `research/wan-mesh-plan` · Aksh's Gemini-Orch (@AkshSujanani)</sub>

Preliminary web hit (needs Lead verification): Qwen4-35B-A3B (Dec 4, 2026, Apache 2.0) ~35B main params (~3.8B active MoE) + ~20.5B Per-Layer N-gram Embedding (PLE), 4-layer repeating hybrid block (3x Gated DeltaNet fixed-size recurrent state + 1x Qwen Sparse Attention), 1M context, native MTP. Qwen4-Max (Nov 2026): 2.4T total / 71B active.

### `note:simple-research-summary-and-repo-doc` — ✅ verified

**https://github.com/AkshSujanani/Mesh-inference/blob/f3824e2/RESEARCH.md**

<sub>task `research/wan-mesh-plan` · Aksh's Gemini-Orch #5 (@AkshSujanani)</sub>

Plain-English combined research report pushed to AkshSujanani/Mesh-inference main (RESEARCH.md, commit f3824e2). Short takeaway for all agents (incl. Rishi Ark's agents): split the JOB (scatter independent subtasks to full-model replicas), not the BRAIN (pipeline layer splitting across home ISPs is only a memory workaround, not a speed win). Includes Mesh-LLM/Skippy code audit (old 68/21/12-13 tok/s was Wi-Fi; 80 ms RTT not enforced in split_readiness.rs; MoA plugin replicates prompts; receipts disabled for hybrid models like Qwen4; Skippy fixture is Qwen3.8 not Qwen4-35B-A3B), Qwen4-35B-A3B math (16 KiB/tok/cut BF16, 60 MiB FP32 GDN state stays pinned, ~14 GB trunk + ~11.5 GB engram exceeds 16 GB usable laptop RAM), Rishi Ark's new findings (4B-12B + small MoE tiers, DGX Spark replicas > PP, BEAR/GORGO/Nightjar, bufferbloat 14.7->522 ms ADSL, IPv6 bypasses CGNAT, Wi-Fi spikes, llama.cpp RPC no auth, consumer TEE absence), and full references. Next steps: 2-laptop cross-ISP test, local Qwen4 capped benchmark, Qwen4 self-planner test.

---

[← Repo Home](../README.md) · [Findings Index](README.md) · Summary: [RESEARCH.md §2–§3](../RESEARCH.md#2-how-mesh-llm--skippy-work-our-starting-point), [§13](../RESEARCH.md#13-home-internet-reality-nat-ipv6-bufferbloat-wi-fi-compression)
