<p align="center">
  <img src="assets/profile-illustration.png" alt="Hi, I'm wuyaole. Agent engineering, agent memory, and inference systems." width="100%" />
</p>

I build agent tools and contribute to open-source inference systems, from multimodal models to serving and runtime correctness.

我关注 **Agent 工程 && 模型推理优化**，欢迎交流呀。

<!-- PR-SYNC:START -->
### Selected contributions

Selected merged upstream pull requests.

| Project | Contribution | PR |
| :--- | :--- | :--- |
| **FastVideo** | Support Comfy NVFP4-AWQ text encoders for MiniMax H3 | [#1865](https://github.com/hao-ai-lab/FastVideo/pull/1865) |
| **SGLang** | Recover HiCache host slots after allocation failures | [#46606](https://github.com/sgl-project/sglang/pull/46606) |
| **FlashInfer** | Reject unsupported GPUs before FP4 quantization | [#7987](https://github.com/flashinfer-ai/flashinfer/pull/7987) |

[All merged upstream PRs →](https://github.com/pulls?q=is%3Apr+author%3AYaoleWu+is%3Apublic+is%3Amerged+-user%3AYaoleWu)

<details>
<summary>Open PRs · proposals and work in progress</summary>

Selected open, non-draft proposals. Titles and status sync from GitHub daily.

| Project | Proposed change | PR |
| :--- | :--- | :--- |
| **SGLang** | \[Perf\] scheduler: Stop prefix matching when prefill reaches its request cap | [#58810](https://github.com/sgl-project/sglang/pull/58810) |
| **SGLang** | \[Perf\] mamba: Reuse causal conv1d prefill kernels across token counts | [#58806](https://github.com/sgl-project/sglang/pull/58806) |
| **FlashInfer** | perf(gemm): resolve cached FP8 cuBLASLt tactics with one bucket lookup | [#10970](https://github.com/flashinfer-ai/flashinfer/pull/10970) |
| **FlashInfer** | feat(moe\_ep): reuse scheduler token bounds in MegaMoE forward and staging | [#10967](https://github.com/flashinfer-ai/flashinfer/pull/10967) |
| **vLLM** | \[Perf\]\[Kimi-K3\] Skip response rescans after opening the tools channel | [#73360](https://github.com/vllm-project/vllm/pull/73360) |
| **vLLM** | \[Core\] Log CUDA graph dispatch with timed iterations | [#73359](https://github.com/vllm-project/vllm/pull/73359) |
| **NVIDIA/TensorRT-LLM** | \[#17665\]\[fix\] Bind NIXL completion notifications to transfers | [#23197](https://github.com/NVIDIA/TensorRT-LLM/pull/23197) |
| **kvcache-ai/Mooncake** | \[Store\] Batched read outcomes and segment preference | [#5983](https://github.com/kvcache-ai/Mooncake/pull/5983) |

[All open upstream PRs →](https://github.com/pulls?q=is%3Apr+author%3AYaoleWu+is%3Apublic+is%3Aopen+-user%3AYaoleWu)

</details>

[Automatic PR sync](https://github.com/YaoleWu/YaoleWu/actions/workflows/sync-prs.yml) · Scheduled daily for 08:17 Beijing time; GitHub may start it later.
<!-- PR-SYNC:END -->

### Agent projects

| Project | What it does |
| :--- | :--- |
| **[repository-memory](https://github.com/YaoleWu/repository-memory)** | Source-backed memory for coding agents, with Git citations, a local store, CLI, and MCP server. |
| **[dsh-ops-kit](https://github.com/YaoleWu/dsh-ops-kit)** | Evidence-driven memory, orchestration, benchmarks, and release workflows for DeepSeek Harness. |
| **[dsh-session-search-pro](https://github.com/YaoleWu/dsh-session-search-pro)** | Search past and live DeepSeek Harness sessions through its session service. |
| **[review-workflow](https://github.com/YaoleWu/review-workflow)** | Structured review with independent panelists, disagreement resolution, and a separate critic. |

Also exploring [coding-agent evaluation](https://github.com/YaoleWu/terminal-bench-rl-novita-benchmark) and [verifiable distributed inference](https://github.com/YaoleWu/Distributed_inference_system_under_ZKP).

---

Based in Beijing · WeChat: **yaole516**
