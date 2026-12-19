<a href="https://yaolewu.github.io/"><img align="right" width="39%" src="assets/desk.webp" alt="At my desk in Beijing, with a sleeping cat and a view of the city" /></a>

# Hi, I’m wuyaole

I work on **LLM serving and multimodal inference**. I’m interested in what we can reuse between requests, from KV caches to text features for video generation.

I also build tools that help coding agents find the commit or conversation behind a decision.

[**Website ↗**](https://yaolewu.github.io/) · [**中文主页 ↗**](https://yaolewu.github.io/zh/)

### Tools I build

- **[Repository Memory](https://github.com/YaoleWu/repository-memory)** · Search a codebase from the CLI or over MCP and get citations down to the commit, file and line.
- **[Session Search Pro](https://github.com/YaoleWu/dsh-session-search-pro)** · Find a decision in a live or saved DeepSeek Harness session and read the original exchange.
- **[DSH Ops Kit](https://github.com/YaoleWu/dsh-ops-kit)** · Plan benchmarks, search project notes and check plugins before release.

<!-- PR-SYNC:START -->
### Merged contributions

| Project | Contribution |
| :--- | :--- |
| [**SGLang** #54682](https://github.com/sgl-project/sglang/pull/54682) | Trace which storage hits actually contribute tokens to prefill. |
| [**FlashInfer** #10408](https://github.com/flashinfer-ai/flashinfer/pull/10408) | Match FP8 tuning candidates across GPUs using cuBLASLt configuration fields. |
| [**vLLM** #61799](https://github.com/vllm-project/vllm/pull/61799) | Include CLIP classification tokens when mapping LoRA rows for LLaVA images. |
| [**FastVideo** #2022](https://github.com/hao-ai-lab/FastVideo/pull/2022) | Reuse text features across MiniMax-H3 video seeds on a single GPU. |
| [**Mooncake** #5698](https://github.com/kvcache-ai/Mooncake/pull/5698) | Let transfer benchmarks skip warmup to measure the first transfer. |

[All merged PRs →](https://github.com/search?q=is%3Apr+author%3AYaoleWu+is%3Apublic+is%3Amerged+-user%3AYaoleWu&type=pullrequests) · [Notes on these changes →](https://yaolewu.github.io/#contributions)

<details>
<summary>Work in progress · selected open PRs</summary>

| Project | Proposed change |
| :--- | :--- |
| [**CalvinXKY/InfraTech** #9](https://github.com/CalvinXKY/InfraTech/pull/9) | feat: compare Kimi K3.1 Pro and K3 attention in the 3D viewer |
| [**vLLM** #75828](https://github.com/vllm-project/vllm/pull/75828) | \[Perf\]\[Pooling\] Overlap image preparation across embedding requests |
| [**FlashInfer** #11104](https://github.com/flashinfer-ai/flashinfer/pull/11104) | feat(experimental): run Gated DeltaProduct decode and MTP verification on SM12x |
| [**SGLang** #59291](https://github.com/sgl-project/sglang/pull/59291) | \[Perf\] cp: fill interleaved MoE token count on device |
| [**Mooncake** #6601](https://github.com/kvcache-ai/Mooncake/pull/6601) | \[Store\] Persist PutEnd OpLog before publishing metadata |

[All open PRs →](https://github.com/search?q=is%3Apr+author%3AYaoleWu+is%3Apublic+is%3Aopen+-user%3AYaoleWu&type=pullrequests) · [Daily sync](https://github.com/YaoleWu/YaoleWu/actions/workflows/sync-prs.yml)

</details>
<!-- PR-SYNC:END -->

<details>
<summary>More projects</summary>

- [Review Workflow](https://github.com/YaoleWu/review-workflow) · Compare independent reviews and resolve disagreements.
- [Terminal-Bench](https://github.com/YaoleWu/terminal-bench-rl-novita-benchmark) · Test whether a coding agent can add a Novita sandbox backend to Terminal-Bench RL.
- [Verifiable distributed inference](https://github.com/YaoleWu/Distributed_inference_system_under_ZKP) · My undergraduate project.

</details>

---

北京 · 欢迎交流推理优化和智能体记忆 · 微信 **yaole516**
