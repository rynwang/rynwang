![Ryn Wang — CUDA kernels and LLM serving. A router sends each token to two of four experts and combines their outputs.](./moe.svg)

I'm Ryn, a software engineer at Tencent in Shanghai. I work on GPU inference, from tuning quantized kernels on Pascal to serving mixture-of-experts models on Blackwell.

### Inference on NVIDIA GPUs

**[hpc-ops](https://github.com/Tencent/hpc-ops/pull/109) · Fused MoE on Blackwell**

I extended the SM120 MXFP8 kernels to support arbitrary top‑k and up to 512 local experts, then tuned routing and GEMMs. In [vLLM serving benchmarks](https://github.com/Tencent/hpc-ops/pull/109) on 4× RTX PRO 5000, output throughput rose **11–43%** for DeepSeek-V4-Flash and **9–24%** for Qwen3.8-Flash-Next-FP8 over the default backends.

**[vLLM-Omni](https://github.com/vllm-project/vllm-omni/pull/9447) · Speech generation**

Enabling CUDA Graphs by default for the Qwen2.5-Omni talker cut end-to-end latency from **14.12 s to 5.51 s** per request on one RTX 4080 SUPER. I also [isolated seeded Qwen3-TTS requests](https://github.com/vllm-project/vllm-omni/pull/9937) so the same input and seed produced byte-identical audio with eight concurrent clients.

**[llama.cpp](https://github.com/ggml-org/llama.cpp/pull/31352) · Quantized matmul on Pascal**

I doubled the row tile size for selected DP4A kernels. On a GTX 1080 Ti with 512-token prompts, prefill throughput improved **8–18%** across the 11 quantization formats I tuned.

**In review:** [SM120 MoE backend for vLLM](https://github.com/vllm-project/vllm/pull/64464) · [MXFP4 matmul for small batches in llama.cpp](https://github.com/ggml-org/llama.cpp/pull/34768)

### Vision and numerical computing

- **[OpenStereo](https://github.com/XiandaGuo/OpenStereo/pull/214)** — Built the [TensorRT deployment pipeline](https://github.com/XiandaGuo/OpenStereo/pull/110) and sped up LightStereo-S inference on KITTI by roughly **25–30%** with CUDA Graphs.
- **[Trackers](https://github.com/roboflow/trackers/pull/657)** — Batched Kalman updates improved CPU tracking throughput by **30.7%** for ByteTrack and **41.6%** for SORT on MOT17-val, with identical track IDs and boxes.
- **[CVXPY](https://github.com/cvxpy/cvxpy/pull/3601)** — Using pivoted Cholesky for dense PSD checks cut compilation time for a 400-variable portfolio optimization problem from **1.13 s to 181 ms**.

<details>
<summary>Other contributions</summary>

- [vLLM-Omni](https://github.com/vllm-project/vllm-omni/pull/10048) — Cached VoxCPM2 decode-graph state in the scheduler.
- [SymPy](https://github.com/sympy/sympy/pull/31012) — Preserved function arguments in elementwise derivatives and fixed [Hadamard product differentiation](https://github.com/sympy/sympy/pull/31013).
- [RDKit](https://github.com/rdkit/rdkit/pull/9929) — Fixed cache-dependent fingerprints and a [race in multithreaded molecule loading](https://github.com/rdkit/rdkit/pull/9949).
- [AnnData](https://github.com/scverse/anndata/pull/2742) — Kept sparse list indexing out of core for disk-backed datasets.
- [PySCF](https://github.com/pyscf/pyscf/pull/3614) — Fixed selected-CI initial guesses and [ghost atom handling](https://github.com/pyscf/pyscf/pull/3613).
- [CleanYourTV](https://github.com/Gathin23/cleanyourtv/pull/3177) — Tested a reversible setup for a Hisense Android TV and documented [switching launchers](https://github.com/Gathin23/cleanyourtv/pull/1399).

</details>

Outside of inference, I'm interested in fintech and autonomous driving.
