# n8n & Make Drop-In Integration Guide

Integrate Pulpo with your existing **n8n** or **Make** workflows in under 2 minutes without rewriting prompts or changing agent logic.

---

## 1. Configure `.env` on Your Server

Place `.env` next to the `pulpo` (Linux) or `pulpo.exe` (Windows) binary:

```env
PULPO_BIND=127.0.0.1:8069
PULPO_DATA_DIR=.pulpo
PULPO_AUTH_KEY=replace_with_a_strong_random_secret

# Primary LLM Provider
PRIMARY_BASE_URL=https://api.openai.com/v1
PRIMARY_API_KEY=replace_with_primary_api_key
PRIMARY_MODEL=gpt-4o

# Automatic Failover Provider (triggered on HTTP 429, 502, 503, 504)
FALLBACK_BASE_URL=https://openrouter.ai/api/v1
FALLBACK_API_KEY=replace_with_fallback_api_key
FALLBACK_MODEL=anthropic/claude-3.5-sonnet
```

Start Pulpo in passive Shadow / Simulate Mode first (included in the 30-Day Production Pilot; forwards all live traffic with zero blocking):

```bash
./pulpo --simulate
```

Once your Shadow Burn Report (`./pulpo --report`) is reviewed, switch to active enforcement and auto-failover:

```bash
./pulpo --guard
```

---

## 2. n8n Configuration (OpenAI Chat Model / HTTP Request Node)

1. Open your **OpenAI API** credentials (or **HTTP Request** node) in n8n.
2. Set **Base URL** to:
   ```text
   http://127.0.0.1:8069/v1
   ```
   *(If n8n runs in Docker on the same Linux host, use `http://host.docker.internal:8069/v1` or bind Pulpo to your private bridge interface.)*
3. Add the following custom HTTP headers:
   - `X-Shield-Key`: `<your PULPO_AUTH_KEY>` *(required in `--guard` mode)*
   - `X-Shield-Channel`: `<client_name>-<workflow_name>` *(isolates each workflow's loop detector and latency baseline)*

### Example `curl` Verification

```bash
curl -X POST http://127.0.0.1:8069/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-Shield-Key: replace_with_a_strong_random_secret" \
  -H "X-Shield-Channel: client-acme-lead-qualifier" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Reply with OK"}]
  }'
```

---

## 3. Make (Integromat) Configuration

1. In your Make scenario, select your **OpenAI** or **HTTP - Make a Request** module.
2. Point the request endpoint to:
   ```text
   http://<your-vps-ip-or-private-tunnel>:8069/v1/chat/completions
   ```
3. Add headers:
   - `Content-Type`: `application/json`
   - `X-Shield-Key`: `<your PULPO_AUTH_KEY>`
   - `X-Shield-Channel`: `<scenario-name>`

---

## 4. Audit Verification & Health Check

```bash
# Check live proxy health
curl http://127.0.0.1:8069/health

# Print USD savings & loop-waste report
./pulpo --report

# Verify tamper-evident SHA-256 audit log
./pulpo --verify-audit
```
