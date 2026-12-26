<p align="center">
  <img src="./hero.svg" alt="Abdul Rafey — Agents, Assemble." width="100%" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/abdul-rafeyy23">
    <img src="https://img.shields.io/badge/LINKEDIN-0F1722?style=for-the-badge&logo=linkedin&logoColor=7DD3FC" alt="LinkedIn" />
  </a>
  <a href="mailto:abdulrafeyy23@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-0F1722?style=for-the-badge&logo=gmail&logoColor=F59E0B" alt="Email" />
  </a>
  <a href="https://demos.oumi-labs.com">
    <img src="https://img.shields.io/badge/LIVE_DEMO-0F1722?style=for-the-badge&logo=vercel&logoColor=F8FAFC" alt="Live Demo" />
  </a>
  <a href="https://github.com/rafeyy-sxk?tab=repositories">
    <img src="https://img.shields.io/badge/REPOSITORIES-0F1722?style=for-the-badge&logo=github&logoColor=7DD3FC" alt="Repositories" />
  </a>
</p>

---

### Agents, Harnesses & Evals

**Agents, assemble.**  
Building **agent harnesses, deterministic eval gates, and local/fine-tuned models** that outperform frontier baselines in production.

- **Agent Harnesses & CLI:** Daily-use multi-agent Claude Code harness (`200+` specialized agents, `6` MCP servers including `claimscout` in Go, `33` rule files, `18` lifecycle hooks across isolated git worktrees). Executed a 170-plugin token audit saving `~17.4M` tokens per cycle.
- **Deterministic Evals:** Authored `relic-ai` (`330` tests, `12`-mutation adversarial gate, `95%` coverage), `agent-arena` (multi-model benchmark suite with per-run token budgets), and `cite-guard` (`220` hermetic tests + planted-defect gates, `100` live claims, `0` dropped).
- **Local & Fine-Tuned Models:** Fine-tuned `Qwen3-4B-Instruct` (LoRA r=32, α=64; loss `1.84 → 0.36`) to `92%` routing accuracy vs. `78%` Claude Sonnet 4.6 (`2,995` safety checks); fine-tuned `Llama-3.2-1B` locally on **Apple M4 MLX** (`12` min, `22MB` adapter), cutting hallucinations `93/93 → 4/93` (`2.3x` BM25 Top-1).

---

### Experience

| Role | Company | Dates | Location |
| :--- | :--- | :--- | :--- |
| **AI & Machine Learning Engineer** (Contract) | **Oumi** · AI Research & Post-Training Platform | Sept 2026 – Dec 2026 | Remote (US) |
| **Full-Stack & Voice AI Engineer** (Full-Time) | **Orion AI Solutions** · Multi-Channel Voice AI & Outreach SaaS | Oct 2025 – Sept 2026 | Remote (US) |
| **AI Systems Engineer** (Full-Time) | **Pylon AI** · B2B Agentic Workflow Studio | Dec 2023 – Feb 2025 | Remote (Australia) |
| **AI Backend Engineer** (Full-Time) | **Faz Australia — MedTalk AI** · Clinical Voice Documentation Platform | June 2022 – Sept 2023 | Remote (Canberra, AU) |

- **Oumi:** Owned end-to-end LoRA post-training, deterministic evaluation harness, and Next.js demo delivery (demos.oumi-labs.com) for an enterprise insurance claims-routing system. Fine-tuned `Qwen3-4B-Instruct` (LoRA, r=32, alpha=64), reducing training loss from `1.84` to `0.36`; `92%` routing accuracy vs. `78%` for frontier baselines on a 197-claim benchmark, `1.3–3.0s` live inference latency, 2,995 automated safety checks.
- **Orion AI Solutions:** Architected and operated the real-time voice AI and messaging stack for a live US CRM serving `1,800+` business accounts. Built low-latency WebRTC/SIP voice pipelines integrating Twilio, Jambonz, ElevenLabs TTS, and Deepgram STT; enforced `6s` per-account rate pacing across `833` tenants and eliminated duplicate Stripe webhook billing events via idempotent state machines.
- **Pylon AI:** Designed and deployed production autonomous agent workflows for `15+` early-stage startups and SMBs across customer follow-up, CRM sync, and automated executive reporting, using Python, FastAPI, TypeScript, and LangGraph. Delivered a real-time operational state dashboard that replaced manual spreadsheet reporting and saved client teams `15+` hours per week.
- **Faz Australia — MedTalk AI:** Built the core Python/FastAPI backend and 3-stage real-time audio-capture, ASR transcription, and schema-enforced LLM extraction pipeline for live doctor-patient consultations. Reduced real-time speech inference latency from `~150ms` to `~50ms`, cutting physician documentation time by `~70%`; implemented HIPAA-aligned encryption, audit logging, and a mandatory 2-step clinician sign-off gate.

---

### Stack

<p align="center">
  <img src="https://img.shields.io/badge/PYTHON-0F1722?style=for-the-badge&logo=python&logoColor=7DD3FC" alt="Python" />
  <img src="https://img.shields.io/badge/TYPESCRIPT-0F1722?style=for-the-badge&logo=typescript&logoColor=7DD3FC" alt="TypeScript" />
  <img src="https://img.shields.io/badge/GO-0F1722?style=for-the-badge&logo=go&logoColor=7DD3FC" alt="Go" />
  <img src="https://img.shields.io/badge/NEXT.JS-0F1722?style=for-the-badge&logo=nextdotjs&logoColor=F8FAFC" alt="Next.js" />
  <img src="https://img.shields.io/badge/FASTAPI-0F1722?style=for-the-badge&logo=fastapi&logoColor=7DD3FC" alt="FastAPI" />
  <img src="https://img.shields.io/badge/NODE.JS-0F1722?style=for-the-badge&logo=nodedotjs&logoColor=7DD3FC" alt="Node.js" />
  <img src="https://img.shields.io/badge/POSTGRESQL-0F1722?style=for-the-badge&logo=postgresql&logoColor=7DD3FC" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/REDIS-0F1722?style=for-the-badge&logo=redis&logoColor=F59E0B" alt="Redis" />
  <img src="https://img.shields.io/badge/KUBERNETES-0F1722?style=for-the-badge&logo=kubernetes&logoColor=7DD3FC" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/CLAUDE_CODE-0F1722?style=for-the-badge&logo=anthropic&logoColor=F59E0B" alt="Claude Code" />
</p>

---

### Verified Benchmarks & Production Impact

| System | Verified Result | Scale / Proof |
| :--- | :--- | :--- |
| **Oumi** · Enterprise Claims Routing | **92% routing accuracy** vs. 78% Claude Sonnet 4.6 | Qwen3-4B-Instruct LoRA (loss `1.84 → 0.36`), 197-claim frozen benchmark, 2,995 safety checks, `1.3–3.0s` live latency |
| **Orion AI** · Voice & Outreach SaaS | **465 duplicate billing events** eliminated | Live US CRM serving `1,800+` accounts, `1,271` out-of-hours calls audited, `6s` rate pacing across `833` accounts |
| **MedTalk AI** · Clinical Documentation | **~150ms → ~50ms** speech inference latency | `~70%` documentation time saved, 100% mandatory clinician sign-off gate |
| **Claude Code Harness** · Daily Driver | **~17.4M tokens** saved per routine cycle | 170-plugin audit, `200+` specialized agents, `6` MCP servers, `18` lifecycle hooks across isolated git worktrees |
| **Agent Router** · 1B LoRA SLM | **93/93 → 4/93** hallucinated agent names | Llama-3.2-1B on Apple M4 MLX (`2.3x` BM25 Top-1), `330` tests + `12`-mutation adversarial gate (`relic-ai`) |
| **cite-guard** · Citation-Enforced Q&A | **100 live claims, 0 dropped** | Exact-offset quote matching + fail-closed entailment, `220` hermetic tests with planted-defect gates |

---

### Pinned Agentic Systems

| Repository | Architecture & Verified Performance |
| :--- | :--- |
| **[`agent-router`](https://github.com/rafeyy-sxk/agent-router)** | 1B LoRA SLM (Llama-3.2-1B on Apple M4 MLX) routing plain-English prompts across 155 agents · `93/93 → 4/93` hallucinations · `2.3x` BM25 Top-1 · `330` tests + `12`-mutation adversarial gate (`relic-ai`) |
| **[`cite-guard`](https://github.com/rafeyy-sxk/cite-guard)** | Citation-enforced Next.js / TypeScript Q&A · exact-offset quote matching + fail-closed entailment · `100` live claims, `0` dropped · `220` hermetic tests with planted-defect gates |

---

### Statistics

<p align="center">
  <img src="https://streak-stats.demolab.com?user=rafeyy-sxk&background=0B1017&border=233042&stroke=233042&ring=F59E0B&fire=F59E0B&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=7DD3FC&sideLabels=7DD3FC&dates=94A3B8" alt="GitHub Streak" />
</p>
