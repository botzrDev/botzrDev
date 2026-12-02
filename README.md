## Hi, I'm Austin

I research how AI agents remember and who they become over time, and I write the Rust that tests those ideas. Every paper below ships with code you can run.

### Research

- **[Provenance Is Not Independence](https://zenodo.org/records/21431717)**: why agents that share a source get miscounted as independent corroboration, and a deterministic check for it.
- **[Reflective Identity Optimization](https://zenodo.org/records/24145069)**: memory failures in long-running agents are identity failures, not retrieval bugs. An architecture where identity develops over append-only memory, with pre-registered measures to test it.
- **[The Individuation Architecture](https://zenodo.org/records/22033008)**: agent identity as a developmental problem, not a configuration one.
- **[Cartographic Memory](https://zenodo.org/records/24201763)**: every memory consolidation is lossy, so a memory system should say what it keeps and what it trades away. A distortion ledger records it, region by region. Code: [cartographic-memory](https://github.com/botzrDev/cartographic-memory)

ORCID: [0009-0004-7989-2036](https://orcid.org/0009-0004-7989-2036)

### Software

- **[dreamd](https://github.com/botzrDev/dreamd)**: Every memory, traced. Every removal, on record. The self-hosted record of what AI agents learn: every lesson cites the events it came from, and every removal writes a receipt. `npx -y dreamd-mcp setup`
- **[aegis](https://github.com/botzrDev/aegis)**: a reproducible runtime for testing what agent tool isolation actually guarantees. Rust on wasmtime, eight crates on crates.io.
- **[mcp-guard](https://github.com/botzrDev/mcp-guard)**: a security gateway for MCP servers with authentication and per-tool authorization.

### Background

Ten years running production infrastructure, and before that squadron IT operations in the US Air Force. That is why my research is about what holds up when something goes wrong.

pagreen@botzr.com · [LinkedIn](https://www.linkedin.com/in/dreamddev/) · [X](https://x.com/botzr_research)
