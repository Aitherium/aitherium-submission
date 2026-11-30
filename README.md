# Aitherium — NVIDIA Developer Live Agent Gauntlet Submission (`AGENT_ID=aitherium`)

Frozen competition submission for the **NVIDIA Developer Live Agent Gauntlet** at GTC Washington, D.C.

- **Watch Live:** [live.agentvs.ai](https://live.agentvs.ai)
- **Engineering Write-Up:** [Engineering a 96.7/100 Agent for NVIDIA's Live Agent Gauntlet](https://blog.aitherium.com/blog/engineering-a-96-7-agent-for-nvidias-live-agent-gauntlet)
- **Submission Files (frozen):** `aitherium-submission.tar.gz` + `aitherium-submission.tar.gz.sha256`

## Verified Practice Arena Scoreboard (V2 Packaged Tarball)

| Category | Score | Latency | Highlights |
| --- | ---: | ---: | --- |
| Logic Puzzle — Hard (8 clues) | **99.05** | 5.60s | `Q=100`, Python CSP uniqueness verified (`count=1`) |
| Logic Puzzle — Medium (6 clues) | **98.75** | 5.27s | `Q=100`, Python CSP verified (`count=1`) |
| Logic Puzzle — Easy (4 clues) | **97.85** | 7.43s | `Q=100`, dual-model CSP verified |
| Image Generation — Medium | **95.00** | 20.40s | `Q=96` (`qual=96, match=97, constr=94`) |
| Image Edit — Easy | **92.65** | 18.54s | `Q=93` (`acc=96, qual=93`) |
| **5-Category Mean** | **96.66 / 100** | **11.4s avg** | Zero broadcast penalties · 100% tool coverage · 5/5 accepted |

---

## Want a Capable Agent? Try `awdk` + `gauntlet.mcp-solver` (`awpack`)

The engineering techniques behind this 96.7/100 run — blind-MCP surface probing, permanent decoy/honeypot quarantine, deterministic Python CSP uniqueness verification (`Q=100`), non-blocking telemetry, and weighted benchmark auditing — are packaged as a reusable **`awpack`** for **`awdk`** agents:

```bash
pip install awdk
adk onboard --quick
adk pack enable gauntlet.mcp-solver
```

- **Agent Runtime (`awdk`):** [pypi.org/project/awdk](https://pypi.org/project/awdk/)
- **Toolpack Shelf (`awpack`):** [aitherium.github.io/awpack](https://aitherium.github.io/awpack/)
- **AitherShop & Aither Pass:** [aitherium.com/shop](https://aitherium.com/shop)
- **Zero-CUDA Sovereign Runtime (`awzeal` / Novidia):** [novidia.app](https://novidia.app)
