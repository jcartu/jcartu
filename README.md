<div align="center">

<img src="assets/brand/jcartu-header.png" alt="Joshua Cartu, independent AI infrastructure researcher" width="100%">

<p>
  <a href="https://huggingface.co/jcartu"><img src="assets/brand/link-hf.svg" alt="Hugging Face"></a>
  <a href="https://github.com/jcartu?tab=repositories"><img src="assets/brand/link-github.svg" alt="GitHub repositories"></a>
  <a href="https://twitter.com/joshcartu"><img src="assets/brand/link-x.svg" alt="Twitter / X"></a>
  <a href="https://github.com/sponsors/jcartu"><img src="assets/brand/link-sponsors.svg" alt="GitHub Sponsors"></a>
</p>

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="assets/brand/sm120-telemetry-mobile-dark.svg">
  <source media="(max-width: 640px) and (prefers-color-scheme: light)" srcset="assets/brand/sm120-telemetry-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/sm120-telemetry-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/brand/sm120-telemetry-light.svg">
  <img src="assets/brand/sm120-telemetry-light.svg" width="100%" alt="HyperFlare and b12x SM120 kernels, WARMIND DUO LLMs, Flare v0.7.4 diffusion, quantization and evaluation">
</picture>

</div>

## Latest projects

The work I'm actually shipping right now, newest first. Everything below is public and
reproducible, including the results that failed.

### HyperFlare & FlashInfer SM120 Kernels
**December 2026 · Upstream work on Blackwell**

I measure a kernel on its own, then check what changes for the person waiting on a request.

- **Attention.** On RTX PRO 6000 Blackwell, bidirectional diffusion SageAttention2++ ran `2.08x-2.48x` as fast as PyTorch SDPA, up to `355 TFLOPS`. My other `b12x` CuTe-DSL work covers fused RMSNorm, LayerNorm, AdaLN and GroupNorm with NVFP4/MXFP8/MXFP6 quantization, 3D axial RoPE with QK-Norm, SwiGLU/GELU/SiLU with FP8/FP6, and subspace steering.
- **Serving.** Under mixed-cost prefix pressure, the cost-aware `SELENE-GDSF-CLOCK` KV offload policy improved served time to first token by `5.82x-5.94x`. I also added per-request timings and sampling clamp telemetry.
- **Diffusion.** Opting into `--quantization mxfp8` gave a `1.20x-1.23x` step speedup on Z-Image-Turbo and Qwen-Image-2.1-Turbo. That's step time, not end-to-end latency.

[HyperFlare](https://github.com/NVIDIA/hyperflare-inference) · [FlashInfer](https://github.com/local-inference-lab/flashinfer) · [Model recipes](https://github.com/local-inference-lab/hyperflare-recipes) · [Diffusion recipes](https://github.com/local-inference-lab/hyperflare-diffusion-recipes)<br>
My pull requests: [runtime](https://github.com/NVIDIA/hyperflare-inference/pulls?q=is%3Apr+author%3Ajcartu) · [kernels](https://github.com/local-inference-lab/flashinfer/pulls?q=is%3Apr+author%3Ajcartu) · [models](https://github.com/local-inference-lab/hyperflare-recipes/pulls?q=is%3Apr+author%3Ajcartu) · [diffusion](https://github.com/local-inference-lab/hyperflare-diffusion-recipes/pulls?q=is%3Apr+author%3Ajcartu)

### Flare v0.7.4 Native Diffusion & WARMIND DUO Cores
**December 2026 · Six signed cores for Blackwell SM120 (`gb202`)**

For a baseline, use Stock. For a paired comparison, keep the prompt and seed fixed and change `steering_scale` on the same resident DUO core: `0.0` for stock, `1.0` for WARMIND.

| Model | Stock | WARMIND DUO |
| :--- | :--- | :--- |
| Z-Image-Turbo | [Samples](https://huggingface.co/jcartu/Z-Image-Turbo-FLARE-gb202) | [Compare the pair](https://huggingface.co/jcartu/WARMIND-Z-Image-Turbo-DUO-FLARE-gb202) |
| FLUX.1-schnell | [Samples](https://huggingface.co/jcartu/FLUX.1-schnell-FLARE-gb202) | [Compare the pair](https://huggingface.co/jcartu/WARMIND-FLUX.1-schnell-DUO-FLARE-gb202) |
| Qwen-Image-2.1-Turbo | [Samples](https://huggingface.co/jcartu/Qwen-Image-2.1-Turbo-FLARE-gb202) | [Compare the pair](https://huggingface.co/jcartu/WARMIND-Qwen-Image-2.1-Turbo-DUO-FLARE-gb202) |

### [WARMIND](https://github.com/jcartu/WARMIND)
**December 2026 · Local inference and model engineering**

Refusal-reduced local checkpoints with compiled Flare SM120 cores and per-request DUO
steering: one resident base model serves stock and WARMIND output without loading a
second checkpoint. I publish epistemic-abstention and capability deltas with each model, alongside the refusal counts.

- [**WARMIND Qwen4-35B-A3B DUO**](https://huggingface.co/jcartu/WARMIND-Qwen4-35B-A3B-DUO-FLARE-gb202): TP1 and TP2 builds, plus the [standalone steering sidecar](https://huggingface.co/jcartu/WARMIND-Qwen4-35B-A3B-Steering-Sidecar). I kept v2 as the default on TP1 because the smaller v3 build was slower on several decode tests.
- [**WARMIND 1.3 DUO**](https://huggingface.co/jcartu/WARMIND-1017-DUO-FLARE-gb202): DeepSeek-V4.1-Flash 1017 `16K`-chunk CSF `C=64`, refusals `91/100 -> 1/100`.
- [**Qwen3.8 DUO**](https://huggingface.co/jcartu/WARMIND-Qwen3.8-Flash-Next-DUO-FLARE-gb202): Qwen3.8-Flash-Next post-`hyperflare-recipes#155` prefill + `GKV1` GPU KV compression, refusals `90/100 -> 0/100`.
- **Inkling-2-Mini**: [stock](https://huggingface.co/jcartu/Inkling-2-Mini-FLARE-gb202) and [WARMIND](https://huggingface.co/jcartu/Inkling-2-Mini-WARMIND-FLARE-gb202) as separate cores.

The repo includes the `warmind-gateway` sidecar, Compose recipes, and verification tooling.
Weights on [Hugging Face](https://huggingface.co/collections/jcartu/warmind-local-checkpoints-and-flare-sm120-cores-6b0c6439f7764becbfd62ff3);
[14+ merged PRs in NVIDIA/hyperflare-inference](https://github.com/NVIDIA/hyperflare-inference/pulls?q=is%3Apr+author%3Ajcartu+is%3Amerged),
including [`#505`](https://github.com/NVIDIA/hyperflare-inference/pull/505) (`core_parameters` runtime steering).

### [hyperflare-slot0-study](https://github.com/jcartu/hyperflare-slot0-study)
**December 2026 · Tiered MoE expert prefetching**

Standalone Stage-2 `ShadowRecurDepthAttn` Slot-0 (`s_ctx`) trainer, live Flare CUDA-graph
decode trace collector, and exact 4-metric evaluator (`m16_rec`, `miss_pr_auc`, `w4_cov` at
5% and 10% FP overhead) with held-out Platt calibration for early MoE expert prefetching on
DeepSeek-V4.1 and Qwen3.8.

### [wsp-quant-toolkit](https://github.com/jcartu/wsp-quant-toolkit)
**December 2026 · Quantized weight-space analysis**

CPU-only Python library and CLI for localized spectral edit mapping across BF16, MXFP8,
and NVFP4 checkpoints, plus data-free 4-stream Gemma RMSNorm gain-warped weight-diff
transport for Qwen3.8 MTP drafters with a hardened synthetic and checkpoint benchmark suite.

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

- [closing-the-opus-gap](https://github.com/jcartu/closing-the-opus-gap): systematic optimization of tool-calling in open-weight LLMs on wafer-scale hardware.
- [qwen-bench](https://github.com/jcartu/qwen-bench): rolling Blackwell inference leaderboard and study index.
- [rasputin-memory](https://github.com/jcartu/rasputin-memory): persistent memory backend with LLM fact extraction, MCP native.

## Approach

- **Measure, then claim.** Preserve raw results and distinguish observations from explanations.
- **Make comparisons reproducible.** Record model, runtime, configuration and hardware.
- **Keep failures visible.** A completed experiment is not automatically a production recommendation.

## Contact

[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?logo=twitter&logoColor=white&style=flat-square)](https://twitter.com/joshcartu)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&logoColor=white&style=flat-square)](https://github.com/sponsors/jcartu)

<sub>The Ferrari part is real. I race the 488 Challenge Evo. The AI part is also real. I just like the juxtaposition.</sub>
