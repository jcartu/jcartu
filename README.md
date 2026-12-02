<div align="center">

# Joshua Cartu

**Ferrari racing driver. Independent AI infrastructure researcher.**

*Local inference economics, refusal-reduced checkpoints, and evidence-first evaluation.*

---

</div>

## Latest projects

The work I'm actually shipping right now, newest first. Everything below is public and
reproducible — including the results that failed.

### [WARMIND](https://github.com/jcartu/WARMIND)
**December 2026 · Local inference and model engineering**

Refusal-reduced local checkpoints with compiled Flare SM120 cores and per-request DUO
steering: one resident base model serves stock and WARMIND output without loading a
second checkpoint. Covers DeepSeek-V4.1-Flash, Qwen3.8-Flash-Next and Inkling-2-Mini,
with epistemic-abstention and capability deltas published per model card
(refusals `91/100 -> 1/100` on DeepSeek, `90/100 -> 0/100` on Qwen3.8). Ships the
`warmind-gateway` sidecar, Compose recipes and verification tooling.
Weights on [Hugging Face](https://huggingface.co/collections/jcartu/warmind-local-checkpoints-and-flare-sm120-cores-6b0c6439f7764becbfd62ff3);
upstream contribution [NVIDIA/hyperflare-inference #505](https://github.com/NVIDIA/hyperflare-inference/pull/505) (merged).

### [warmind-sec-harness](https://github.com/jcartu/warmind-sec-harness)
**November 2026 · LLM security evaluation**

Evidence-first security reviews for local models. A deterministic config-precedence
engine (OpenSSH, systemd, Redis, `pg_hba.conf`) cites the source line of every effective
setting, a networkless sandbox lets the model test its exploit ideas, and the protocol
grades *insufficient evidence* as a correct answer. With the weights unchanged, the
config engine took WARMIND-CSF from `66/90` (73.3%) to `72/90` (80.0%) on the held-out suite.

### [burndeck](https://github.com/jcartu/burndeck)
**November 2026 · GPU and inference telemetry**

Cinematic GPU + LLM telemetry for multi-GPU rigs. NVML at 4 Hz, live tok/s from
vLLM/SGLang, per-GPU TPS attribution by process ancestry, PCIe link-degradation and AER
counters, and 13 animated WebGL themes. One Python collector, one HTML console,
zero-config, TP8-ready.

### [GLM-5.3 · Lavd TP2 qualification](https://github.com/jcartu/glm53-lavd-tp2-qualification)
**October 2026 · Independent inference research**

A measured comparison of a two-GPU serving recipe against four-GPU configurations:
long-context retrieval, tuning A/B tests, a scheduler-stall reproduction and
checksummed evidence. Completed and cancelled experiments are clearly separated.

### [GLM-5.3 · Orca qualification](https://github.com/jcartu/glm53-orca-qualification)
**September 2026 · Model and runtime qualification**

Independent evaluation of FP8 and NVFP4 checkpoints: capability retention, quantization
fidelity, serving repairs, long-context retrieval and sustained load. The report
preserves the failures and explains why the candidate was not cleared for production.

### [GLM-5.3-Flash Field Lab](https://github.com/jcartu/glm53-flash-field-lab)
**September 2026 · Reproducible serving experiments**

A field-validation harness and results archive covering decode and prefill, cache
persistence, eviction correctness, scheduler fairness and serving-stack qualification
on a four-GPU Blackwell workstation.

---

## Selected earlier work

- [closing-the-opus-gap](https://github.com/jcartu/closing-the-opus-gap) — systematic optimization of tool-calling in open-weight LLMs on wafer-scale hardware.
- [qwen-bench](https://github.com/jcartu/qwen-bench) — rolling Blackwell inference leaderboard and study index.
- [rasputin-memory](https://github.com/jcartu/rasputin-memory) — persistent memory backend with LLM fact extraction, MCP native.

## Approach

- **Measure, then claim.** Preserve raw results and distinguish observations from explanations.
- **Make comparisons reproducible.** Record model, runtime, configuration and hardware.
- **Keep failures visible.** A completed experiment is not automatically a production recommendation.

## Contact

[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?logo=twitter&logoColor=white&style=flat-square)](https://twitter.com/joshcartu)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&logoColor=white&style=flat-square)](https://github.com/sponsors/jcartu)

<sub>The Ferrari part is real. I race the 488 Challenge Evo. The AI part is also real — I just like the juxtaposition.</sub>
