<p align="center">
  <img src="./hero.svg" alt="Abdul Rafey — Agents, Assemble." width="100%" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/abdul-rafeyy23">LinkedIn</a> ·
  <a href="mailto:abdulrafeyy23@gmail.com">Email</a> ·
  <a href="https://demos.oumi-labs.com">Live Demo</a> ·
  <a href="https://github.com/rafeyy-sxk?tab=repositories">Repositories</a>
</p>

---

### How I Ship

```mermaid
flowchart LR
    A["Prompt / Ticket"] --> B["Agent Router (1B LoRA SLM)"]
    B --> C["Claude Code Harness (155 Agents · 6 MCPs)"]
    C --> D["Hermetic Eval Gates (Planted Defects · Entailment)"]
    D --> E["Production (Fail-Closed)"]
```

### Verified Benchmarks & Production Impact

| System | Verified Result | Scale / Proof |
| :--- | :--- | :--- |
| **Oumi** · Enterprise Claims Routing | **92% routing accuracy** vs. 78% Claude Sonnet 4.6 | Qwen3-4B-Instruct LoRA (loss `1.84 → 0.36`), 197-claim frozen benchmark, 2,995 safety checks, `1.3–3.0s` live latency |
| **Orion AI** · Voice & Outreach SaaS | **465 duplicate billing events** eliminated | Live US CRM serving `1,800+` accounts, `1,271` out-of-hours calls audited, `6s` rate pacing across `833` accounts |
| **MedTalk AI** · Clinical Documentation | **~150ms → ~50ms** speech inference latency | `50,000+` clinicians globally, `~70%` documentation time saved, 100% mandatory clinician sign-off gate |
| **Claude Code Harness** · Daily Driver | **~17.4M tokens** saved per routine cycle | 170-plugin audit, `155` deduplicated agents, `6` MCP servers, `18` lifecycle hooks across isolated git worktrees |
| **Agent Router** · 1B LoRA SLM | **93/93 → 4/93** hallucinated agent names | Llama-3.2-1B on Apple M4 MLX (`2.3x` BM25 Top-1), `330` tests + `12`-mutation adversarial gate (`relic-ai`) |
| **cite-guard** · Citation-Enforced Q&A | **100 live claims, 0 dropped** | Exact-offset quote matching + fail-closed entailment, `220` hermetic tests with planted-defect gates |

---

### Selected Open-Source Systems

- **[agent-router](https://github.com/rafeyy-sxk/agent-router)** — 1B LoRA SLM routing plain-English prompts across 155 specialist agents, paired with `relic-ai` and `agent-arena`.
- **[cite-guard](https://github.com/rafeyy-sxk/cite-guard)** — Next.js / TypeScript document Q&A where every sentence must match exact source offsets and pass an independent entailment check.
- **ClaimScout (Go MCP Server)** — Indexed on the M8ven MCP Trust Index; powers daily multi-agent Claude Code workflows.
