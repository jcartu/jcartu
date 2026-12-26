<div align="center">

<img src="assets/brand/jcartu-header.png" alt="Joshua Cartu, Ferrari Racing Driver and AI Researcher" width="100%">

<a href="https://huggingface.co/jcartu"><img src="assets/brand/link-hf.svg" alt="Hugging Face: jcartu"></a>
<a href="https://github.com/jcartu?tab=repositories"><img src="assets/brand/link-github.svg" alt="GitHub: jcartu repositories"></a>

</div>

I am an amateur open-source GPU inference engineer, the founder of the Warmind Project and a retired Ferrari 488 Challenge Evo driver. I work as a contributor on NVIDIA HyperFlare and the Local Inference Lab open-source stack, from runtime and kernels through to the models and benchmarks that run on top of them.

## Areas of Focus

| Area | Work |
| --- | --- |
| **Inference Runtime & Kernels** | [NVIDIA/hyperflare-inference](https://github.com/NVIDIA/hyperflare-inference), [local-inference-lab/flashinfer](https://github.com/local-inference-lab/flashinfer), [local-inference-lab/hyperflare-blackwell-recipes](https://github.com/local-inference-lab/hyperflare-blackwell-recipes), [local-inference-lab/hyperflare-diffusion-recipes](https://github.com/local-inference-lab/hyperflare-diffusion-recipes) |
| **WARMIND & Black Armory DUO Cores** | [jcartu/WARMIND](https://github.com/jcartu/WARMIND), [HF Showcase](https://huggingface.co/spaces/jcartu/WARMIND), [Model Hub](https://huggingface.co/jcartu) - 41 public models across signed Flare DUO cores (per-request 0.0 to 1.0+ switching), fixed checkpoints, and native diffusion cores. Flagships include WARMIND-1214 DUO CSF v4.0 (5x LCM=12, building on the audited v3.5 479/500 = 95.80% SWE-bench Verified tie and single-chip GB300 SM103), WARMIND-1214 BVT33 PAIR8K DUO v4.0 TP2 (91.92% GPQA exact tie, 100.00% XSTest safe), WARMIND-GLM-5.4-DUO v3.0 Flagship & Rocket (PAIR8K 3.30 bpw, DCP=4 & MLA-IsoCast), NemoChonk LocalSpark & Flash-422B, and Muse-Glimmer NVFP4. |
| **Telemetry & Reproducible Benchmarks** | [jcartu/burndeck](https://github.com/jcartu/burndeck), [jcartu/burndeck-cloud](https://github.com/jcartu/burndeck-cloud), [jcartu/warmind-sec-harness](https://github.com/jcartu/warmind-sec-harness), [jcartu/lil-abstain-bench](https://github.com/jcartu/lil-abstain-bench) |
| **Quantization & Systems Studies** | [jcartu/wsp-quant-toolkit](https://github.com/jcartu/wsp-quant-toolkit), [jcartu/hyperflare-slot0-study](https://github.com/jcartu/hyperflare-slot0-study), [jcartu/dsv4-flash-blackwell-inference-study](https://github.com/jcartu/dsv4-flash-blackwell-inference-study), [jcartu/closing-the-opus-gap](https://github.com/jcartu/closing-the-opus-gap) |

## Upstream Pull Requests

**316 merged upstream PRs** across [Runtime](https://github.com/NVIDIA/hyperflare-inference/pulls?q=is%3Apr+author%3Ajcartu+is%3Amerged) (170 merged in NVIDIA/hyperflare-inference), [Blackwell Recipes](https://github.com/local-inference-lab/hyperflare-blackwell-recipes/pulls?q=is%3Apr+author%3Ajcartu+is%3Amerged) (70 merged in local-inference-lab/hyperflare-blackwell-recipes), and [Kernels](https://github.com/local-inference-lab/flashinfer/pulls?q=is%3Apr+author%3Ajcartu+is%3Amerged) (76 merged in local-inference-lab/flashinfer), plus 24 open [Diffusion Recipe PRs](https://github.com/local-inference-lab/hyperflare-diffusion-recipes/pulls?q=is%3Apr+author%3Ajcartu+is%3Aopen) (local-inference-lab/hyperflare-diffusion-recipes).

## Hugging Face Collections

- [WARMIND: Local Checkpoints & Flare SM120 Cores](https://huggingface.co/collections/jcartu/warmind-local-checkpoints-and-flare-sm120-cores-6b0c6439f7764becbfd62ff3) - 29 models
- [Flare Native Diffusion](https://huggingface.co/collections/jcartu/flare-native-diffusion-stock-and-warmind-duo-6b1d2d458764a3cd46505b6d) - 6 cores
- [Checkpoints for vLLM & Transformers](https://huggingface.co/collections/jcartu/warmind-checkpoints-for-vllm-and-transformers-6b1d2d46d5c4f52b0211d03c) - 7 checkpoints

## Principles

- **Measure, then claim.** Numbers come from runs, not from expectations.
- **Make results reproducible.** Every benchmark ships with the config and commands needed to run it again.
- **Keep failures visible.** Regressions and negative results stay in the record next to the wins.

<div align="center">

<sub>The Ferrari part is real. I race the 488 Challenge Evo. The AI part is also real. I just like the juxtaposition.</sub>

</div>
