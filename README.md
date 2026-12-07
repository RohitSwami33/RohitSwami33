# Hi, I'm Rohit

**LLM post-training and on-device inference.** I make small models good, then make them fit on hardware you already own.

📍 Navi Mumbai, India · 📫 [rohitswami537@gmail.com](mailto:rohitswami537@gmail.com) · [LinkedIn](https://linkedin.com/in/rohitswami33) · [X](https://x.com/Zoro3008) · B.Tech AI & Data Science, SIES GST (CGPA 9.5/10)

---

## What I'm building

**[Qwen3.5-4B post-training](https://github.com/RohitSwami33/LLM)** · on a single 12 GB GPU
QLoRA SFT, then ORPO on 10,000 preference pairs (HaluEval, SciQ, PubMedQA, OpenBookQA).
GSM8K flexible exact match went **6% to 66%** on a paired 50-item eval (+60 pts, 95% bootstrap CI +46 to +74).
Then merged, quantized to GGUF (8,023 MiB to 2,692 MiB) and shipped as an offline Android app on llama.cpp with KleidiAI ARM kernels, 8k context and a quantized KV cache.

**[Chameleon](https://github.com/RohitSwami33/Chameleon-cybersecurity-ml)** · adaptive, privacy-preserving honeypot
PyTorch BiLSTM fast-filter plus a 4-bit quantized Qwen edge LLM on Apple MLX.
**99.97% detection** across 1,000+ simulated attack sessions, zero cloud data leakage.
Two original metaheuristics: **TC-PSO** (threat-calibrated tarpit delays) and **S-RRT** (semantic deception filesystem evolution).
📄 Under review at Elsevier · [arXiv:2608.15407](https://arxiv.org/abs/2608.15407)

---

## Highlights

- 🏆 **Best Project, Fintech & Open Innovation** · GDG AI Hackathon 2.0 (Mumbai x Pune), top individual scorer in the Mumbai round
- 🏆 **Best CTO** · Bizence Startup & Problem-Solving Competition, 48-hour Next.js + FastAPI MVP
- 🏗️ Sole backend architect on **BenefitIQ** for Reliance General Insurance: 44-stage automated ingestion pipeline, 4 ML engines, full GCP deployment
- 🔒 Production AI chatbot with a custom **LLM firewall at 99.9%** jailbreak and prompt-injection resistance
- 📈 NIFTY-500 research pipeline with strict out-of-sample splits: **+54.9% held-out 2026 backtest, Sharpe 3.64** after modeled costs (paper trading)
- 🎓 CGPA 9.5/10 · Semester IV SGPA 10.0/10 · NPTEL Elite, IIT Kharagpur

---

## Tech Stack

**LLM post-training & optimization**
`SFT` `DPO` `GRPO` `ORPO` `LoRA / QLoRA` `refusal-direction removal` `quantization (GGUF, GSQ-RCO, Unsloth Dynamic)` `pruning` `llama.cpp` `KleidiAI` `Apple MLX`

**AI / ML**
`PyTorch` `TensorFlow` `Scikit-learn` `XGBoost` `LightGBM` `LangChain` `LangGraph` `RAG` `NLP` `RL (SAC, PPO, CEM)` `metaheuristic optimization`

**Backend & Full-Stack**
`FastAPI` `PostgreSQL` `MongoDB` `Redis` `Kafka` `Next.js` `React` `Node.js` `WebSockets`

**DevOps & Cloud**
`Docker` `Kubernetes` `GCP` `AWS (S3, Lambda)` `Azure` `GitHub Actions`

---

## Featured Projects

| Project | Stack | What it does |
|---|---|---|
| [LLM post-training](https://github.com/RohitSwami33/LLM) | QLoRA · ORPO · GGUF · llama.cpp | Qwen3.5-4B GSM8K 6% to 66% on one 12 GB GPU, deployed offline on Android |
| [Chameleon](https://github.com/RohitSwami33/Chameleon-cybersecurity-ml) | PyTorch · MLX · Qwen · FastAPI | Self-evolving honeypot, 99.97% detection, Elsevier under review |
| [nse-alpha-rl](https://github.com/RohitSwami33/nse-alpha-rl) | LightGBM · PyTorch · RL · Azure | NIFTY-500 intraday forecasting + cost-aware RL portfolio policies |
| [VoicePolish](https://github.com/RohitSwami33/VoicePolishh) | Flutter · Kotlin · sherpa-onnx | Offline Android dictation, on-device Qwen3-ASR 0.6B, floating mic |
| [FinManage](https://github.com/RohitSwami33/Finmanage) | Next.js · Gemini · Google ADK | 6-agent AI fintech platform, GDG Hackathon winner |
| [LangGraph Agent](https://github.com/RohitSwami33/Langraph-chatbot) | LangGraph · LangChain · Python | Stateful multi-turn agent, 90%+ multi-step query resolution |
| [Chatty](https://github.com/RohitSwami33/chatApp) | MERN · Socket.io · JWT | Real-time chat, sub-100ms delivery, live presence |

---

## Work Experience

**Technical Officer** · Nitrix Talent Media · Aug 2026 to present, remote
Automation pipelines and tooling integration across agency client workflows.

**Backend Developer (Contract)** · Reliance General Insurance · May to Jul 2026, remote
Sole backend architect on BenefitIQ: 44-stage pipeline ingesting Excel with zero manual intervention, 4 ML engines (risk scoring, renewal pricing, fraud, anomaly) with a Monte Carlo layer, FastAPI + Redis + Docker on GCP.

**Lead AI Researcher & Architect** · SIES Graduate School of Technology · Jan to Jun 2026
Chameleon, plus 5,000 synthetic attack payloads generated via the DeepSeek API to LoRA fine-tune the edge LLM to ~90% adversarial classification accuracy.

---

## GitHub Stats

![Rohit's GitHub Stats](https://github-readme-stats.vercel.app/api?username=RohitSwami33&show_icons=true&theme=default&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=RohitSwami33&layout=compact&theme=default&hide_border=true&langs_count=8)

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/rohitswami33)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:rohitswami537@gmail.com)
[![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://x.com/Zoro3008)

Open to **remote internships** in LLM post-training, inference and serving, or AI backend engineering.
