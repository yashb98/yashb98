I profile GPU workloads, reproduce kernel and compiler issues, and contribute fixes upstream.

**Kernel benchmark** · [DeepSeek-V3 paged attention timeline](https://yashb98.github.io/deepseek-v3-paged-attention.html) · NVIDIA SOL-ExecBench #228 on B200, 0.953071 SOL, 69.089 µs geometric mean, all 38 workloads ahead of the scoring baseline.

**Inference** · SGLang [CUDA graph live updates](https://yashb98.github.io/contributions.html#sglang-live-update) · Five PRs merged in the development fork. [Reading the allocation counter directly](https://github.com/Shunkangz/sglang/pull/15) cut median time for 100 GB10 operator updates by 74.7% (35.94 → 9.09 s, ten input shapes). [Graph scan reuse](https://github.com/Shunkangz/sglang/pull/11) cut mean update time by 12.48% in a separate test, with all 6,024 greedy outputs matching.

**Serving benchmark** · [vLLM on GB10](https://yashb98.github.io/#gb10-inference) · 636 attempts across 11 settings. At 896 px in BF16, concurrency 1 → 4 raised throughput from 0.808 to 2.249 correct clicks/s, with 52/64 correct in both runs and p95 rising from 1.02 to 1.60 s.

### Merged upstream work

- **Speech recognition** · ESPnet [centered STFT fix](https://github.com/espnet/espnet/pull/7133) matched batched and single-utterance decoding in the mini_an4 check, with transcript mismatches dropping from 2 to 0 on both CPU and CUDA on GB10.
- **GPU kernels** · bitsandbytes [GB10 dispatch](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2030), [4-bit SIMT](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2039) · Helion [FP8 matmul](https://github.com/pytorch/helion/pull/3415), [epilogue stores](https://github.com/pytorch/helion/pull/3963) (co-authored)
- **Compilers and numerics** · PyTorch [OrderedSet](https://github.com/pytorch/pytorch/commit/075742a095e63acf8bdb6e150f9b8209fc86d81e), [frozenset](https://github.com/pytorch/pytorch/commit/59f3b801525091f62616f715c49846175c74272d), [cached `set.pop()` hash](https://github.com/pytorch/pytorch/commit/45ac6d97ef6f213d22d8e36030bce6210a02bc6b), [dictionary views](https://github.com/pytorch/pytorch/commit/0df1b168e9701d5b9e52d6e3fb3daf0e945da1a2) · Triton CPU [FP fusion](https://github.com/triton-lang/triton-cpu/pull/345) · gfloat [Array API rounding](https://github.com/graphcore-research/gfloat/pull/69)
- **Tooling and docs** · ONNX [MatMul shape rules and regression tests](https://github.com/onnx/onnx/pull/8744) · PySyft [dataset retries](https://github.com/OpenMined/PySyft/pull/9618) · Liger-Kernel [Python version floor](https://github.com/linkedin/Liger-Kernel/pull/1332) · HAMi [release docs](https://github.com/Project-HAMi/website/pull/865)

**Review and testing** · MLflow [span flush review](https://github.com/mlflow/mlflow/pull/25260#issuecomment-5369246943) · PyTorch [three dictionary-view `repr()` cases](https://github.com/pytorch/pytorch/pull/202871#issuecomment-7627099489) included in [#202871](https://github.com/pytorch/pytorch/blob/669d446c43455c43e11ee529bc3de091ed105f79/test/dynamo/test_repr_protocol.py#L483-L508), which closed unmerged.

<details>
<summary>GB10 validation</summary>

FlashInfer [MoE cache tests](https://github.com/flashinfer-ai/flashinfer/pull/4331#issuecomment-5196448225), [fork barrier tests](https://github.com/Kushagra7777/flashinfer/pull/1#issuecomment-5369567929) · HAMi-core [GPU limiter tests](https://github.com/Project-HAMi/HAMi-core/pull/353#issuecomment-6070927271)

</details>

[Portfolio](https://yashb98.github.io/) · [LinkedIn](https://www.linkedin.com/in/yash-bishnoi/)
