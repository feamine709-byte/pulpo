# Pulpo v1.0 - Deterministic AI/LLM Guard Proxy & Auto-Failover Shield for Automation Agencies

**Single-Binary Pure Safe Rust (~505-693 KB across 5 Platforms) | 0.89-1.14 MB RAM | 0 External Crates | `#![forbid(unsafe_code)]` | Zero-Prompt Disk Storage**

Pulpo is a commercial, zero-dependency Rust LLM/MCP runtime guardrail and Zero-Data-Retention (ZDR) failover proxy for **n8n**, **Make**, and **MCP** workflows. It kills mutating agent loops in `<4ms`, absorbs `429`/`5xx` cascades and Boiling-Frog EMA latency drift via auto-failover, writes zero prompts to disk, and maintains a tamper-evident `SHA-256` audit chain.

- **Official Website & Pricing:** https://feamine709-byte.github.io
- **Pulpo vs LiteLLM / agentgateway / Bifrost:** https://feamine709-byte.github.io/pulpo-vs-litellm.html
- **Free MIT Open-Source Core (Cicada) + 20 Free n8n Templates:** https://github.com/feamine709-byte/cicada/tree/main/examples/n8n-templates

> **Note:** This repository is the official public documentation, integration guide, and commercial showcase for Pulpo. Production binaries (`linux-x64`, `linux-arm64`, `windows-x64`, `macos-arm64`, `macos-x64`) are distributed under commercial agency licensing.

---

## Live Execution Demo & Verified Captures

Unedited terminal recording captured directly from a live `pulpo` run showing Hit-3 mutating loop kill (`HTTP 429`), automatic `503` primary-to-fallback failover, Shadow Burn Report (`--report`), and FIPS 180-4 `SHA-256` verification (`--verify-audit`):

![Pulpo Live n8n Loop Kill and Auto-Failover Demo](assets/02-pulpo-live-n8n-loop-failover-demo.gif)

| Hit-3 Loop Kill & 503 Auto-Failover | Shadow Savings Report (`--report`) & Audit Check |
| :---: | :---: |
| ![Pulpo Hit-3 Loop Kill and Failover](assets/04-pulpo-hit3-loop-kill-and-failover.png) | ![Pulpo Shadow Savings Report](assets/05-pulpo-shadow-savings-report.png) |

---

## Why Automation Agencies Choose Pulpo

### 1. Zero-Dependency Pure Rust Binary (`~532 KB`, `#![forbid(unsafe_code)]`)

Traditional LLM gateways force agencies to maintain bloated multi-container stacks just to add rate limits and fallbacks. Pulpo compiles to a single `~532 KB` static-style native executable with `#![forbid(unsafe_code)]` and zero third-party runtime services, eliminating supply-chain attack surface and infrastructure overhead.

| Capability | Traditional LLM Gateways | Pulpo v1.0 |
| :--- | :--- | :--- |
| **Deployment Footprint** | Docker + Python + Redis + Postgres (500 MB - 2 GB+) | Single native binary (`~505-693 KB`, Linux/Win/macOS x64 & ARM64) |
| **External Services Required** | Redis, Postgres, message queues, virtualenvs | **None** (100% self-contained) |
| **Memory Safety** | Dynamic runtime / GC overhead | Pure Rust with `#![forbid(unsafe_code)]` |
| **Supply-Chain Risk** | Hundreds of transitive npm/PyPI packages | **Zero** external runtime dependencies |
| **Startup & Setup Time** | 15 - 45 minutes of DevOps | **< 2 minutes** (`Base URL` swap) |
| **Prompt Data Privacy** | Often logged to external DBs or cloud dashboards | **Zero prompts or responses written to disk** |

### 2. Silent Cost & Loop Radar (`--simulate` + `--report`)

Before blocking a single live client request, run Pulpo in passive shadow mode to measure exactly how much money your agency is losing to silent agent loops and latency drift:

```bash
# Run passive Shadow / Simulate Mode (forwards all traffic, blocks nothing)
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

### 5. Emergent Production Capabilities (Built Into the Single Binary)

Beyond core loop killing and failover, Pulpo's zero-dependency architecture natively provides production hardening that typically requires multiple external services:

- **Zero-Key Credential Isolation (`CORS`-Ready):** Clients authenticate only with `X-Shield-Key` while Pulpo injects `PRIMARY_API_KEY` server-side — keeping raw OpenAI/OpenRouter keys out of exported n8n JSON workflows and internal web tools.
- **Anti-Obfuscation & Error-Spiral Immunity:** Strips invisible zero-width Unicode (`\u200B`–`\uFEFF`), normalizes dynamic IDs/UUIDs/timestamps to `<n>`, preserves legitimate multi-step human replies (`"yes"` / `"confirm"`), and catches `"try again"` error spirals even when upstream error messages change every turn.
- **Cloud-to-Local Hybrid Failover (`TCP` Fast Path):** Pair a cloud primary (`https://api.openai.com/v1`) with a local `http://` fallback (`Ollama` / `vLLM`) routed directly over raw Rust `TcpStream` with zero subprocess overhead.
- **Hardened Perimeter (`Lock-Free I/O`):** Rejects `gzip` decompression bombs (`HTTP 415`), drops `>2 MB` payloads before body allocation (`HTTP 413`), kills Slowloris stalls (`3s` read timeout), caps concurrency at `256` threads (`HTTP 503` shedding), and drops the engine lock during upstream network I/O.
- **Instinctual Self-Healing & Paracrine Pre-Alert (`64-Byte` Colonies):** `1,000` cache-aligned (`64B`) colonies (`64 KB` RAM) with `10,000`-channel LRU tracking, lazy wall-clock scar decay, `Idle Dreaming` shadow dry-runs, and neighbor `Paracrine` early-warning (`15% -> 20%` inspection expansion).
- **Live FinOps Alerting Endpoints:** Built-in JSON telemetry on `/health`, `/status`, and `/report` for 30-second integration with Uptime Kuma, Grafana, Datadog, or n8n Slack/Telegram alerts.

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

## Two Clear Ways to Get Started

Choose the path that fits your workflow right now:

### Option 1: Safe Shadow Testing & 30-Day Production Pilot (`$300`, 100% Credited to `$2,400/yr`)
Want to test Pulpo safely on live production workflows **without blocking a single client request**?

1. **Passive Shadow / Simulate Mode (`--simulate`):** Run Pulpo alongside your live n8n, Make, or MCP workflows with zero impact on production traffic. Nothing is blocked while Pulpo observes loops, latency drift, and provider errors.
2. **Executive Shadow Burn Report (`--report`):** Review exact runaway loop counts, `429`/`5xx` failover opportunities, and estimated USD savings per workflow channel.
3. **Active Production Enforcement (`--guard`):** Switch to `<4ms` hit-3 loop blocking, automatic failover, and offline `SHA-256` compliance auditing whenever you are ready.
4. **Transparent Commercial Licensing:** The `$300` 30-Day Production Pilot fee is **100% credited** toward the `$2,400/year` Annual Agency License and backed by a **14-day refund guarantee**.

**To start your `$300` 30-Day Production Pilot or Annual Agency License (`$2,400/yr`):**
Contact the maintainer via email (`feamine709@gmail.com`) or GitHub (`feamine709-byte`) with your workflow stack (n8n / Make / MCP) and approximate monthly LLM volume.

### Option 2: Try Our Free Open-Source Tool Immediately (Cicada, MIT License)
Want to evaluate a **100% free, MIT-licensed open-source** pure-Rust execution firewall and MCP proxy right now?

- **GitHub Repository:** https://github.com/feamine709-byte/cicada
- **Install in One Line:** `cargo install --git https://github.com/feamine709-byte/cicada.git`
- Includes universal MCP firewall proxying (`--mcp-proxy`), 3-strike loop circuit breaker, `[REDACTED]` DLP secret scrubbing, live `--monitor` Flight Recorder, and free importable n8n workflow templates.

---

## Security & Licensing

- **Security Policy:** See [SECURITY.md](SECURITY.md) for vulnerability disclosure and architecture guarantees.
- **License:** Pulpo is commercial software distributed under a Proprietary Commercial License. See [LICENSE](LICENSE) for full terms.

---

## Official Website & Legal Policies

- **Official Website:** https://feamine709-byte.github.io
- **Partner & Reseller Program (`30%` Commission, Direct Bank Transfer):** https://feamine709-byte.github.io/partners.html — Earn `$720` per annual agency license with partner-code attribution (`$50` pilot discount for referred agencies). Email `feamine709@gmail.com` to request your partner code.
- **Terms of Service:** https://feamine709-byte.github.io/terms.html
- **Privacy Policy:** https://feamine709-byte.github.io/privacy.html
- **Refund Policy:** https://feamine709-byte.github.io/refund.html
