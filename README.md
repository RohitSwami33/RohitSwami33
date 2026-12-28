# Rohit Swami

**AI Systems & Inference Engineer** — C++/ARM64 NEON, Rust, Apple MLX/Metal, Voice AI, and constrained-hardware LLM post-training.

B.E. in AI & Data Science @ SIES GST, Mumbai (Expected May 2028 · CGPA 9.5/10 · Sem IV SGPA 10.0/10) · Navi Mumbai, India  
[Email](mailto:rohitswami537@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rohitswami33) · [X](https://x.com/Zoro3008) · [Resume (PDF)](https://drive.google.com/file/d/1tIRk5HcmLFSrLT4M_s07TIm16jdKqxEJ/view?usp=sharing)

---

## Publications & Preprints

- **Chameleon ([arXiv:2608.15407](https://arxiv.org/abs/2608.15407), under review at Elsevier) · [Code](https://github.com/RohitSwami33/Chameleon-cybersecurity-ml):** First-author adaptive edge honeypot pairing a PyTorch BiLSTM classifier (99.61% accuracy, ~2 ms CPU) with a 4-bit quantized local LLM on Apple MLX — 99.97% end-to-end detection over 1,000+ attack sessions (~4.5 ms mean latency, zero cloud leakage).
- **Offline Qwen3.5-4B Post-Training ([doi:10.5281/zenodo.25468248](https://doi.org/10.5281/zenodo.25468248)) · [Code](https://github.com/RohitSwami33/LLM):** First-author preprint post-training Qwen3.5-4B on one 12 GB GPU; across 1,492 matched NVIDIA L4 items, GSM8K rose **73.00% → 87.75%** and MMLU-Pro CS **38.67% → 66.67%**, with honest trade-offs on IFEval (`84.00% → 71.50%`) and TruthfulQA MC2 (`48.87% → 44.77%`).

---

## Open-Source Contributions

- **[`ggml-org/llama.cpp` (PR #34425)](https://github.com/ggml-org/llama.cpp/pull/34425):** Implemented ARM64 NEON F16×F32 `vec_dot` and `llamafile` SGEMM paths with F32 accumulation. Independently benchmarked by the issue reporter on Oracle Ampere Neoverse-N1: **+155–170% GEMM** (`13 → 35 GFLOPS`), **+39% matvec**, and **2.3× end-to-end speedup** (`237 s → 105 s` on Granite-Docling `mmproj`), with **3,341/3,341 tests passing on `master`**.
- **[`itsflownium/mercury-hermes-rust-rewrite` (24 merged Rust PRs)](https://github.com/itsflownium/mercury-hermes-rust-rewrite/pulls?q=is%3Apr+author%3ARohitSwami33+is%3Amerged):** Community Iced/Rust rewrite of Hermes Agent — merged PRs across engine, gateway, and session/library RPCs (MCP OAuth SSRF/DNS/redirect hardening, sealed HTTP MCP server store, plugin hub/config merging, subagent/turn-control verbs, TLS/auth guards).
- **[`k2-fsa/sherpa-onnx` (PR #4493, merged; ref #4492)](https://github.com/k2-fsa/sherpa-onnx/pull/4493):** Scoped a Cohere Transcribe v2 auto-language fix inside the C++ core with zero ABI/binding breakages across 12 language bindings.
- **[`lymvista/DeskDive` (PR #390, merged into `main` via #407)](https://github.com/lymvista/DeskDive/pull/390):** Fixed Rust v0.3→v1 config migration (`migrate.rs`) and runtime settings persistence by lifting legacy motor grounding keys into `[control]` with TOML formatting preserved (`64/64` suite tests, independently verified across 34 configs on Windows 11 & Ubuntu/WSL).
- **[`pipecat-ai/pipecat` (PR #7362, fixes #7306)](https://github.com/pipecat-ai/pipecat/pull/7362):** Fixed premature voice turn-splitting with a bounded hold (~1.2 s max vs. 5 s timeout), verified by the issue reporter on live call data (`0.585–0.77 s` late finals) and production `GeminiSTTService` transfer calls.

---

## Selected Systems & Research

- **Offline Android LLM Inference & ARM64 Kernels ([`LLM`](https://github.com/RohitSwami33/LLM) · [`ai-systems-benchmarks`](https://github.com/RohitSwami33/ai-systems-benchmarks/tree/main/arm64-neon-microkernel)):** Cut Gated DeltaNet layer-step latency **2×** (`143.8 → 70.2 µs`, 30/30 tests passing) with a fused ARM64 NEON kernel, reached **97% of `ggml`'s throughput ceiling** in a hand-written integer matmul microkernel race (`3.96 → 90.0` vs. `92.8 GFLOP/s`), shrank Qwen3.5-4B **66%** (`8,023 → 2,692 MiB`) into a mobile-accelerated 4-bit/8-bit mix, and integrated quantized KV cache compression into an offline Android app (verified on ARM64 emulator).
- **Local MoE Serving, Weight Editing & Desktop Grounding ([`ai-systems-benchmarks`](https://github.com/RohitSwami33/ai-systems-benchmarks)):** Fixed Metal compatibility and precision bugs in a local Apple Silicon inference engine (18/18 parity tests) to stream a 2-bit 72B MoE model from SSD at **4.5–4.9 tok/s** (vs. `0.55–1.11` CPU `llama.cpp`), while honestly reporting where speculative decoding ran slower than autoregressive decoding (`17.8` vs. `21.4 tok/s`). Built a standalone C tool for directional weight editing across 42 quantized tensors (`3/12 → 0/12` refusals, coherence preserved). Paired a Rust MCP desktop driver with a local 2B vision model across 300+ dry-run benchmarks, cutting grounding latency **70%** (`7.68 s → 2.33 s` median, `16/16` coordinate parity, ~960 MB RSS).
- **Chameleon ([`Chameleon-cybersecurity-ml`](https://github.com/RohitSwami33/Chameleon-cybersecurity-ml) · [arXiv:2608.15407](https://arxiv.org/abs/2608.15407)):** Adaptive edge honeypot evaluated across 30-seed paired Wilcoxon / Cohen's *d* benchmarks with 5,000-payload LoRA fine-tuning (BiLSTM classifier: **99.61% accuracy**, ~2 ms CPU; full cascade: **99.97% detection** over 1,000+ attack sessions, ~4.5 ms mean latency).
- **BenefitIQ (Contract, Reliance General Insurance):** Sole backend architect for a 44-stage Excel ingestion/validation pipeline on GCP + PostgreSQL, containerized FastAPI/Docker/Redis microservices serving 4 insurance ML modules + a Monte Carlo layer, and an internal GenAI assistant with input/output prompt-injection guardrails.
- **VoicePolish ([`VoicePolishh`](https://github.com/RohitSwami33/VoicePolishh)):** Offline Android dictation running bundled Qwen3-ASR 0.6B INT8 via `sherpa-onnx` + system-wide Accessibility Services cursor insertion + Cloudflare Workers / Hono.js polish layer (~1.16 s local latency).
- **NSE Alpha RL ([`nse-alpha-rl`](https://github.com/RohitSwami33/nse-alpha-rl)):** Chronological NIFTY-500 intraday forecasting and cost-aware RL trading pipeline (4.38M hourly bars, 548k news items, strict out-of-sample splits, paper trading only).

---

## Full-Stack & Product Engineering

- **BenefitIQ ([`BenefitIQ-v2`](https://github.com/RohitSwami33/BenefitIQ-v2) · Contract, Reliance General Insurance):** Sole full-stack & backend architect for an institutional corporate health insurance analytics platform (`FastAPI` + `React/Vite` + `Supabase/PostgreSQL` + `Redis` + `GCP`). Built a 44-stage parallel ingestion pipeline mapping 174 IRDAI F15 parameters to 47 derived KPIs with REST/SSE streaming, 4 containerized ML engines, and an in-pipeline LLM prompt-injection firewall.
- **FinManage ([`Finmanage`](https://github.com/RohitSwami33/Finmanage) · GDG AI Hackathon 2.0 Winner):** Full-stack multi-agent fintech platform built with `Next.js 14 (App Router)`, `TypeScript`, `TailwindCSS`, `Firebase Auth/Firestore`, `Three.js`, `D3.js`, and `LangGraph` ReAct agents (5-persona AI Council with 3-tier LLM failover + Telegram Bot API), Dockerized for GCP Cloud Run.
- **WariMesh ([`Warimesh`](https://github.com/RohitSwami33/Warimesh)):** Offline-first multi-hop Bluetooth Low Energy (BLE) emergency alert app (`Flutter`, `SQLite`, compact 13-byte BLE advertising packets) with opportunistic syncing to a `Supabase Realtime` WebSocket live web dashboard (<1 s rendering).
- **Chatty ([`chatApp`](https://github.com/RohitSwami33/chatApp)) & Web Builds ([`Event-Ease`](https://github.com/RohitSwami33/Event-Ease) · [`chess-site`](https://github.com/RohitSwami33/chess-site)):** Real-time MERN messaging app (`MongoDB`, `Express`, `React`, `Node.js`, `Socket.io`, JWT + bcrypt, sub-100 ms delivery), full-stack college tech-fest registration & admin portal, and real-time multiplayer chess on Vercel.

---

## Tech Stack & Highlights

- **Languages:** Python, JavaScript, TypeScript, C/C++, Rust, Kotlin, Dart, SQL
- **Frontend & Full-Stack:** Next.js 14, React, Vite, TailwindCSS, Node.js, Express, Socket.io, Supabase, MongoDB, Firebase, Three.js, D3.js
- **Inference & On-Device AI:** `llama.cpp`, ARM64 NEON/SIMD, KleidiAI, Apple MLX/Metal, `sherpa-onnx`, Pipecat, GGUF Quantization, Speculative Decoding
- **ML & Post-Training:** PyTorch, LoRA/QLoRA, SFT, ORPO, DPO, GRPO, LightGBM, Reinforcement Learning (SAC, PPO, CEM)
- **Backend & Infra:** FastAPI, PostgreSQL, Redis, Docker, GCP, Cloudflare Workers, GitHub Actions, Git
- **Achievements:** Winner, Best Project in Fintech & Open Innovation ([FinManage](https://github.com/RohitSwami33/Finmanage)) & top-scoring team in the Mumbai round (28/30) at GDG AI Hackathon 2.0 (Mumbai × Pune); Winner & Best CTO at Bizence Startup Competition (48-hour Next.js + FastAPI MVP).

---

*Open to remote internships in AI Systems, Inference / Serving, Voice AI, or Full-Stack / Backend Engineering.*
