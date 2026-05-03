# ai-agent-chassis

> **A production-grade chassis for building autonomous AI agents that operate safely in financial systems — DeFi, CEX trading, and cross-chain infrastructure.**
>
> Plugin architecture · Three-agent adversarial safety layer · Reverse-analysis engine · Local-first deployment.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-active-green.svg)](#)
[![Discord](https://img.shields.io/badge/discord-join-7289da.svg)](#)
[![Twitter Follow](https://img.shields.io/twitter/follow/lionprotocol_)](#)

> 🦁 Built and maintained as part of **Lion Protocol** — a builder-teacher operation researching AI agents for the next generation of financial infrastructure. [Learn the architecture →](#architecture) · [Watch the build series →](#learning-path) · [Join the cohort →](https://lionprotocol.dev)

---

## TL;DR — Why This Exists

The DeFi industry has lost **over $11 billion to exploits since 2020**. Most of those losses share three root causes: (1) opaque protocol logic that humans can't monitor in real time, (2) brittle automation that has no concept of "wait, this looks wrong," and (3) no audit trail when things go bad. Meanwhile, the AI agent space is exploding — but the production-quality agent infrastructure is locked inside trading firms and rarely reaches builders.

**`ai-agent-chassis` is the open framework layer.** It's the chassis you bolt your strategies onto — not the strategies themselves. It ships with:

- A **plugin-based strategy architecture** (write a strategy in 100 lines, the chassis handles everything else)
- A **proposer–challenger–judge safety system** that catches hallucinations and adversarial prompts before they reach the execution engine
- A **reverse-analysis engine** that backcasts market causes from outcomes — because predicting forward is hard, but explaining what just happened has fewer free variables
- **Local-first LLM support** (Llama, Qwen, DeepSeek) so your alpha never leaves your machine
- **First-class observability** — every agent decision is signed, logged, and replayable

If you've ever wanted to deploy an AI agent in a financial setting and felt the whole space was either toy demos or proprietary black boxes, this is for you.

---

## Industry Pain Points This Addresses

This isn't a vibes-based project. Every component maps to a documented industry failure mode.

| Pain Point | Real-World Cost | What the Chassis Does |
|---|---|---|
| **Prompt injection on financial agents** | Multiple documented incidents in 2024-25; agents tricked into draining wallets via crafted RAG inputs | Three-agent debate + cryptographic decision attestation before any tool call executes |
| **Single-point-of-failure automation** | Cross-chain bridge exploits ($600M+ Ronin, $325M Wormhole, $200M Nomad) | Threshold-quorum execution: critical actions require multi-agent agreement |
| **No audit trail when things break** | Regulators (HK SFC, EU MiCA, US SEC) increasingly require explainable AI in finance | Every reasoning trace is signed and stored on a permissioned ledger; full replay on demand |
| **Opaque DeFi protocol monitoring** | Protocols fail silently for hours before community notices (e.g., depeg events, oracle drift) | Multi-modal transformer monitoring with verifiable alert pipelines (the `caas/` module) |
| **Cloud-API lock-in for strategy code** | Sending alpha-bearing prompts to OpenAI = trusting OpenAI not to log you | Local-first: ships with vLLM + Ollama configs out of the box |
| **Strategy lock-in to a single venue** | Quants who hardcode for one exchange rebuild their stack each time they switch | Universal connector layer: CEX (CCXT), DEX (web3.py + viem), bridges (Wormhole/LayerZero adapters) |
| **No reasoning about adversarial agents** | Multi-agent systems fail when one agent is compromised — most frameworks assume cooperation | Adversarial safety layer is the **default**, not an opt-in plugin |

The core thesis: **secure multi-agent AI in finance is the rarest, most under-served, most economically critical intersection right now.** This chassis is the open foundation. The closed alpha is what builders bolt on top.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      EXTERNAL WORLD                              │
│   CEX APIs · DEX RPCs · Bridges · Oracles · News · Social        │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────▼───────────────┐
              │  01 · DATA INGESTION LAYER     │  ← plugin
              │  Universal connectors          │
              └───────────────┬───────────────┘
                              │
              ┌───────────────▼───────────────┐
              │  02 · REVERSE-ANALYSIS ENGINE  │  ← signature module
              │  Backcasts causes from results │
              │  (由结果推算成因)              │
              └───────────────┬───────────────┘
                              │
              ┌───────────────▼───────────────┐
              │  03 · STRATEGY ENGINE          │  ← plugin
              │  Hot-swap strategies via       │
              │  BaseStrategy interface        │
              └───────────────┬───────────────┘
                              │
              ┌───────────────▼───────────────────────┐
              │  04 · ADVERSARIAL SAFETY LAYER ⚠️      │
              │  ┌─────────┐ ┌─────────┐ ┌─────────┐  │
              │  │PROPOSER │→│CHALLENGER│→│ JUDGE  │  │
              │  └─────────┘ └─────────┘ └─────────┘  │
              │  Cryptographic decision attestation    │
              │  Threshold quorum for critical actions │
              │  Emergency circuit breaker             │
              └───────────────┬───────────────────────┘
                              │
              ┌───────────────▼───────────────┐
              │  05 · EXECUTION ENGINE         │
              │  Order routing · MEV protection│
              │  Slippage control · Gas opt    │
              └───────────────┬───────────────┘
                              │
              ┌───────────────▼───────────────┐
              │  06 · OBSERVABILITY            │
              │  Real-time PnL · Decision logs │
              │  Replay · Anomaly alerts       │
              └───────────────────────────────┘
```

Six layers. Each one is independently replaceable. Strategies don't know about execution; safety doesn't know about data sources; observability instruments everything by default. **This is the chassis.** Strategies are plugins.

---

## Quick Start

```bash
# 1. Clone
git clone https://github.com/<your-handle>/ai-agent-chassis.git
cd ai-agent-chassis

# 2. Set up the environment (Python 3.11+)
uv venv && source .venv/bin/activate
uv pip install -e ".[dev]"

# 3. Pull a local model (or skip for API mode)
ollama pull qwen2.5:14b

# 4. Run the example: paper-trade Funding Rate Arbitrage
cp .env.example .env  # add your read-only Binance API keys
python examples/paper_trade_funding_arb.py

# 5. Watch the agents debate in real time
python examples/safety_debate_demo.py
```

You should see three agents — Proposer, Challenger, Judge — debate a candidate trade, reach consensus (or refuse), and log a signed decision record.

---

## Repository Layout

```
ai-agent-chassis/
├── chassis/
│   ├── data/              # 01 · Ingestion connectors (CEX, DEX, news, social)
│   ├── reverse_analysis/  # 02 · Reverse-analysis engine
│   ├── strategy/          # 03 · BaseStrategy + example plugins
│   ├── safety/            # 04 · Three-agent debate + attestation
│   ├── execution/         # 05 · Order routing primitives
│   └── observability/     # 06 · Logging, replay, alerts
├── examples/              # Runnable demos (paper-trade, debate, monitor)
├── tests/                 # pytest suites
├── docs/                  # Architecture deep-dives, ADRs, papers
└── benchmarks/            # Latency / detection-rate measurements
```

---

## Example: Writing a Strategy in 60 Lines

```python
from chassis.strategy import BaseStrategy, Signal, SignalType

class MyMomentumStrategy(BaseStrategy):
    """Long when 1h return > 2% AND funding rate is negative."""

    async def analyze(self, market_data: dict) -> Signal | None:
        ret_1h = market_data["return_1h"]
        funding = market_data["funding_rate"]

        if ret_1h > 0.02 and funding < 0:
            return Signal(
                signal_type=SignalType.LONG,
                pair=market_data["symbol"],
                confidence=min(ret_1h * 20, 1.0),
                size_pct=0.10,
                reason=f"1h ret {ret_1h:.2%}, funding {funding:.4%}",
            )
        return None
```

The chassis automatically: routes this through the safety debate, signs the decision if approved, sizes against your risk budget, executes with MEV protection, and logs everything for replay. **You wrote 60 lines. The chassis did the other 4,000.**

---

## What's Included (Public)

✅ Full chassis framework (all six layers)
✅ Reference data connectors: Binance, Bybit, OKX (read-only), Uniswap V3, Aerodrome
✅ Two reference strategies: **Funding Rate Arbitrage** + **Cross-Exchange Spot Spread** (delta-neutral, low-risk, didactic)
✅ Three-agent safety debate with local-LLM and API-LLM backends
✅ Cryptographic decision attestation (Ed25519 signing, append-only log)
✅ Backtesting harness with realistic slippage and funding cost models
✅ Observability dashboard (Streamlit-based, runs locally)
✅ Full test suite + CI
✅ Architecture docs, ADRs, and a `docs/papers/` folder linking to the academic work

## What's Not Included (and Why)

❌ Production alpha strategies — these live in a separate private repo
❌ Trained reverse-analysis models — these embed proprietary signal libraries
❌ The full DeFi monitoring transformer (CaaS) — published as a paper, not as code
❌ Cohort course materials, sovereign-quant prompts, and reverse-analysis playbooks

This is intentional. Open source is the framework. Closed alpha pays the bills. Both are necessary. See `docs/why-this-split.md` for the full reasoning.

---

## Learning Path

Reading this README is step 0. The full builder path is documented in `docs/learning-path/`:

1. **Week 1 — Run the funding-rate-arb example end-to-end.** Understand every line.
2. **Week 2 — Write your own strategy plugin.** Pick one from `docs/learning-path/strategy-ideas.md`.
3. **Week 3 — Add a custom data source.** Show the chassis is truly modular.
4. **Week 4 — Tune the safety debate prompts for your use case.** This is where the real craft is.
5. **Weeks 5–8 — Reverse-analysis engine deep-dive.** The longest section. Worth it.
6. **Weeks 9–12 — Ship a public, paper-trading agent.** Document everything. This is your portfolio piece.

Companion video series on YouTube and Bilibili: [link]. Bilingual (EN / 中文).

---

## Research

This codebase is the implementation reference for ongoing PhD research on trustworthy autonomous AI in finance. Currently linked papers:

- **Consensus-as-a-Service (CaaS)**: Multi-modal transformers for real-time DeFi protocol monitoring with cryptographic alert attestation. [arXiv preprint] · [target venue: NeurIPS 2026]
- **ASAS-BridgeAMM**: First formal security analysis at the cross-chain bridge × AMM intersection. [arXiv preprint] · [target venue: IEEE TIFS / S&P]
- **Three-Agent Adversarial Debate for Smart Contract Emergency Stops**: Applies AI-safety alignment patterns to on-chain governance. [draft]

Citing this project in academic work? See `CITATION.cff`.

---

## Roadmap

- [x] Q2 2026 — Public release of chassis core + funding-arb reference
- [x] Q2 2026 — Three-agent debate with local-LLM support
- [ ] Q3 2026 — Cross-chain monitoring module (read-only); CaaS preprint
- [ ] Q3 2026 — Cohort 01 launches (private; based on this codebase)
- [ ] Q4 2026 — Strategy marketplace pattern (plugin registry)
- [ ] Q1 2027 — Browser-automation agent module (Playwright-based)
- [ ] 2027 — `chassis-cli` for one-command agent deployment

---

## Contributing

PRs welcome on the framework layer. We do **not** accept PRs that add specific trading strategies — keep those in your own forks/private repos. See `CONTRIBUTING.md`.

---

## License

Apache 2.0. Use it, fork it, ship products on it. If you build something interesting, tell us.

---

## Support / Sponsor

If `ai-agent-chassis` saves you weeks of work, consider:
- ⭐ Starring the repo (it actually matters)
- 🐦 Following the build journey on [Twitter/X](#)
- 🎓 Joining the cohort: [lionprotocol.dev](#) (where the closed alpha and weekly office hours live)
- 💼 Hiring the maintainer (HK-based, available for contract or full-time AI engineering / quant roles): [resume](#)

---

*Built in Hong Kong. 看 → 懂 → 复写 → 对照. The lion sleeps when the work is done.*
