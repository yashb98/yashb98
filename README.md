# Yash Bishnoi

I profile GPU workloads, reproduce kernel and compiler issues, and contribute fixes upstream.

[Portfolio](https://yashb98.github.io/) · [LinkedIn](https://www.linkedin.com/in/yash-bishnoi/)

## Merged upstream work

- **bitsandbytes** · Tuned GB10 dispatch for 4-bit GEMM. [Dispatch heuristic #2030](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2030) · [SIMT path #2039](https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2039)
- **PyTorch** · Fixed `torch.compile` behavior for `OrderedSet` and `frozenset`. [OrderedSet](https://github.com/pytorch/pytorch/commit/075742a095e63acf8bdb6e150f9b8209fc86d81e) · [frozenset](https://github.com/pytorch/pytorch/commit/59f3b801525091f62616f715c49846175c74272d)
- **Helion** · Added a GB10 FP8 matmul config and co-authored an output-store dimension fix. [FP8 #3415](https://github.com/pytorch/helion/pull/3415) · [Epilogue #3963](https://github.com/pytorch/helion/pull/3963)
- **Triton CPU** · Made CPU compilation honor the floating-point fusion setting. [#345](https://github.com/triton-lang/triton-cpu/pull/345)
- **gfloat** · Fixed low-precision rounding for Array API backends. [#69](https://github.com/graphcore-research/gfloat/pull/69)
- **PySyft** · Validated dataset inputs before copying so failed creation can be retried. [#9618](https://github.com/OpenMined/PySyft/pull/9618)
- **Liger-Kernel** · Declared the Python 3.10 minimum in package metadata. [#1332](https://github.com/linkedin/Liger-Kernel/pull/1332)
- **HAMi website** · Published v2.10.0 docs in English and Chinese and corrected GPU resource guidance. [#865](https://github.com/Project-HAMi/website/pull/865)
- **MLflow** · Flagged a missing span flush during review. The merged fix covers processor retirement. [Review on #25260](https://github.com/mlflow/mlflow/pull/25260#issuecomment-5369246943)

<details>
<summary>GB10 validation on merged PRs</summary>

- **FlashInfer** · Validated MoE kernel caching and a contributor-fork barrier fix on GB10. [Upstream test report](https://github.com/flashinfer-ai/flashinfer/pull/4331#issuecomment-5196448225) · [Fork test report](https://github.com/Kushagra7777/flashinfer/pull/1#issuecomment-5369567929)
- **HAMi-core** · Validated a GPU activity-reporting fix and reported remaining limiter behavior. [Test report on #353](https://github.com/Project-HAMi/HAMi-core/pull/353#issuecomment-6070927271)

</details>

## Projects

**BuildFromScratch** · Rebuilt SmolLM2 and Qwen3 in PyTorch and checked their logits against the references. [Repository](https://github.com/yashb98/BuildFromScratch) · [Merged result corrections](https://github.com/yashb98/BuildFromScratch/pull/5)

<details>
<summary>More project merges</summary>

- **Velox AI** · Improved voice transcription recovery, streaming text-to-speech and call tools. [#9](https://github.com/yashb98/Velox_AI/pull/9)
- **multi-agent-patterns** · Added field-level audit logs and escalation based on user corrections. [#1](https://github.com/yashb98/multi-agent-patterns/pull/1)
- **AgentForge Arena** · Added room, messaging and task API routes and tests. [#1](https://github.com/yashb98/agentforge-arena/pull/1)
- **DataMind** · Added tenant isolation and expanded the data platform's service stack. [#2](https://github.com/yashb98/DataMind/pull/2)
- **SoloQuest** · Implemented progression, achievements and goal tracking. [#3](https://github.com/yashb98/SoloQuest/pull/3)
- **AIEngine Hackathon** · Built RegBot's landing page and onboarding route. [#3](https://github.com/yashb98/AIEngine-Hackathon/pull/3)
- **AladdinCMS** · Built sign-in, registration and homepage screens. [#3](https://github.com/AladdinCMS/aladdincms/pull/3)
- **Foresight** · Built a predictive maintenance prototype with XGBoost and a React dashboard. [Repository](https://github.com/yashb98/Foresight) · [README merge](https://github.com/yashb98/Foresight/commit/ae80faaa9c468311f2607af3bb3326e04548e70d)
- **90 Days of ML** · Added a machine learning coursework notebook to the project collection. [Notebook merge](https://github.com/yashb98/90-days-of-ml/commit/dd26b1c234750e1293634e6b29294b81ff5de518)
- **University of Dundee web project** · Built responsive navigation and motorsport pages. [Merged branch](https://github.com/UniversityOfDundee-Computing/cw1-web-development-project-header/commit/7b04b5c05d2d0c7cd0082b33ce06c51ede6cc00b)

</details>
