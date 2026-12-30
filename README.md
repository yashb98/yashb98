**LLM Inference Engineer** · Glasgow, UK

I optimise CUDA graph updates in SGLang, measure how long people wait for vLLM responses and debug failures across GPUs. I’m open to full-time inference roles and research collaborations on LLM serving.

[Portfolio](https://yashb98.github.io/) · [Technical writing](https://yashb98.github.io/writing/) · [CV (PDF)](https://yashb98.github.io/assets/Yash_Bishnoi_CV.pdf) · [Email](mailto:bishnoiyash274@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yash-bishnoi/)

### Selected inference results

- [SGLang](https://yashb98.github.io/writing/allocation-counter.html) · Reading one CUDA counter directly cut the median time for 100 operator updates by **74.7%** on GB10, from 35.94 to 9.09 s. [Patch #15](https://github.com/Shunkangz/sglang/pull/15) merged into the development fork.
- [vLLM](https://yashb98.github.io/vllm-gb10.html#results) · Four concurrent requests delivered **2.8× as many correct clicks per second** as one. Both runs scored 52/64, while p95 completion time rose from 1.02 to 1.60 s (BF16, 896 px).
- [Multi-GPU debugging](https://yashb98.github.io/writing/stale-cuda-graphs.html) · On **two H200s**, a saved graph returned the old token at all seven positions after a code change. My [local prototype](https://github.com/sgl-project/sglang/issues/55337#issuecomment-7444330887) made both GPUs rebuild the graph and match a fresh run.
- [DeepSeek-V3](https://yashb98.github.io/deepseek-v3-paged-attention.html) · My CUDA prefill kernel beat NVIDIA’s B200 scoring baseline on **38/38 workloads** in SOL-ExecBench task #228.

### Selected technical writing

**[Why search the same CUDA graph twice?](https://yashb98.github.io/writing/one-less-graph-scan.html)** In a separate [SGLang experiment](https://github.com/Shunkangz/sglang/pull/11), reusing a search cut mean update time by 12.48%. All 6,024 repeated outputs matched. Could I claim faster text generation?

<a href="https://yashb98.github.io/writing/one-less-graph-scan.html#did-it-make-the-model-answer-faster"><img src="https://yashb98.github.io/assets/notebook/one-less-graph-scan-3.png" width="560" alt="Update time fell from 13.03 to 11.40 ms. The interval for the change in generation time spanned zero, so I couldn’t establish a speedup."></a>

- [When the right GPU timing leads to the wrong decision](https://yashb98.github.io/writing/graph-timings.html) · Why one worker should ignore timings from two. [SGLang fork #16](https://github.com/Shunkangz/sglang/pull/16)
- [One CUDA counter, two full memory reports](https://yashb98.github.io/writing/allocation-counter.html) · Why I needed a memory check to fail on call 33.
- [When a CUDA graph keeps running yesterday’s code](https://yashb98.github.io/writing/stale-cuda-graphs.html) · How I separated stale code from a test that changed its own answers.

### vLLM serving benchmark

I served Qwen3-VL-8B on one GB10 and recorded **636 attempts across 11 settings**. [Choose a latency budget](https://yashb98.github.io/vllm-gb10.html#budget) to see how many requests finished in time.

[Benchmark repository](https://github.com/yashb98/llm-inference-benchmarks) · [Verify timings offline](https://github.com/yashb98/llm-inference-benchmarks#verify-the-measurements-on-a-laptop) · [Run your own workload](https://github.com/yashb98/llm-inference-benchmarks/blob/main/docs/live-run.md)

### Merged upstream

- [bitsandbytes](https://yashb98.github.io/writing/4bit-gemm.html) · I changed how the library chooses between existing 4-bit kernels. Eight GB10 cases ran **1.03–1.86× faster**. [CUDA dispatch change](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2039)
- [PyTorch](https://yashb98.github.io/writing/torchdynamo.html) · Four changes on main, including a [cached hash fix](https://github.com/pytorch/pytorch/commit/45ac6d97ef6f213d22d8e36030bce6210a02bc6b) that stops compiled `set.pop()` calling user code twice.
- [ESPnet](https://github.com/espnet/espnet/pull/7133) · I kept speech processing batched while respecting each clip’s true length. Transcript mismatches fell from two to zero on CPU and CUDA in the `mini_an4` check.

<details>
<summary>More upstream work in kernels, compilers and tooling</summary>

- **GPU kernels** · bitsandbytes [GB10 dispatch](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2030) · Helion [FP8 matmul](https://github.com/pytorch/helion/pull/3415), [epilogue stores](https://github.com/pytorch/helion/pull/3963) (co-authored)
- **Compilers and numerics** · PyTorch [OrderedSet](https://github.com/pytorch/pytorch/commit/075742a095e63acf8bdb6e150f9b8209fc86d81e), [frozenset](https://github.com/pytorch/pytorch/commit/59f3b801525091f62616f715c49846175c74272d), [dictionary views](https://github.com/pytorch/pytorch/commit/0df1b168e9701d5b9e52d6e3fb3daf0e945da1a2) · Triton CPU [FP fusion](https://github.com/triton-lang/triton-cpu/pull/345) · gfloat [Array API rounding](https://github.com/graphcore-research/gfloat/pull/69)
- **Tooling and docs** · ONNX [MatMul shape rules and regression tests](https://github.com/onnx/onnx/pull/8744) · PySyft [dataset retries](https://github.com/OpenMined/PySyft/pull/9618) · Liger-Kernel [Python version floor](https://github.com/linkedin/Liger-Kernel/pull/1332) · HAMi [release docs](https://github.com/Project-HAMi/website/pull/865)

</details>

<details>
<summary>Development branches, reviews and tests</summary>

- **SGLang** · [Six PRs merged in the development fork](https://yashb98.github.io/contributions.html#sglang-live-update). Five went into the CUDA graph live-update branch and [#16](https://yashb98.github.io/contributions.html#sglang-timing-profile) into the separate cost policy branch. On two L4s, I reproduced a rollback failure and wrote a [regression test](https://github.com/Shunkangz/sglang/pull/8) for the maintainer’s fix. [Graph scan measurements](https://yashb98.github.io/contributions.html#sglang-patch-coverage)
- **GB10 validation** · FlashInfer [MoE cache tests](https://github.com/flashinfer-ai/flashinfer/pull/4331#issuecomment-5196448225), [fork barrier tests](https://github.com/Kushagra7777/flashinfer/pull/1#issuecomment-5369567929) · HAMi-core [GPU limiter tests](https://github.com/Project-HAMi/HAMi-core/pull/353#issuecomment-6070927271)
- **Reviews** · MLflow [span flush review](https://github.com/mlflow/mlflow/pull/25260#issuecomment-5369246943) · PyTorch [three dictionary-view `repr()` cases](https://github.com/pytorch/pytorch/pull/202871#issuecomment-7627099489) included in [#202871](https://github.com/pytorch/pytorch/blob/669d446c43455c43e11ee529bc3de091ed105f79/test/dynamo/test_repr_protocol.py#L483-L508), which closed unmerged.

</details>
