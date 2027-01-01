<div align="center">

<img src="assets/brand/jcartu-header.png" alt="Joshua Cartu, Ferrari Racing Driver and AI Researcher" width="100%">

<a href="https://huggingface.co/jcartu"><img src="assets/brand/link-hf.svg" alt="Hugging Face: jcartu"></a>
<a href="https://github.com/jcartu?tab=repositories"><img src="assets/brand/link-github.svg" alt="GitHub: jcartu repositories"></a>

</div>

I am an amateur open-source GPU inference engineer, the founder of **The Vanguard Project** (forged at The Black Armory; Gen 1 shipped as WARMIND), and a retired Ferrari 488 Challenge Evo driver. I work as a contributor on NVIDIA HyperFlare and the Local Inference Lab open-source stack, from runtime and kernels through to the models and benchmarks that run on top of them.

## Canonical Homes & Cryptographic Identity

- **Primary Hub:** [`jcartu/Vanguard`](https://github.com/jcartu/Vanguard) ([Signed WARMIND -> Vanguard Lineage Proof](https://github.com/jcartu/Vanguard/blob/main/verification/LINEAGE.txt) | [Gen-1 WARMIND Archive](https://github.com/jcartu/Vanguard/blob/main/docs/WARMIND_ARCHIVE.md))
- **Hugging Face:** [`huggingface.co/jcartu`](https://huggingface.co/jcartu)
- **Release NFO & Lineage Ed25519 Key:** `SHA256:W7VRHYMD+iVEBj3zqrkBPN9ioq11X1v6S/STfpV/HOM`
- **Flare Production Publisher Fingerprint (`LocalInferenceLab / jcartu`):** `52bdd3a8dc62a31049a3bb038437e9857678e022f5d02ecc8795ee467cc3bdb8`

## Areas of Focus

| Area | Work |
| --- | --- |
| **Inference Runtime & Kernels** | [NVIDIA/hyperflare-inference](https://github.com/NVIDIA/hyperflare-inference), [local-inference-lab/flashinfer](https://github.com/local-inference-lab/flashinfer), [local-inference-lab/hyperflare-blackwell-recipes](https://github.com/local-inference-lab/hyperflare-blackwell-recipes), [local-inference-lab/hyperflare-diffusion-recipes](https://github.com/local-inference-lab/hyperflare-diffusion-recipes) |
| **The Vanguard Project (Gen 2) & Black Armory** | [jcartu/Vanguard](https://github.com/jcartu/Vanguard), [Model Hub](https://huggingface.co/jcartu) - Production-signed Blackwell SM120 Flare cores with live 4-tier `core_parameters` runtime ladders (`Stock 0-ULP` / `Blue` / `Red` / `Black`) and Ed25519-signed demoscene `nfo/` build plates. Flagships include `Vanguard-1214-Lossless` (`4x 96 GB`, `23.04M` KV, `88.44%` Blue Aider), `Vanguard-1214-HYB-E4M3-2.54bpw-QAD-TP2` (`2x 96 GB`, `8.21M` KV, `40/40` persistent MK, `Trio v2`), and `Vanguard-Muse-Glimmer-1.5-30B-BVT-HYB-E4M3` (`1x 96 GB`, `4.00`/`5.50 bpw`). |
| **Telemetry & Reproducible Benchmarks** | [jcartu/burndeck](https://github.com/jcartu/burndeck), [jcartu/burndeck-cloud](https://github.com/jcartu/burndeck-cloud), [jcartu/warmind-sec-harness](https://github.com/jcartu/warmind-sec-harness), [jcartu/lil-abstain-bench](https://github.com/jcartu/lil-abstain-bench) |
| **Quantization & Systems Studies** | [jcartu/wsp-quant-toolkit](https://github.com/jcartu/wsp-quant-toolkit), [jcartu/hyperflare-slot0-study](https://github.com/jcartu/hyperflare-slot0-study), [jcartu/dsv4-flash-blackwell-inference-study](https://github.com/jcartu/dsv4-flash-blackwell-inference-study), [jcartu/closing-the-opus-gap](https://github.com/jcartu/closing-the-opus-gap) |

## Upstream Pull Requests

**316 merged upstream PRs** across [Runtime](https://github.com/NVIDIA/hyperflare-inference/pulls?q=is%3Apr+author%3Ajcartu+is%3Amerged) (170 merged in NVIDIA/hyperflare-inference), [Blackwell Recipes](https://github.com/local-inference-lab/hyperflare-blackwell-recipes/pulls?q=is%3Apr+author%3Ajcartu+is%3Amerged) (70 merged in local-inference-lab/hyperflare-blackwell-recipes), and [Kernels](https://github.com/local-inference-lab/flashinfer/pulls?q=is%3Apr+author%3Ajcartu+is%3Amerged) (76 merged in local-inference-lab/flashinfer), plus [Diffusion Recipe PRs](https://github.com/local-inference-lab/hyperflare-diffusion-recipes/pulls?q=is%3Apr+author%3Ajcartu+is%3Aopen) (local-inference-lab/hyperflare-diffusion-recipes).

## Hugging Face Collections

- [**The Vanguard Project**](https://huggingface.co/collections/jcartu/the-vanguard-project-6b3824308082fd1b6506a11a) - Active Gen-2 Vanguard flagships (`4` public SM120 Blackwell cores)
- [**WARMIND: Gen-1 Archive**](https://huggingface.co/collections/jcartu/warmind-gen-1-archive-6b382431f4035d1666af2d50) - Curated Gen-1 WARMIND archive (`13` permanent legacy highlights)

## Principles

- **Measure, then claim.** Numbers come from runs, not from expectations.
- **Make results reproducible.** Every benchmark ships with the config and commands needed to run it again.
- **Keep failures visible.** Regressions and negative results stay in the record next to the wins.

<div align="center">

<sub>The Ferrari part is real. I race the 488 Challenge Evo. The AI part is also real. I just like the juxtaposition.</sub>

</div>
