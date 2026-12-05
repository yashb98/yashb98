I profile GPU workloads, reproduce kernel and compiler issues, and contribute fixes upstream.

### Recent benchmark

Compared one and two NVIDIA L4 GPUs for Qwen3-0.6B fine-tuning with PyTorch DDP and NCCL. At the same global batch size, two GPUs raised input throughput from 2,105 to 2,330 tokens/s across 12 timed steps on one node. [Benchmark details](https://yashb98.github.io/#nccl-scaling)

### Merged upstream work

- **GPU kernels** · bitsandbytes [GB10 dispatch](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2030), [4-bit SIMT](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2039) · Helion [FP8 matmul](https://github.com/pytorch/helion/pull/3415), [epilogue stores](https://github.com/pytorch/helion/pull/3963)
- **Compilers and numerics** · PyTorch [OrderedSet](https://github.com/pytorch/pytorch/commit/075742a095e63acf8bdb6e150f9b8209fc86d81e), [frozenset](https://github.com/pytorch/pytorch/commit/59f3b801525091f62616f715c49846175c74272d) · Triton CPU [FP fusion](https://github.com/triton-lang/triton-cpu/pull/345) · gfloat [Array API rounding](https://github.com/graphcore-research/gfloat/pull/69)
- **Tooling and docs** · ONNX [MatMul shape rules and regression tests](https://github.com/onnx/onnx/pull/8744) · PySyft [dataset retries](https://github.com/OpenMined/PySyft/pull/9618) · Liger-Kernel [Python version floor](https://github.com/linkedin/Liger-Kernel/pull/1332) · HAMi [release docs](https://github.com/Project-HAMi/website/pull/865) · MLflow [span flush review](https://github.com/mlflow/mlflow/pull/25260#issuecomment-5369246943)

<details>
<summary>GB10 validation</summary>

FlashInfer [MoE cache tests](https://github.com/flashinfer-ai/flashinfer/pull/4331#issuecomment-5196448225), [fork barrier tests](https://github.com/Kushagra7777/flashinfer/pull/1#issuecomment-5369567929) · HAMi-core [GPU limiter tests](https://github.com/Project-HAMi/HAMi-core/pull/353#issuecomment-6070927271)

</details>

[Portfolio](https://yashb98.github.io/) · [LinkedIn](https://www.linkedin.com/in/yash-bishnoi/)
