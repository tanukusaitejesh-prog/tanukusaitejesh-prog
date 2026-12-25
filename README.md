## Hi, I'm Tejesh 👋

I build AI systems that hold up in production, and I measure them honestly.
B.Tech CSE (AI & ML) at KMIT + BS Data Science at IIT Madras · AI Engineering Intern at Swift Robotics · Hyderabad.

- 🤖 **Keel**: a TypeScript runtime for LLM agents that stays correct even when its workers are killed mid-run
- 🏥 **PACE-ASD**: autism gait screening I shipped at NeuroParadigm, now in use at 10 clinical centres
- 📄 Co-author of a methods paper accepted in *Frontiers in Digital Health* (Dec 2026) · co-inventor on a published Indian patent application
- 🧩 569 LeetCode problems · runner-up, Code Kernel '26 · open source: RISC-V Unified DB, NiMARE

### What I've built

| Project | What it is | Proof |
|---|---|---|
| [**keel**](https://github.com/tanukusaitejesh-prog/keel) | Durable runtime for AI agents on PostgreSQL with a NestJS API: tool calling, parallel sub-agents, human approval, shared rate limits, replay any turn on another model | 300/300 writes ran exactly once while 70 workers were SIGKILLed · retrieval nDCG@10 0.615 vs 0.281 BM25 (held-out TREC CT 2022) · Text-to-SQL 43/46 · research agents 16/16 · 12/12 sandbox escapes blocked in CI |
| [**TrueLens**](https://github.com/tanukusaitejesh-prog/TrueLens) | Detects LLM hallucinations from the model's internal transformer states during generation, not just its output text | TransformerLens + PyTorch probes |
| [**clinical-speech-eval**](https://github.com/tanukusaitejesh-prog/clinical-speech-eval) | Whisper speech-to-text on 57 doctor–patient consultations, local GPU vs hosted API | Drug names missed: 25% → 7% with medication context |
| [**player-leaderboard-service**](https://github.com/tanukusaitejesh-prog/player-leaderboard-service) | Java / Spring Boot leaderboard: transactional outbox → Kafka → Redis read model | 2,000 req/s under k6 at 6.86 ms p99 · 98% line coverage |
| [**shortcuthunter**](https://github.com/tanukusaitejesh-prog/shortcuthunter) | Audits ML datasets and models for shortcuts, leakage and subgroup gaps before you trust a metric | Benchmarks its own detection rate |
| [**diagnostics-models**](https://github.com/tanukusaitejesh-prog/diagnostics-models) | 5 clinical AI models served as separate FastAPI services behind an nginx gateway | Docker Compose + Kubernetes manifests |

### Stack

**Languages:** TypeScript · Python · JavaScript · Java · SQL
**Backend:** NestJS · Node.js · Fastify · Express · FastAPI · Spring Boot · PostgreSQL · Redis · Kafka · RabbitMQ
**Frontend:** React · Redux · Vite · Tailwind
**Applied AI:** LLM agents · tool calling · RAG · evals · PyTorch · Whisper · YOLO · ONNX
**Infra:** Docker · Kubernetes · GitHub Actions · AWS · Linux

[Portfolio](https://tejesh-t.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/tanuku-sai-tejesh-6b4795339/) · [LeetCode](https://leetcode.com/u/HjzfiajRZ4/) · tanukusaitejesh@gmail.com
