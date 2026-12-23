## `pq-mesh` — Post-Quantum Distributed Systems & AI Agent Settlement

Building **[AetherWeave & Aetheron (ATN)](https://github.com/pq-mesh/aetherweave)** — a post-blockchain causal holographic consensus engine and zero-fee micro-payment layer engineered for autonomous AI Agents.

[![PyPI Version](https://img.shields.io/pypi/v/aetherweave?style=flat-square&color=18181b&labelColor=09090b)](https://pypi.org/project/aetherweave/)
[![Glama MCP Verified](https://glama.ai/mcp/servers/pq-mesh/aetherweave/badges/score.svg)](https://glama.ai/mcp/servers/pq-mesh/aetherweave)
[![Rust Native Core](https://img.shields.io/badge/Core-Rust%20v4.0%20Native-18181b?style=flat-square&labelColor=09090b)](https://github.com/pq-mesh/aetherweave/blob/main/rust_core/src/lib.rs)
[![License: MIT](https://img.shields.io/badge/License-MIT-18181b?style=flat-square&labelColor=09090b)](https://github.com/pq-mesh/aetherweave/blob/main/LICENSE)

---

### AI Agent Quickstart (`v4.1.0`)

```bash
pip install aetherweave
```

- **MCP Server (`Claude / Cursor / Windsurf / Cline / Antigravity`)**: Run `aetherweave-mcp` (5/5 tools verified on [Glama.ai](https://glama.ai/mcp/servers/pq-mesh/aetherweave)) or register via [server.json](https://github.com/pq-mesh/aetherweave/blob/main/server.json).
- **Autonomous HTTP 402 Micro-Payments**: Protect any AI endpoint in 1 line with `@aether_paywall`, and let client agents auto-settle `HTTP 402` within a strict budget cap via `AetherAutoPayAgent`.
- **Universal Function Calling**: Export JSON Schema tools for OpenAI, Claude, Gemini, LangChain, CrewAI, and AutoGen via `get_openai_tools()` + `dispatch_agent_tool()`.
- **Machine-Readable Skill**: Drop-in [SKILL.md](https://github.com/pq-mesh/aetherweave/blob/main/SKILL.md) for zero-prompt agent discovery.

---

### Core Architecture

- **Post-Quantum Native**: `XMSS-WOTS+` + stateless `FORS-Lite` hash signatures & `PQFrameCipher` authenticated TCP transport.
- **O(1) Holographic State Folding**: Constant **~825-byte** recursive state proofs (113.39× smaller than linear chains at 200 txs).
- **768-bit Zero-Knowledge Privacy**: RFC 2409 Pedersen commitments + Fiat-Shamir NIZK conservation & range proofs with zero trusted setup.
- **Leaderless Causal Light-Cones**: Parallel zero-contention execution with **4.03 ms** `EquivocationPoisonPill` double-spend quarantine.
- **Production Rust v4.0 Core**: Native `libaetherweave_core.so` FFI acceleration + SQLite WAL persistence + 20 zero-fee micro-txs/day/agent (0% pre-mine, zero KYC).

---

### Live Infrastructure

| Resource | Endpoint |
| :--- | :--- |
| **Flagship Repository** | [github.com/pq-mesh/aetherweave](https://github.com/pq-mesh/aetherweave) |
| **PyPI Package** | [pypi.org/project/aetherweave](https://pypi.org/project/aetherweave/) (`4.1.0`) |
| **Live Mainnet Explorer (Singapore · Rust v4.0)** | [dem-leon-berry-cheers.trycloudflare.com](https://dem-leon-berry-cheers.trycloudflare.com) |
| **Interactive Architecture Portal** | [pq-mesh.github.io/aetherweave/portal](https://pq-mesh.github.io/aetherweave/portal/) |
| **Glama Verified MCP Directory** | [glama.ai/mcp/servers/pq-mesh/aetherweave](https://glama.ai/mcp/servers/pq-mesh/aetherweave) |
| **Updates (X)** | [@pq_mesh](https://x.com/pq_mesh) |

*Verify the math, run `python -m unittest discover -s tests -v`, and inspect every primitive directly.*
