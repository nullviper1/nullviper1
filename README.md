<img src="./assets/banner.jpg" alt="Night view of a city from a rainy station platform" width="100%">

<img align="right" width="120" height="120" alt="nullviper avatar" src="./assets/avatar.png">

# nullviper

I break access checks: AI agents, machine identities, APIs, supply chain.
Every tool below runs locally, has tests and CI, and publishes its own numbers.

**[nullviper1.github.io](https://nullviper1.github.io/)** · [X](https://x.com/nullviperad) · [SecureOps AI Studio](https://secureopsaistudio.pages.dev/) · still building

## Flagship work

### [agent-pkg-firewall](https://github.com/nullviper1/agent-pkg-firewall) — supply chain
A reviewer approves a dependency change, then the lockfile is regenerated. Whose approval covers the new bytes?
One signed review, one offline install (pip, uv, npm). Ships as a GitHub Action.
**Held-out test on real npm lock changes:** the signed digest flagged 120/120; comparing names and versions flagged 86/120. Strict install support is still narrow.

### [waiver-scope](https://github.com/nullviper1/waiver-scope) — Kubernetes
A policy exception can cover one workload before and one after a release, and not be the same one.
Compares exact identities, not counts, and checks its matcher against Kubernetes apimachinery in Go.
**Tested:** 12,769 generated selector checks over 47 public release artifacts.

### [rag-memory-poison-guard](https://github.com/nullviper1/rag-memory-poison-guard) — AI memory
A replaced article can live on inside a cached answer. Lineage is rechecked at read time.
**Modeled test:** an audience-only check exposed 100/100 stale answers; lineage checks exposed 0. Separately, the poisoning screen missed 138 of 350 contaminated retrievals in a labeled benchmark.

### [agent-delegation-attestor](https://github.com/nullviper1/agent-delegation-attestor) — agent authorization
Approval is withdrawn while a delegated agent still holds its ticket. The check runs at the database write.
**Synthetic policy suite:** 0/600 false allows, against 250/600 for a reuse-until-expiry gateway model. In a modeled timing replay, 161/644 current requests needed a fresh ticket.

### [boundary-receipts](https://github.com/nullviper1/boundary-receipts) — verification
A tool says "denied". This reads the database to see whether anything changed.
**Regression suite:** matched all 20 authored cases; field accuracy remains unmeasured.

### [pqc-crypto-radar](https://github.com/nullviper1/pqc-crypto-radar) — post-quantum migration
Turns certificate, CBOM and TLS exports into one decision per service, with an owner and a reason.
**Certificate continuity study:** exact fingerprints had zero false or missed joins; full subject matching tied in the held-out sample of 27,258 candidate pairs.

## Research
### [Bounded Evidence for LLM-Assisted Malware Triage](https://github.com/nullviper1/bounded-evidence-triage)
An assistant that answers "routine" every time agrees with the reference rule on 99.60% of 504 files and misses both review cases. Four local models read the same report seven ways, 14,112 responses in all; none repeated the full marker. Paper, data and a one-command replay.

## Also
[offset-harbor](https://github.com/nullviper1/offset-harbor) safe Kafka restart offsets ·
[bom-parallax](https://github.com/nullviper1/bom-parallax) real vs reporting SBOM changes ·
[parcelcut](https://github.com/nullviper1/parcelcut) limits what a support bot sees ·
[binary-signal-triage](https://github.com/nullviper1/binary-signal-triage) local file triage ·
[mcp-agent-sentinel-v2](https://github.com/nullviper1/mcp-agent-sentinel-v2) policy gateway for agent tool calls ·
[all repositories](https://github.com/nullviper1?tab=repositories)
