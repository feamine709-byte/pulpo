# Pulpo v1.0 - Deterministic AI/LLM Guard Proxy & Auto-Failover Shield for Automation Agencies

**Single-Binary Pure Safe Rust (~677 KB Linux / ~520 KB Windows) | 0.89-1.14 MB RAM | 0 External Crates | `#![forbid(unsafe_code)]` | Zero-Prompt Disk Storage**

Pulpo is a commercial, zero-dependency Rust LLM/MCP runtime guardrail and Zero-Data-Retention (ZDR) failover proxy for **n8n**, **Make**, and **MCP** workflows. It kills mutating agent loops in `<4ms`, absorbs `429`/`5xx` cascades and Boiling-Frog EMA latency drift via auto-failover, writes zero prompts to disk, and maintains a tamper-evident `SHA-256` audit chain.

- **Official Website & Pricing:** https://feamine709-byte.github.io
- **Pulpo vs LiteLLM / agentgateway / Bifrost:** https://feamine709-byte.github.io/pulpo-vs-litellm.html
- **Free MIT Open-Source Core (Cicada):** https://github.com/feamine709-byte/cicada

> **Note:** This repository is the official public documentation, integration guide, and commercial showcase for Pulpo. Production binaries (`linux-x64`, `windows-x64`) are distributed under commercial agency licensing.

---

## Why Automation Agencies Choose Pulpo

### 1. Zero-Dependency Pure Rust Binary (`~532 KB`, `#![forbid(unsafe_code)]`)

Traditional LLM gateways force agencies to maintain bloated multi-container stacks just to add rate limits and fallbacks. Pulpo compiles to a single `~532 KB` static-style native executable with `#![forbid(unsafe_code)]` and zero third-party runtime services, eliminating supply-chain attack surface and infrastructure overhead.

| Capability | Traditional LLM Gateways | Pulpo v1.0 |
| :--- | :--- | :--- |
| **Deployment Footprint** | Docker + Python + Redis + Postgres (500 MB - 2 GB+) | Single native binary (`~532 KB` Windows / `~693 KB` Linux) |
| **External Services Required** | Redis, Postgres, message queues, virtualenvs | **None** (100% self-contained) |
| **Memory Safety** | Dynamic runtime / GC overhead | Pure Rust with `#![forbid(unsafe_code)]` |
| **Supply-Chain Risk** | Hundreds of transitive npm/PyPI packages | **Zero** external runtime dependencies |
| **Startup & Setup Time** | 15 - 45 minutes of DevOps | **< 2 minutes** (`Base URL` swap) |
| **Prompt Data Privacy** | Often logged to external DBs or cloud dashboards | **Zero prompts or responses written to disk** |

### 2. Silent Cost & Loop Radar (`--simulate` + `--report`)

Before blocking a single live client request, run Pulpo in passive shadow mode to measure exactly how much money your agency is losing to silent agent loops and latency drift:

```bash
# Run passive 48-hour shadow burn test (forwards all traffic, blocks nothing)
./pulpo --simulate

# Print executive USD savings & loop-waste summary from shadow_report.json
./pulpo --report
```

Pulpo calculates real USD waste across frontier models (`gpt-4o`, `gpt-4o-mini`, `o1`, `o3-mini`, `claude-3.5-sonnet`, `claude-3-opus`, `haiku`) and outputs a clean executive summary showing total requests, detected loops/drifts, and exact estimated USD savings.

### 3. Per-Workflow Isolation (`X-Shield-Channel`) & Auto-Failover (`--guard`)

In agency environments, one misbehaving client bot should never degrade healthy workflows for other clients:

- **Per-Workflow Channel Isolation:** Pass `X-Shield-Channel: <workflow-name>` from n8n or Make to isolate each workflow's latency baseline and loop detector independently.
- **Deterministic Loop Blocking:** Active `--guard` mode intercepts runaway loops locally (`HTTP 429`) before they burn your OpenAI or Anthropic balance.
- **Zero-Downtime Auto-Failover:** When your primary LLM provider returns `HTTP 429`, `502`, `503`, or `504`, Pulpo automatically fails over to your configured backup provider (e.g., OpenRouter / Claude) transparently.

```bash
# Switch to active protection & automatic failover
./pulpo --guard

# Verify proxy health
curl http://127.0.0.1:8069/health
```

### 4. 100% Local Privacy & Tamper-Proof Audit (`--verify-audit`)

Enterprise and regulated agency clients demand verifiable security without sending their data to a third-party observability SaaS:

- **Zero Content Persistence:** Prompt and response bodies are never written to disk.
- **Automatic DLP Redaction:** API keys, bearer tokens, and sensitive credentials are masked with `[REDACTED]` before hitting any log line.
- **Cryptographic Audit Chain:** Every guard decision and failover event is appended to `.pulpo/audit.log` in a FIPS 180-4 `SHA-256` hash chain. Verify integrity at any time:

```bash
./pulpo --verify-audit
# Exits 0 (AUDIT_OK) if intact, or non-zero if a single byte was tampered with.
```

---

## Quick Integration (2 Minutes)

### 1. n8n & Make (`HTTP / OpenAI Chat Model`)

Point any OpenAI-compatible node in **n8n** or **Make** to your local or VPS Pulpo instance:

| Setting | Value |
| :--- | :--- |
| **Base URL** | `http://127.0.0.1:8069/v1` (or `http://<your-vps-ip>:8069/v1`) |
| **Auth Header (`--guard` mode)** | `X-Shield-Key: <your_PULPO_AUTH_KEY>` |
| **Workflow Isolation Header** | `X-Shield-Channel: <client-or-workflow-name>` |

See [examples/n8n-config.md](examples/n8n-config.md) for a step-by-step n8n & Make setup walkthrough and `.env` template.

### 2. MCP Clients (Claude Desktop, Cursor, Windsurf, Antigravity)

Pulpo also runs as a local MCP JSON-RPC 2.0 `stdio` shield (`--mcp-stdio`) or auto-configures discovered IDEs via `--install-mcp`. See [examples/mcp.json](examples/mcp.json) for a drop-in configuration snippet.

---

## 48-Hour Silent Audit Offer for Automation Agencies

Want to see how much your agency's n8n, Make, or MCP workflows are silently losing to retry loops and provider errors, with **zero risk to live production traffic**?

1. **48-Hour Passive Deployment (`--simulate`):** We deploy Pulpo alongside your existing workflows in passive shadow mode. Zero requests are blocked.
2. **Executive Savings Report (`--report`):** After 48 hours, you receive a verified breakdown of total requests, runaway loop events, provider errors, and exact USD wasted per workflow.
3. **Production Commercial Licensing (`--guard`):** Upgrade to a multi-client agency license with full deployment, per-workflow isolation, auto-failover, and tamper-evident `SHA-256` client compliance reporting.

**To request a 48-Hour Silent Audit or Commercial Agency License:**
Contact the maintainer via email (`feamine709@gmail.com`) or GitHub (`feamine709-byte`) with your workflow stack (n8n / Make / MCP) and approximate monthly LLM volume.

---

## Security & Licensing

- **Security Policy:** See [SECURITY.md](SECURITY.md) for vulnerability disclosure and architecture guarantees.
- **License:** Pulpo is commercial software distributed under a Proprietary Commercial License. See [LICENSE](LICENSE) for full terms.

---

## Official Website & Legal Policies

- **Official Website:** https://feamine709-byte.github.io
- **Terms of Service:** https://feamine709-byte.github.io/terms.html
- **Privacy Policy:** https://feamine709-byte.github.io/privacy.html
- **Refund Policy:** https://feamine709-byte.github.io/refund.html
