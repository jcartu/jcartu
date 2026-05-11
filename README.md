<div align="center">

# Joshua Cartu

**Ferrari racing driver. Amateur AI researcher.**

*Empirical work on inference economics, agent memory, and tool-calling reliability.*

---

</div>

## What I work on

I run small, reproducible studies of open-weight LLM systems on workstation-class
hardware. Most of my work lives at the seam between **inference engineering** and
**agent infrastructure** — the boring instrumentation that decides whether a self-hosted
model can actually be used in production.

Three lines of work, currently active:

| | | |
|---|---|---|
| 🧪 | [**qwen-bench**](https://github.com/jcartu/qwen-bench) | An ongoing public benchmark series. Measures Qwen3.6-27B inference on dual RTX PRO 6000 Blackwell across speculative-decoding configs, quants, and image versions. Tracks a live SOTA leaderboard. Five studies published. |
| 🧠 | [**rasputin-memory**](https://github.com/jcartu/rasputin-memory) | Persistent conversation memory backend for LLM agents. Foundation-model-reranked fact retrieval. 77.7% accuracy on LoCoMo. MCP + REST, self-hosted. |
| 🛠️ | [**rasputin-omnitool**](https://github.com/jcartu/rasputin-omnitool) | OSS capability catalog for Manus-equivalent agent stacks. Planner/executor/reviewer loop with 12 first-class tools. |

## Featured writeups

<table>
<tr>
<td width="50%" valign="top">

### 📊 [qwen-bench](https://github.com/jcartu/qwen-bench)
**Inference benchmarks · NVIDIA Blackwell**

Five studies, hundreds of configs, one SOTA leaderboard. Throughput records (4.45k tok/s peak burst), correctness records (95%+ HumanEval pass@1 after harness fix), and the post-mortems behind both.

</td>
<td width="50%" valign="top">

### 📄 [closing-the-opus-gap](https://github.com/jcartu/closing-the-opus-gap)
**Tool-calling research · Cerebras wafer-scale**

How open-weight models close the gap with frontier-lab tool-calling on production agent tasks. Systematic ablation of prompt structure, sampler params, and reasoning budgets.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 [rasputin-memory](https://github.com/jcartu/rasputin-memory)
**Agent memory · 33★ · LoCoMo 77.7%**

Persistent conversation memory with LLM fact extraction and foundation-model reranking. Outperforms Mem0 baseline at a fraction of latency. Self-hosted, MCP-native.

</td>
<td width="50%" valign="top">

### 🛠️ [llm-stress-harness](https://github.com/jcartu/llm-stress-harness)
**Diagnostic toolkit**

Failure-taxonomic stress harness for self-hosted LLM endpoints. Distinguishes 7 failure modes (truncation vs timeout vs malformed code vs semantic fail). The toolkit behind every qwen-bench study.

</td>
</tr>
</table>

## Methodology

Every study in this profile follows the same rules:

- **Versioned hardware + software.** Image digest pinned. Driver, CUDA, vLLM commit recorded.
- **Adversarial sanity checks.** Every speed claim has an "are we even running the right model?" gate test alongside it.
- **Raw data preserved.** All result JSONL files committed alongside the writeups — bring your own analysis.
- **Failure modes named.** Throughput numbers are meaningless without the empty-response, timeout, and HTTP-error counts that produced them.
- **Public post-mortems.** When I find a bug (and I do), the bug gets its own commit and the corrected numbers replace the old ones in-place with a public diff.

## Hardware

Dual NVIDIA RTX PRO 6000 Blackwell (SM120, 96 GB each, PCIe Gen5 x16) for the inference benches.
Cerebras CS-3 wafer-scale for the tool-calling work.

## Contact

[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?logo=twitter&logoColor=white&style=flat-square)](https://twitter.com/joshcartu)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&logoColor=white&style=flat-square)](https://github.com/sponsors/jcartu)

<sub>The Ferrari part is real. I race the 488 Challenge Evo. The AI part is also real — I just like the juxtaposition.</sub>
