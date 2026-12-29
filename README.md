**LLM Inference Engineer** · Glasgow, UK

I optimise CUDA graph updates in SGLang, benchmark serving latency and throughput with vLLM, and investigate multi-GPU inference failures.

Open to full-time inference engineering roles and research collaborations on LLM serving.

[CV (PDF)](https://yashb98.github.io/assets/Yash_Bishnoi_CV.pdf) · [Portfolio](https://yashb98.github.io/) · [Email](mailto:bishnoiyash274@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yash-bishnoi/)

### Inference and serving

| Project | Engineering result |
| --- | --- |
| [SGLang #15](https://github.com/Shunkangz/sglang/pull/15) | **74.7% less time** for 100 CUDA graph operator updates on GB10. A direct counter lookup cut the median from 35.94 to 9.09 s. |
| [vLLM](https://github.com/yashb98/llm-inference-benchmarks) | **2.8× as many correct clicks/s** with four workers versus one at BF16, 896 px. Both runs scored 52/64. P95 rose from 1.02 to 1.60 s. |
| [Multi-GPU inference](https://yashb98.github.io/writing/stale-cuda-graphs.html) | On **two H200s**, a restored CUDA graph returned stale tokens at all seven decode positions. My prototype made both workers recapture the graph and match a fresh run. |
| [DeepSeek-V3](https://yashb98.github.io/deepseek-v3-paged-attention.html) | **38/38 workloads** beat NVIDIA’s B200 scoring baseline. My CUDA prefill kernel ran in 69.089 µs (geometric mean). |

The SGLang result measures operator-update time. Five PRs merged into the [development fork](https://yashb98.github.io/contributions.html#sglang-live-update).

**[llm-inference-benchmarks](https://github.com/yashb98/llm-inference-benchmarks)** · I served Qwen3-VL-8B on one GB10 and measured 636 attempts across 11 settings. [Compare the runs](https://yashb98.github.io/vllm-gb10.html#results), [verify the timings offline](https://github.com/yashb98/llm-inference-benchmarks#verify-the-measurements-on-a-laptop) or [run the client](https://github.com/yashb98/llm-inference-benchmarks/blob/main/docs/live-run.md) on your own screenshots.

### GPU kernels and compilers

- [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2039) · **1.03–1.86× faster** across eight 4-bit GEMM cases after changing kernel dispatch on GB10.
- [TorchDynamo](https://yashb98.github.io/writing/torchdynamo.html) · **Four changes on PyTorch main**, including a fix that stops compiled `set.pop()` calling `__hash__` twice.

<details>
<summary>Merged upstream work</summary>

- **GPU kernels** · bitsandbytes [GB10 dispatch](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2030), [4-bit SIMT](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2039) · Helion [FP8 matmul](https://github.com/pytorch/helion/pull/3415), [epilogue stores](https://github.com/pytorch/helion/pull/3963) (co-authored)
- **Compilers and numerics** · PyTorch [OrderedSet](https://github.com/pytorch/pytorch/commit/075742a095e63acf8bdb6e150f9b8209fc86d81e), [frozenset](https://github.com/pytorch/pytorch/commit/59f3b801525091f62616f715c49846175c74272d), [cached `set.pop()` hash](https://github.com/pytorch/pytorch/commit/45ac6d97ef6f213d22d8e36030bce6210a02bc6b), [dictionary views](https://github.com/pytorch/pytorch/commit/0df1b168e9701d5b9e52d6e3fb3daf0e945da1a2) · Triton CPU [FP fusion](https://github.com/triton-lang/triton-cpu/pull/345) · gfloat [Array API rounding](https://github.com/graphcore-research/gfloat/pull/69)
- **Tooling and docs** · ONNX [MatMul shape rules and regression tests](https://github.com/onnx/onnx/pull/8744) · PySyft [dataset retries](https://github.com/OpenMined/PySyft/pull/9618) · Liger-Kernel [Python version floor](https://github.com/linkedin/Liger-Kernel/pull/1332) · HAMi [release docs](https://github.com/Project-HAMi/website/pull/865)

</details>

<details>
<summary>More inference results, speech recognition and GB10 validation</summary>

- **Inference** · [SGLang graph scan reuse](https://github.com/Shunkangz/sglang/pull/11) cut mean update time from 13.03 to 11.40 ms in a separate GB10 test. All 6,024 greedy outputs matched. [Generation time](https://yashb98.github.io/contributions.html#sglang-patch-coverage) showed no clear improvement.
- **Speech recognition** · ESPnet [centered STFT fix](https://github.com/espnet/espnet/pull/7133) kept the FFT batched and reduced transcript mismatches from two to zero on both CPU and CUDA in the GB10 `mini_an4` check.
- **GB10 validation** · FlashInfer [MoE cache tests](https://github.com/flashinfer-ai/flashinfer/pull/4331#issuecomment-5196448225), [fork barrier tests](https://github.com/Kushagra7777/flashinfer/pull/1#issuecomment-5369567929) · HAMi-core [GPU limiter tests](https://github.com/Project-HAMi/HAMi-core/pull/353#issuecomment-6070927271)

</details>

<details>
<summary>Review and test contributions</summary>

MLflow [span flush review](https://github.com/mlflow/mlflow/pull/25260#issuecomment-5369246943) · PyTorch [three dictionary-view `repr()` cases](https://github.com/pytorch/pytorch/pull/202871#issuecomment-7627099489) included in [#202871](https://github.com/pytorch/pytorch/blob/669d446c43455c43e11ee529bc3de091ed105f79/test/dynamo/test_repr_protocol.py#L483-L508), which closed unmerged.

</details>
