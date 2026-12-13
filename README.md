<div align="center">

<img src="assets/brand/jcartu-header.png" alt="Joshua Cartu, Ferrari Racing Driver and AI Researcher" width="100%">

<p>
  <a href="https://huggingface.co/jcartu"><img src="assets/brand/link-hf.svg" alt="Hugging Face"></a>
  <a href="https://github.com/jcartu?tab=repositories"><img src="assets/brand/link-github.svg" alt="GitHub repositories"></a>
</p>

</div>

Independent AI systems researcher working on local multi-GPU inference, quantization, runtime activation steering, and GPU telemetry. Active contributor across the [NVIDIA HyperFlare](https://github.com/NVIDIA/hyperflare-inference) and [Local Inference Lab](https://github.com/local-inference-lab) open-source stack.

---

### Areas of Focus

| Area | What I Build & Research | Key Links |
| :--- | :--- | :--- |
| **Inference Runtime & Kernels** | Upstream runtime fixes, KV cache policies, recipe engineering, and low-precision GPU kernels across LLM and diffusion serving stacks. | [HyperFlare](https://github.com/NVIDIA/hyperflare-inference) · [FlashInfer](https://github.com/local-inference-lab/flashinfer) · [Recipes](https://github.com/local-inference-lab/hyperflare-recipes) · [Diffusion](https://github.com/local-inference-lab/hyperflare-diffusion-recipes) |
| **WARMIND & DUO Steering** | Signed local LLM and native diffusion cores with per-request runtime steering (`0.0` stock to `1.0` steered on one resident model), paired refusal and abstention verification, and serving gateways. | [jcartu/WARMIND](https://github.com/jcartu/WARMIND) · [HF Showcase](https://huggingface.co/spaces/jcartu/WARMIND) · [Model Hub](https://huggingface.co/jcartu) |
| **Telemetry & Evaluation** | Real-time multi-GPU and LLM serving instrumentation, evidence-first security harnesses, and epistemic abstention benchmarks. | [burndeck](https://github.com/jcartu/burndeck) · [burndeck-cloud](https://github.com/jcartu/burndeck-cloud) · [warmind-sec-harness](https://github.com/jcartu/warmind-sec-harness) · [lil-abstain-bench](https://github.com/jcartu/lil-abstain-bench) |
| **Quantization & Systems Studies** | Weight-space analysis and diff transport, tiered MoE expert prefetching, and reproducible long-context serving qualifications. | [wsp-quant-toolkit](https://github.com/jcartu/wsp-quant-toolkit) · [hyperflare-slot0-study](https://github.com/jcartu/hyperflare-slot0-study) · [qwen-bench](https://github.com/jcartu/qwen-bench) · [closing-the-opus-gap](https://github.com/jcartu/closing-the-opus-gap) |

### Upstream Pull Requests

[Runtime (HyperFlare)](https://github.com/NVIDIA/hyperflare-inference/pulls?q=is%3Apr+author%3Ajcartu) · [Kernels (FlashInfer)](https://github.com/local-inference-lab/flashinfer/pulls?q=is%3Apr+author%3Ajcartu) · [Model Recipes](https://github.com/local-inference-lab/hyperflare-recipes/pulls?q=is%3Apr+author%3Ajcartu) · [Diffusion Recipes](https://github.com/local-inference-lab/hyperflare-diffusion-recipes/pulls?q=is%3Apr+author%3Ajcartu)

### Hugging Face Collections

- [**WARMIND Cores & Sidecars**](https://huggingface.co/collections/jcartu/warmind-local-checkpoints-and-flare-sm120-cores-6b0c6439f7764becbfd62ff3) (compiled LLM cores, unified multi-TP DUO builds, and zero-overhead steering sidecars)
- [**Flare Native Diffusion (Stock & DUO)**](https://huggingface.co/collections/jcartu/flare-native-diffusion-stock-and-warmind-duo-6b1d2d458764a3cd46505b6d) (paired stock and steered native diffusion cores)
- [**Checkpoints for vLLM & Transformers**](https://huggingface.co/collections/jcartu/warmind-checkpoints-for-vllm-and-transformers-6b1d2d46d5c4f52b0211d03c) (standalone safetensors weights in BF16, NVFP4, and MXFP4-CSF)

### Principles

- **Measure, then claim.** Preserve raw telemetry and separate observations from interpretations.
- **Make results reproducible.** Record exact runtimes, configs, hardware, and checksums.
- **Keep failures visible.** Negative results and rejected candidates stay published alongside wins.

<sub>The Ferrari part is real. I race the 488 Challenge Evo. The AI part is also real. I just like the juxtaposition.</sub>
