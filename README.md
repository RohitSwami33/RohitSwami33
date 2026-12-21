# Rohit Swami

**AI Systems & Inference Engineer** — C++/ARM64 NEON, Rust, Apple MLX/Metal, Voice AI, and constrained-hardware LLM post-training.

B.E. in AI & Data Science @ SIES GST, Mumbai (Expected May 2028 · CGPA 9.5/10 · Sem IV SGPA 10.0/10) · Navi Mumbai, India  
[Email](mailto:rohitswami537@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rohitswami33) · [X](https://x.com/Zoro3008) · [Resume (PDF)](https://drive.google.com/file/d/1tIRk5HcmLFSrLT4M_s07TIm16jdKqxEJ/view?usp=sharing) · [arXiv:2608.15407](https://arxiv.org/abs/2608.15407) · [Zenodo:25468248](https://doi.org/10.5281/zenodo.25468248)

---

## Open-Source Contributions

- **[`ggml-org/llama.cpp` (PR #34425)](https://github.com/ggml-org/llama.cpp/pull/34425):** Implemented ARM64 NEON F16×F32 `vec_dot` and `llamafile` SGEMM paths with F32 accumulation. Independently benchmarked by the issue reporter on Oracle Ampere Neoverse-N1: **+155–170% GEMM** (`13 → 35 GFLOPS`), **+39% matvec**, and **2.3× end-to-end speedup** (`237 s → 105 s` on Granite-Docling `mmproj`), with **3,081/3,081 `MUL_MAT` tests passing**.
- **[`itsflownium/mercury-hermes-rust-rewrite` (24 merged Rust PRs)](https://github.com/itsflownium/mercury-hermes-rust-rewrite/pulls?q=is%3Apr+author%3ARohitSwami33+is%3Amerged):** Community Iced/Rust rewrite of Hermes Agent — merged PRs across engine, gateway, and session/library RPCs (MCP OAuth SSRF/DNS/redirect hardening, sealed HTTP MCP server store, plugin hub/config merging, subagent/turn-control verbs, TLS/auth guards).
- **[`k2-fsa/sherpa-onnx` (PR #4493, merged; ref #4492)](https://github.com/k2-fsa/sherpa-onnx/pull/4493):** Scoped a Cohere Transcribe v2 auto-language fix inside the C++ core with zero ABI/binding breakages across 12 language bindings.
- **[`pipecat-ai/pipecat` (PR #7362, fixes #7306)](https://github.com/pipecat-ai/pipecat/pull/7362):** Fixed premature voice turn-splitting with a bounded hold (~1.2 s max vs. 5 s timeout), verified by the issue reporter on live call data (`0.585–0.77 s` late finals) and production `GeminiSTTService` transfer calls.

---

## Selected Systems & Research

- **Offline Qwen3.5-4B & ARM64 Inference Kernels ([`LLM`](https://github.com/RohitSwami33/LLM) · [doi:10.5281/zenodo.25468248](https://doi.org/10.5281/zenodo.25468248)):** First-author preprint — post-trained Qwen3.5-4B via QLoRA SFT + ORPO on a single 12 GB GPU; across 1,492 matched NVIDIA L4 items (6,144-token limit), GSM8K rose **73.00% → 87.75%** (400 items) and MMLU-Pro CS **38.67% → 66.67%** (75 items), honestly documenting trade-offs on IFEval (`84.00% → 71.50%`, 200 items) and TruthfulQA MC2 (`48.87% → 44.77%`, 817 items). Added a fused scalar-gate NEON Gated DeltaNet kernel in vendored `llama.cpp` `ops.cpp` (`143.8 → 70.2 µs`, **30/30 `test-backend-ops`** passing), benchmarked single-thread `q4_0×q8_0` SDOT microkernels (`3.96 → 90.0` vs. `92.8 GFLOP/s` `ggml` ceiling), re-quantized into a zero-K-quant `Q4_0`/`Q8_0` KleidiAI mix (`8,023 → 2,692 MiB`), and wired `Q4_0` K / `Q8_0` V + Hadamard `attn_rot` in an offline Android Kotlin/JNI app (verified on ARM64 emulator).
- **Local MoE Serving, Weight Editing & Desktop Grounding:** Patched `Strata` (local Metal engine) for 16 GB Apple Silicon SSD expert streaming (fixed BF16 `ple_conv1d` read-as-F16 bug in `window.cpp` + `MTLGPUFamilyMetal4` / MSL 4.1 compile shims in `mtl_rt.mm` for pre-macOS 26 SDKs; **18/18 parity tests**), serving 2-bit 72B MoE with DFlash2 at **4.5–4.9 tok/s** (vs. `0.55–1.11` CPU `llama.cpp`) while documenting where `DSpine` trailed AR (`17.8` vs. `21.4 tok/s`). Built a standalone C tool (`libggml-base`) for residual-stream directional editing across 42 quantized GGUF tensors (`3/12 → 0/12` refusals, coherence preserved). Paired `cua-driver` (Rust MCP) with local `UI-TARS-2B-MLX-4bit` across 300+ dry-run benchmarks (`7.68 s → 2.33 s` median, `16/16` coordinate parity, ~960 MB RSS).
- **Chameleon ([`Chameleon-cybersecurity-ml`](https://github.com/RohitSwami33/Chameleon-cybersecurity-ml) · [arXiv:2608.15407](https://arxiv.org/abs/2608.15407)):** First author (under review at Elsevier) — adaptive edge honeypot pairing a PyTorch BiLSTM classifier (99.61% accuracy, ~2 ms CPU) with 4-bit quantized Qwen3.5 on Apple MLX (~4.5 ms mean cascade latency, zero cloud leakage), evaluated across 30-seed paired Wilcoxon / Cohen's *d* benchmarks with 5,000-payload LoRA fine-tuning.
- **BenefitIQ (Contract, Reliance General Insurance):** Sole backend architect for a 44-stage Excel ingestion/validation pipeline on GCP + PostgreSQL, containerized FastAPI/Docker/Redis microservices serving 4 insurance ML modules + a Monte Carlo layer, and an internal GenAI assistant with input/output prompt-injection guardrails.
- **VoicePolish ([`VoicePolishh`](https://github.com/RohitSwami33/VoicePolishh)):** Offline Android dictation running bundled Qwen3-ASR 0.6B INT8 via `sherpa-onnx` + system-wide Accessibility Services cursor insertion + Cloudflare Workers / Hono.js polish layer (~1.16 s local latency).
- **NSE Alpha RL ([`nse-alpha-rl`](https://github.com/RohitSwami33/nse-alpha-rl)):** Chronological NIFTY-500 intraday forecasting and cost-aware RL trading pipeline (4.38M hourly bars, 548k news items, strict out-of-sample splits, paper trading only).

---

## Tech Stack & Highlights

- **Languages:** Python, C/C++, Rust, Kotlin, TypeScript, SQL
- **Inference & On-Device AI:** `llama.cpp`, ARM64 NEON/SIMD, KleidiAI, Apple MLX/Metal, `sherpa-onnx`, Pipecat, GGUF Quantization, Speculative Decoding
- **ML & Post-Training:** PyTorch, LoRA/QLoRA, SFT, ORPO, DPO, GRPO, LightGBM, Reinforcement Learning (SAC, PPO, CEM)
- **Backend & Infra:** FastAPI, PostgreSQL, Redis, Docker, GCP, Cloudflare Workers, GitHub Actions, Git
- **Achievements:** Winner, Best Project in Fintech & Open Innovation ([FinManage](https://github.com/RohitSwami33/Finmanage)) & top-scoring team in the Mumbai round (28/30) at GDG AI Hackathon 2.0 (Mumbai × Pune); Winner & Best CTO at Bizence Startup Competition (48-hour Next.js + FastAPI MVP).

---

*Open to remote internships in AI Systems, Inference / Serving, Voice AI, or Rust / Backend Engineering.*
