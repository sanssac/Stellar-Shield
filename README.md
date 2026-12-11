# Stellar-Shield

**Risk intelligence and stress-testing platform for Stellar DeFi.**

Stellar-Shield is a risk-monitoring and stress-testing platform for the Stellar DeFi ecosystem, beginning with lending-pool stress testing. Our initial integration is **Blend**, built on an extensible architecture designed to support additional Stellar protocols over time.

> **Core Thesis:** Don't abandon Blend—abandon the idea of being limited to Blend. Starting with Blend delivers a concrete, verifiable MVP while the underlying engine is engineered for the wider Stellar DeFi ecosystem.

---

## Problem Statement

As DeFi activity on Stellar grows across lending markets, AMMs, orderbook DEXs, and liquidity layers, systemic risk increasingly spans multiple protocols, shared collateral assets, and oracle feeds. Existing protocol dashboards show current state, not **what breaks under stress**.

Stellar-Shield bridges that gap by modeling how market shocks, liquidity drops, and oracle anomalies translate into quantifiable protocol losses before they happen.

---

## Why Start with Blend?

Blend is the ideal initial integration for our Phase 1 risk engine:

- **Concrete historical failure to reproduce:** The **February 2026 USTRY incident** gives us a real-world failure scenario to reconstruct, validate against, and benchmark.
- **Accessible on-chain data:** Blend exposes public smart contracts and transparent lending pool, collateral, and backstop state.
- **Measurable risk outputs:** Lending-pool stress tests produce clear quantitative metrics—**bad debt**, **liquidation shortfalls**, and **backstop coverage**.
- **Focused MVP scope:** Scoped so a two-person team can build a credible, working prototype within a 15-day sprint without sacrificing long-term extensibility.

---

## Key Risk Metrics

Depending on the protocol category, Stellar-Shield evaluates and simulates:

| Metric | Description |
| :--- | :--- |
| **Bad Debt** | Uncollateralized protocol debt remaining when collateral liquidation cannot cover borrowed liabilities. |
| **Liquidation Shortfall** | Gap between stressed collateral proceeds (accounting for price shock and slippage) and debt requiring liquidation. |
| **Backstop Coverage** | Ratio of protocol backstop/insurance reserves available to absorb simulated bad debt. |
| **Liquidity & Slippage Depth** | Available market depth across price tiers and expected price impact during large liquidations or swaps. |
| **Oracle Manipulation Cost** | Estimated capital required to move reference prices enough to trigger false liquidations or bad debt. |

---

## Architecture

Stellar-Shield decouples protocol-specific data extraction from quantitative risk modeling across four layers:

```mermaid
flowchart TB
    L4["Layer 4: Dashboard - Exposure Comparison, Vulnerability Alerts, Loss Simulation"]
    L3["Layer 3: Protocol Adapters - Blend, Soroswap, Phoenix, Aquarius"]
    L2["Layer 2: Risk Engine - Price Manipulation, Liquidity Shocks, Liquidations, Bad Debt"]
    L1["Layer 1: Data Ingestion - Lending Pools, DEX Liquidity, Oracles, Market Data"]

    L1 --> L3
    L3 --> L2
    L2 --> L4
```

1. **Layer 1 — Data Ingestion:** Collects lending pool positions, DEX liquidity depth, oracle price feeds, and market data across Stellar.
2. **Layer 2 — Risk Engine:** Implements a common quantitative framework for price manipulation, liquidity shocks, liquidation cascades, and bad debt estimation.
3. **Layer 3 — Protocol Adapters:** Translates each protocol's specific contracts and state into normalized inputs for the risk engine, preventing single-protocol lock-in.
4. **Layer 4 — Dashboard:** Compares protocol exposure, highlights structural vulnerabilities, and runs interactive loss simulations.

---

## Protocol Coverage

Different DeFi primitives carry fundamentally different risks—not every protocol has lending positions or backstop pools. Each adapter maps to the risk models relevant to its category:

| Protocol | Category | Target Phase | Risk Analysis Focus |
| :--- | :--- | :--- | :--- |
| **Blend** | Lending | Phase 1 (MVP) | Bad debt, liquidation shortfalls, backstop coverage |
| **Soroswap** | DEX (AMM) | Phase 2 | Liquidity depth, slippage curves, price manipulation cost |
| **Phoenix** | DEX (Orderbook) | Phase 2 | Orderbook depth, liquidity distribution, price impact |
| **Aquarius** | Liquidity Layer | Phase 2 / 3 | Liquidity concentration, reward-driven TVL stability, token exposure |

---

## Roadmap

### Phase 1 — Blend & Historical Incident Reproduction *(15-Day MVP)*
- Ingest Blend lending pool, position, oracle, and backstop data.
- Implement the core lending risk engine for liquidation and bad-debt simulation.
- Build the `Blend` protocol adapter and reproduce the **February 2026 USTRY incident**.
- Launch an initial stress-testing dashboard showing simulated losses vs. backstop capacity.

### Phase 2 — Stellar DEXs
- Add adapters for **Soroswap**, **Phoenix**, and **Aquarius**.
- Introduce liquidity depth modeling, slippage simulation, and oracle manipulation cost analysis.

### Phase 3 — Cross-Protocol Risk
- Map shared collateral assets, protocol interdependencies, and common oracle sources across Stellar DeFi.
- Simulate cascading risk where stress in one venue propagates into others.

### Phase 4 — Unified Stellar Risk Intelligence
- Deliver a continuous, ecosystem-wide risk-monitoring and stress-testing platform for Stellar DeFi.

---

## Planned Repository Structure

As Phase 1 development progresses, the codebase will be organized around the four architectural layers:

```text
Stellar-Shield/
├── ingestion/      # Layer 1: On-chain & market data collectors (Stellar / Soroban / Blend)
├── engine/         # Layer 2: Quantitative shock, liquidation, and bad-debt models
├── adapters/       # Layer 3: Protocol-specific adapters (starting with Blend)
├── scenarios/      # Historical incident replays (e.g., Feb 2026 USTRY) & stress tests
├── dashboard/      # Layer 4: Visualization and interactive simulation UI
└── docs/           # Architecture notes, incident analysis, and methodology
```

---

## Repository Status

- **Current Stage:** Initial repository setup, architecture specification, and Phase 1 planning (Stellar Bootcamp initial submission).
- **Repository:** [github.com/sanssac/Stellar-Shield](https://github.com/sanssac/Stellar-Shield)
