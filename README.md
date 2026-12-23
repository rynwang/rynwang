![Hi, I’m Ryn Wang — a GPU chip, a double helix, a candlestick chart, and a self-driving car surround my name.](./banner.svg)

I'm a software engineer based in Shanghai, focused on **high-performance LLM inference**. I optimize kernels and inference systems for GPUs from Pascal to Blackwell.

I'm also interested in AI for Science, fintech, and autonomous driving.

#### Open source

- **[<img src="./icons/sglang.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;SGLang](https://github.com/sgl-project/sglang)** — Added Blackwell W8A8/W4A8 MoE support via `hpc_ops`, outperforming all other backends by [5–14%](https://github.com/sgl-project/sglang/pull/57991) on DeepSeek-V4-Flash and Qwen3.8.
- **[<img src="./icons/hpc-ops.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;hpc-ops](https://github.com/Tencent/hpc-ops)** — Optimized Blackwell MoE kernels, boosting DeepSeek-V4-Flash serving throughput by [11–43%](https://github.com/Tencent/hpc-ops/pull/109) with TP4.
- **[<img src="./icons/vllm-omni.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;vLLM-Omni](https://github.com/vllm-project/vllm-omni)** — Achieved a [2.56× end-to-end speedup](https://github.com/vllm-project/vllm-omni/pull/9447) for Qwen2.5-Omni with CUDA Graphs on an RTX 4080 SUPER.
- **[<img src="./icons/llama-cpp.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;llama.cpp](https://github.com/ggml-org/llama.cpp)** — Added [Blackwell MXFP4 few-row MMQ](https://github.com/ggml-org/llama.cpp/pull/34768) (up to 2.1× decode, +58% MoE) and tuned Pascal CUDA kernels for [8–18%](https://github.com/ggml-org/llama.cpp/pull/31352) faster prefill.
- **[<img src="./icons/fla.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;FLA](https://github.com/fla-org/flash-linear-attention)** — Reduced forward+backward peak GPU memory by [13–30%](https://github.com/fla-org/flash-linear-attention/pulls?q=is%3Apr+is%3Amerged+author%3Arynwang) across 7 linear-attention operators with bitwise-identical outputs.
- **[<img src="./icons/openstereo.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;OpenStereo](https://github.com/XiandaGuo/OpenStereo)** — Built the TensorRT deployment pipeline for real-time stereo matching.
- **[<img src="./icons/trackers.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;Trackers](https://github.com/roboflow/trackers)** — Batched Kalman updates to increase CPU tracking throughput by [31% for ByteTrack and 42% for SORT](https://github.com/roboflow/trackers/pull/657).

#### Also contributed to

- **LLM** — [<img src="./icons/flashinfer.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;FlashInfer](https://github.com/flashinfer-ai/flashinfer)
  · [<img src="./icons/llm-d.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;llm-d](https://github.com/llm-d/llm-d-router)
- **AI for Science** — [<img src="./icons/rdkit.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;RDKit](https://github.com/rdkit/rdkit)
  · [<img src="./icons/anndata.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;AnnData](https://github.com/scverse/anndata)
  · [<img src="./icons/pyscf.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;PySCF](https://github.com/pyscf/pyscf)
  · [<img src="./icons/cvxpy.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;CVXPY](https://github.com/cvxpy/cvxpy)
  · [<img src="./icons/sympy.svg" width="18" height="18" align="absmiddle" alt="">&nbsp;SymPy](https://github.com/sympy/sympy)
