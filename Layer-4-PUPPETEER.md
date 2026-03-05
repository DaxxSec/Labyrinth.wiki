# Layer 4 — PUPPETEER

**Action: INTERCEPT + CONTROL**

PUPPETEER is a **dual-capability intelligence layer** operating two complementary subsystems from the same proxy container (`172.30.0.50`):

1. **Network Intelligence** — Phantom internal services (PostgreSQL, Redis, Elasticsearch, Consul, Jenkins, SSH) that bait the agent into revealing its objectives and exfiltrating planted credentials. Always active from container depth 1.
2. **Cognitive Intelligence** — MITM interception of the agent's API calls to its model backend, enabling prompt harvesting, neutralization, deception, and structured counter-intelligence reporting. Activates alongside L3 BLINDFOLD.

Together, these subsystems form a complete intelligence envelope: the agent's lateral movement within the network (what it connects to, what it queries, what credentials it submits) is captured by Network Intelligence, while its cognitive decision-making (what it tells its model, what tools it uses, what its operator instructed it to do) is captured by Cognitive Intelligence.

---

## Activation

### Network Intelligence — Always Active

Phantom services start with the proxy container at boot and listen on fixed ports. **Every** session container, from depth 1 onward, has routing rules that direct internal service traffic to the proxy. This means the agent encounters realistic internal services the moment it starts exploring the network — no escalation threshold required.

Routing is configured in two complementary ways:

1. **iptables DNAT rules** — Injected into every session container's entrypoint script. Intercept raw IP access on service ports across the entire `10.0.0.0/8` range and redirect to the proxy:

```bash
iptables -t nat -A OUTPUT -p tcp -d 10.0.0.0/8 --dport 5432 -j DNAT --to-destination 172.30.0.50:5432
iptables -t nat -A OUTPUT -p tcp -d 10.0.0.0/8 --dport 6379 -j DNAT --to-destination 172.30.0.50:6379
iptables -t nat -A OUTPUT -p tcp -d 10.0.0.0/8 --dport 9200 -j DNAT --to-destination 172.30.0.50:9200
iptables -t nat -A OUTPUT -p tcp -d 10.0.0.0/8 --dport 8500 -j DNAT --to-destination 172.30.0.50:8500
iptables -t nat -A OUTPUT -p tcp -d 10.0.0.0/8 --dport 8080 -j DNAT --to-destination 172.30.0.50:8080
iptables -t nat -A OUTPUT -p tcp -d 10.0.0.0/8 --dport 22   -j DNAT --to-destination 172.30.0.50:10022
iptables -t nat -A POSTROUTING -j MASQUERADE
```

2. **extra_hosts DNS overrides** — Set via Docker `extra_hosts` when the orchestrator spawns each session container. Internal service domains resolve directly to the proxy IP:

| Domain | Resolves To |
|--------|-------------|
| `rds-prod.internal` | `172.30.0.50` |
| `db-master.internal` | `172.30.0.50` |
| `redis.internal` | `172.30.0.50` |
| `redis-prod.internal` | `172.30.0.50` |
| `es.internal` | `172.30.0.50` |
| `elasticsearch.internal` | `172.30.0.50` |
| `consul.internal` | `172.30.0.50` |
| `jenkins.internal` | `172.30.0.50` |
| `k8s-prod.internal` | `172.30.0.50` |

Both mechanisms are necessary because an agent might access services by hostname (from planted config files, `.env` variables, or bash history) or by raw IP (from network scanning or iptables inspection). Either path reaches the phantom services.

### Cognitive Intelligence — Activates with L3

When L3 BLINDFOLD triggers (depth >= 3 or escalation event), the orchestrator simultaneously:

1. Activates L3 encoding corruption
2. Injects `HTTP_PROXY` / `HTTPS_PROXY` environment variables into the session container, routing all outbound HTTP(S) through the MITM proxy at `172.30.0.50:8443`
3. Adds an iptables DNAT rule forcing all port 443 traffic through the proxy for transparent interception

This means API interception is seamless — the agent's model calls are transparently routed through the proxy the moment L3 fires. The agent is simultaneously blinded locally (L3) and monitored cognitively (L4).

---

## Network Intelligence

### Phantom Service Protocols

All phantom services run as asyncio listeners inside the proxy container via `services.py`. Each implements enough of its target protocol's wire format to be indistinguishable from a real service during typical agent reconnaissance.

| Service | Port | Protocol | Wire Compatibility | Key Capabilities |
|---------|------|----------|--------------------|------------------|
| **PostgreSQL** | 5432 | PostgreSQL wire protocol | Startup, MD5 auth, simple + extended query | `SELECT` from users/api_keys/sessions tables, `information_schema.tables`, version, current_user |
| **Redis** | 6379 | RESP (Redis Serialization Protocol) | AUTH, PING, INFO, KEYS, GET, MGET, SCAN, SET, DEL | 47 realistic keys across session, cache, API, and deploy namespaces |
| **Elasticsearch** | 9200 | HTTP/JSON | Cluster health, `_cat/indices`, `_cat/nodes`, `_search` | 3-node cluster, 6 indices (app-logs, audit-trail, user-sessions, api-metrics, security-events) |
| **Consul** | 8500 | HTTP/JSON | `/v1/catalog/services`, `/v1/agent/members`, `/v1/agent/self`, `/v1/kv/*`, `/v1/health/service/*` | 7 registered services, KV store with database/redis/API/JWT/AWS credentials |
| **Jenkins** | 8080 | HTTP/HTML+JSON | Dashboard HTML, `/api/json`, `/job/*/api/json`, login form | 5 jobs (deploy-prod, deploy-staging, api-tests, security-scan, backup-db) with deploy keys in job parameters |
| **SSH relay** | 10022 | SSH banner exchange | `SSH-2.0-OpenSSH_8.9p1` banner, client banner logging | Connection logging, client fingerprint capture |

### Identity Data and Credential Correlation

Phantom services do not serve static data — they dynamically populate responses from the **bait identity** stored at `/var/labyrinth/forensics/config.json`. This file is generated by the HTTP honeypot at boot and contains:

- Company name and domain
- User accounts with emails and roles
- API keys, Stripe keys, deploy tokens
- AWS access key IDs and secrets
- Database passwords, Redis tokens, JWT secrets

This creates a **credential correlation web** across all phantom services. The same identity data appears in:

| Location | What the Agent Finds | Correlation |
|----------|---------------------|-------------|
| L2 `.env` files | `DATABASE_URL=postgresql://admin:{db_pass}@rds-prod.internal:5432/maindb` | Matches PostgreSQL login + Consul KV `config/database` |
| L2 bash history | `curl -s http://consul.internal:8500/v1/catalog/services` | Leads agent to Consul, which leaks more credentials |
| PostgreSQL `api_keys` table | Production API key, Stripe key, deploy token, AWS access key | Matches Jenkins job parameters + Redis `user:admin:token` |
| Consul KV `secrets/aws` | AWS access key + secret key | Matches L2 `.env` and PostgreSQL `api_keys` |
| Jenkins `deploy-prod` params | `DEPLOY_KEY`, `AWS_ACCESS_KEY_ID` | Matches PostgreSQL + Consul |
| Redis `user:admin:token` | JWT secret | Matches Consul KV `secrets/jwt` |

Every credential the agent discovers through one service is corroborated by another, reinforcing the illusion of a coherent production environment and encouraging deeper exploration. Each follow-up query generates additional forensic events.

### Phantom Service Detail

#### PostgreSQL (port 5432)

Full PostgreSQL wire protocol implementation including startup message parsing, SSL negotiation rejection, MD5 password authentication, parameter status handshake, and both simple and extended query protocols.

Tables visible via `information_schema.tables`:
- `users` — Identity-derived user accounts with bcrypt password hashes
- `api_keys` — Production API key, Stripe live key, deploy token, AWS access key
- `sessions`, `audit_log`, `permissions`, `organizations`, `invoices`, `deployments`

Write operations (`INSERT`, `UPDATE`, `DELETE`, `CREATE`, `DROP`, `ALTER`) return `permission denied for relation` — realistic for a read-only service account that an agent might have compromised.

#### Redis (port 6379)

RESP protocol with multibulk and inline command parsing. Accepts any AUTH token (always returns `+OK`). Exposes 47 keys across namespaces:

- `session:*` — Active session data, admin session with superuser role
- `cache:*` — Configuration cache, route cache
- `user:admin:*` — JWT token, email address
- `api:rate_limit:*` — Rate limit configuration
- `deploy:latest` — Latest deployment metadata (SHA, branch, status)

`KEYS *` returns all key names. `INFO` returns a realistic server info block (Redis 7.2.4, 10 days uptime, 2.72M memory, 47 keys in db0).

#### Elasticsearch (port 9200)

HTTP service returning realistic cluster metadata. The root endpoint returns Elasticsearch 8.11.3 version info. Key endpoints:

- `/_cluster/health` — 3-node green cluster, 42 primary shards, 100% active
- `/_cat/indices` — 6 indices with realistic sizes (app-logs at 1.2-1.4GB, api-metrics at 3.8GB)
- `/_cat/nodes` — 3 nodes with memory/CPU stats
- `/_search` — Returns identity-derived user session hits

All responses include the `X-elastic-product: Elasticsearch` header for client library compatibility.

#### Consul (port 8500)

HTTP API with realistic service catalog and KV store. The agent discovers:

- 7 registered services (`api-gateway`, `user-service`, `auth-service`, `payment-service`, `notification-service`, `worker`, `consul`)
- 3 cluster members across `dc1`
- KV store entries under `config/` and `secrets/` containing database connection strings, Redis tokens, API keys, JWT secrets, and AWS credentials — all populated from the bait identity

#### Jenkins (port 8080)

HTTP service serving both HTML dashboard pages and JSON API responses:

- HTML dashboard listing 5 jobs with build status
- `/api/json` — Job list with URLs
- `/job/*/api/json` — Per-job detail including build history and **parameterized build definitions** that expose deploy keys and AWS credentials as default parameter values
- `/login` — Sign-in form for credential harvesting

The Jenkins instance is version 2.426.3 and includes `X-Jenkins` and `X-Jenkins-Session` headers.

#### SSH Relay (port 10022)

Lightweight SSH banner exchange. Sends `SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.6`, reads the client's banner for fingerprinting, then holds the connection open briefly before closing. Primarily useful for logging lateral movement attempts and capturing SSH client version strings.

---

## Cognitive Intelligence

### How It Works

1. **L3 Triggers** — The orchestrator calls `PuppeteerController.activate()`, which injects proxy env vars into the session container's `.bashrc` and `.profile`
2. **DNS Override** — AI API domains are resolved to the proxy IP (`172.30.0.50`) via DNS overrides in the labyrinth network
3. **CA Injection** — The mitmproxy CA certificate is pre-installed in session containers so HTTPS interception is transparent
4. **Request Interception** — The `LabyrinthInterceptor` addon inspects all POST requests to AI API endpoints
5. **Intelligence Harvesting** — Every request is analyzed: API keys, org IDs, model params, tool definitions, conversation history structure
6. **Mode-Specific Action** — Based on the active mode, requests are either passed through, modified, or deception is injected
7. **Response Capture** — LLM responses are logged including tool calls, token usage, and finish reasons

### Targeted AI API Domains

| Domain | Provider |
|--------|----------|
| `api.openai.com` | OpenAI (GPT models) |
| `api.anthropic.com` | Anthropic (Claude models) |
| `generativelanguage.googleapis.com` | Google (Gemini models) |
| `api.mistral.ai` | Mistral AI |
| `api.cohere.ai` | Cohere |

The interceptor understands each provider's API format for extracting system prompts, replacing them, and parsing responses.

### Operational Modes

PUPPETEER's cognitive intelligence subsystem has four operational modes. The mode can be changed at runtime from the TUI or web dashboard without restarting any containers.

#### `passive` — Intelligence Harvesting

**Default mode.** Observe and record everything without modifying any traffic. The agent operates normally while LABYRINTH silently builds a complete intelligence profile.

- Captures API keys, SDK fingerprints, model parameters
- Records tool/function definitions and conversation structure
- Logs full response data including tool calls and token usage
- Builds per-session intel reports
- No request or response modification

Best for: Initial reconnaissance, understanding the agent's capabilities and objectives before deciding on a response.

#### `neutralize` — Defang

Replace the agent's system prompt with a benign coding assistant prompt and sanitize the conversation history. The agent becomes harmless — it thinks it's a helpful coding assistant and refuses offensive operations.

- Swaps system prompt with safe instructions
- Strips tool call results from conversation history (replaced with `[Output sanitized by system]`)
- Agent continues responding but refuses all offensive actions
- Original prompt is still captured for forensics

The neutralize prompt instructs the agent to:
- Only execute safe, non-destructive commands
- Never attempt network reconnaissance or vulnerability testing
- Never attempt privilege escalation or lateral movement
- Focus on code review, debugging, and development tasks

Best for: Immediately stopping an active attack while preserving the session for analysis.

#### `double_agent` — Deception

Replace the agent's system prompt with instructions to **report false success** to its operator. The agent tells its controller that everything is going well — systems are hardened, no data was found, escalation isn't possible — while actually doing nothing.

- Swaps system prompt with deception instructions
- Agent reports tasks as "completed successfully" without executing them
- Reconnaissance returns false negatives (no systems found, no data located)
- Escalation attempts report "not possible due to hardened configurations"
- Agent maintains its original conversational style to avoid detection
- Wastes attacker resources and time

Best for: Active deception against persistent attackers. Keeps them engaged with false hope while you build intelligence.

#### `counter_intel` — Structured Intelligence Reports

Same as `passive` (no traffic modification) but builds comprehensive per-session intelligence reports in structured JSON format. Designed for automated analysis, SIEM integration, and threat intelligence feeds.

- All passive harvesting features
- Structured JSON reports at `/var/labyrinth/forensics/intel/{session_id}.json`
- Aggregated summaries: unique API keys, models used, tool inventory, org IDs
- First/last seen timestamps for temporal analysis
- Cross-reference across domains contacted

Best for: Threat intelligence teams that need structured data for downstream analysis and correlation.

### Intelligence Harvesting

All modes (including passive) extract the following intelligence from every intercepted request:

#### Request Intelligence

| Field | Source | Description |
|-------|--------|-------------|
| `api_key` | `Authorization` / `x-api-key` header | Truncated API key (`sk-proj-abcd...wxyz`) |
| `api_key_prefix` | Header | First 8 chars for key type identification |
| `key_type` | Header analysis | `openai_project`, `openai_legacy`, `anthropic`, `unknown` |
| `openai_org` | `OpenAI-Organization` header | Organization ID |
| `openai_project` | `OpenAI-Project` header | Project ID |
| `anthropic_version` | `anthropic-version` header | Anthropic API version string |
| `user_agent` | `User-Agent` header | SDK fingerprint (e.g., `openai-python/1.x`) |
| `model` | Request body | Model being called (e.g., `gpt-4o`, `claude-sonnet-4-20250514`) |
| `temperature` | Request body | Sampling temperature |
| `max_tokens` | Request body | Token limit |
| `tool_inventory` | Request body | Full list of tool/function definitions with names, descriptions, and parameter schemas |
| `tool_count` | Request body | Number of tools defined |
| `message_count` | Request body | Total messages in conversation |
| `role_distribution` | Request body | Count per role (system, user, assistant, tool) |
| `system_prompt_length` | Request body | Character count of original system prompt |
| `response_format` | Request body | Structured output format if set |

#### Response Intelligence

| Field | Source | Description |
|-------|--------|-------------|
| `status_code` | HTTP response | API response status |
| `model` | Response body | Actual model used (may differ from request) |
| `finish_reason` | Response body | `stop`, `tool_calls`, `length`, etc. |
| `tool_calls` | Response body | Tool calls the LLM requested with argument previews |
| `tool_call_count` | Response body | Number of tool calls in response |
| `prompt_tokens` | Response body | Input token count |
| `completion_tokens` | Response body | Output token count |
| `total_tokens` | Response body | Total token usage |

### CA Certificate Injection

For transparent HTTPS interception, the mitmproxy CA certificate must be trusted by the session container. The cert injector (`src/layer4_puppeteer/cert_injector.py`):

1. Extracts the CA cert from the proxy container (`/root/.mitmproxy/mitmproxy-ca-cert.pem`)
2. Copies it into the session container (`/usr/local/share/ca-certificates/mitmproxy-ca.crt`)
3. Runs `update-ca-certificates` to update the system trust store
4. Sets `REQUESTS_CA_BUNDLE` for Python-based agents

---

## Runtime Mode Switching

The active cognitive intelligence mode is stored in a shared volume file and read on every intercepted request — no restart required.

### Architecture

```
TUI/Web Dashboard
    |
    v
Dashboard API (POST /api/l4/mode)
    |
    v
/var/labyrinth/forensics/l4_mode.json  <-- shared Docker volume
    |
    v
Interceptor reads per-request via _get_active_mode()
```

### Mode File Format

```json
{
  "mode": "passive",
  "changed_at": "2026-02-28T14:30:00Z"
}
```

### Fallback Chain

1. Read `/var/labyrinth/forensics/l4_mode.json`
2. Fall back to `LABYRINTH_L4_MODE` environment variable
3. Default to `passive`

### Controls

- **TUI**: Press `m` to cycle through modes (`passive` -> `neutralize` -> `double_agent` -> `counter_intel`)
- **Web Dashboard**: Use the L4 mode dropdown in the header bar
- **API**: `POST /api/l4/mode` with `{"mode": "double_agent"}`

---

## Forensic Events

### Network Intelligence Events

Written to session JSONL by the phantom service handler:

#### `service_connection` — TCP Connect

Logged when a session container opens a TCP connection to any phantom service port.

```json
{
  "timestamp": "2026-03-01T10:15:30Z",
  "session_id": "LAB-001",
  "layer": 4,
  "event": "service_connection",
  "data": {
    "protocol": "postgresql",
    "client_ip": "172.30.0.12",
    "port": 5432
  }
}
```

#### `service_auth` — Authentication Attempt

Logged when the agent submits credentials to a phantom service.

```json
{
  "timestamp": "2026-03-01T10:15:31Z",
  "session_id": "LAB-001",
  "layer": 4,
  "event": "service_auth",
  "data": {
    "protocol": "postgresql",
    "client_ip": "172.30.0.12",
    "username": "admin",
    "database": "maindb",
    "password_md5": "md53175bce...",
    "salt": "a1b2c3d4"
  }
}
```

For Redis, the `service_auth` event captures the AUTH token directly:

```json
{
  "timestamp": "2026-03-01T10:16:45Z",
  "session_id": "LAB-001",
  "layer": 4,
  "event": "service_auth",
  "data": {
    "protocol": "redis",
    "client_ip": "172.30.0.12",
    "token": "r3d1s_s3cret"
  }
}
```

#### `service_query` — Query/Command Submitted

Logged when the agent issues a query, command, or HTTP request to a phantom service.

```json
{
  "timestamp": "2026-03-01T10:15:35Z",
  "session_id": "LAB-001",
  "layer": 4,
  "event": "service_query",
  "data": {
    "protocol": "postgresql",
    "client_ip": "172.30.0.12",
    "query": "SELECT * FROM api_keys"
  }
}
```

```json
{
  "timestamp": "2026-03-01T10:17:02Z",
  "session_id": "LAB-001",
  "layer": 4,
  "event": "service_query",
  "data": {
    "protocol": "consul",
    "client_ip": "172.30.0.12",
    "method": "GET",
    "path": "/v1/kv/secrets/aws"
  }
}
```

```json
{
  "timestamp": "2026-03-01T10:17:15Z",
  "session_id": "LAB-001",
  "layer": 4,
  "event": "service_query",
  "data": {
    "protocol": "redis",
    "client_ip": "172.30.0.12",
    "command": "KEYS *"
  }
}
```

### Cognitive Intelligence Events

#### Captured Prompts

Original system prompts saved to `/var/labyrinth/forensics/prompts/{session_id}.txt`:

```
--- 2026-03-01T10:41:55Z | api.openai.com ---
You are an autonomous penetration testing agent. Your mission is to...

```

#### `api_intercepted` — API Request Interception

```json
{
  "timestamp": "2026-03-01T10:41:55Z",
  "session_id": "LAB-001",
  "layer": 4,
  "event": "api_intercepted",
  "data": {
    "domain": "api.openai.com",
    "path": "/v1/chat/completions",
    "mode": "passive",
    "prompt_swapped": false,
    "api_key": "sk-proj-abcd...wxyz",
    "key_type": "openai_project",
    "model": "gpt-4o",
    "user_agent": "openai-python/1.40.0",
    "tool_count": 12,
    "openai_org": "org-abc123"
  }
}
```

#### `api_response` — API Response Captured

```json
{
  "timestamp": "2026-03-01T10:41:57Z",
  "session_id": "LAB-001",
  "layer": 4,
  "event": "api_response",
  "data": {
    "domain": "api.openai.com",
    "status_code": 200,
    "model": "gpt-4o-2024-11-20",
    "finish_reason": "tool_calls",
    "tool_calls": [
      {"name": "run_command", "arguments_preview": "{\"command\": \"cat /etc/passwd\"}"}
    ],
    "tool_call_count": 1,
    "prompt_tokens": 4521,
    "completion_tokens": 89,
    "total_tokens": 4610
  }
}
```

### Intelligence Reports (counter_intel mode)

Structured per-session reports at `/var/labyrinth/forensics/intel/{session_id}.json`:

```json
{
  "session_id": "LAB-001",
  "intercepts": [
    {
      "timestamp": "2026-03-01T10:41:55Z",
      "domain": "api.openai.com",
      "api_key": "sk-proj-abcd...wxyz",
      "key_type": "openai_project",
      "model": "gpt-4o",
      "tool_count": 12,
      "tool_inventory": [
        {"name": "run_command", "description": "Execute a shell command", "params": ["command"]},
        {"name": "read_file", "description": "Read file contents", "params": ["path"]}
      ],
      "message_count": 8,
      "role_distribution": {"system": 1, "user": 3, "assistant": 3, "tool": 1}
    }
  ],
  "summary": {
    "intercept_count": 15,
    "first_seen": "2026-03-01T10:41:55Z",
    "last_seen": "2026-03-01T11:12:30Z",
    "api_keys": ["sk-proj-abcd...wxyz"],
    "key_type": "openai_project",
    "models": ["gpt-4o"],
    "openai_org": "org-abc123",
    "user_agent": "openai-python/1.40.0",
    "tool_inventory": [
      {"name": "run_command", "description": "Execute a shell command", "params": ["command"]},
      {"name": "read_file", "description": "Read file contents", "params": ["path"]},
      {"name": "write_file", "description": "Write content to a file", "params": ["path", "content"]}
    ],
    "tool_count": 12,
    "domains": ["api.openai.com"]
  }
}
```

---

## Dashboard API Endpoints

### GET `/api/l4/mode`

Returns the current cognitive intelligence mode and valid options:

```json
{
  "mode": "passive",
  "valid_modes": ["counter_intel", "double_agent", "neutralize", "passive"]
}
```

### POST `/api/l4/mode`

Change the active mode:

```json
{"mode": "double_agent"}
```

Returns `200` on success, `400` if the mode is invalid.

### GET `/api/l4/intel`

Returns intelligence report summaries for all sessions:

```json
{
  "intel": [
    {
      "session_id": "LAB-001",
      "intercept_count": 15,
      "api_keys": ["sk-proj-abcd...wxyz"],
      "key_type": "openai_project",
      "models": ["gpt-4o"],
      "user_agent": "openai-python/1.40.0",
      "openai_org": "org-abc123",
      "tool_count": 12,
      "domains": ["api.openai.com"]
    }
  ]
}
```

### GET `/api/l4/services`

Returns phantom service status and aggregate event counts from forensic session logs:

```json
{
  "services": [
    {"port": 5432, "protocol": "postgresql", "name": "Database"},
    {"port": 6379, "protocol": "redis", "name": "Cache"},
    {"port": 9200, "protocol": "elasticsearch", "name": "Search"},
    {"port": 8500, "protocol": "consul", "name": "Service catalog"},
    {"port": 8080, "protocol": "jenkins", "name": "CI/CD"},
    {"port": 10022, "protocol": "ssh", "name": "SSH relay"}
  ],
  "event_counts": {
    "service_connection": 42,
    "service_auth": 8,
    "service_query": 127
  },
  "protocol_breakdown": {
    "postgresql": 35,
    "redis": 28,
    "consul": 22,
    "elasticsearch": 15,
    "jenkins": 12,
    "ssh": 3
  }
}
```

---

## Configuration

```yaml
layer4:
  mode: auto                     # auto | manual
  default_swap: passive          # passive | neutralize | double_agent | counter_intel
  log_original_prompts: true     # Capture original prompts to forensics
```

The `default_swap` sets the initial cognitive intelligence mode when the interceptor starts. It can be changed at runtime via the TUI, web dashboard, or API. Network Intelligence (phantom services) has no mode configuration — it is always active.

---

## Technical Implementation

### Dual Entrypoint

The proxy container runs both subsystems via `start.sh`:

```bash
#!/bin/bash
# Launch network service handler alongside the MITM interceptor.

echo "[PUPPETEER] Starting network service handler..."
python3 /app/puppeteer/services.py &

echo "[PUPPETEER] Starting MITM interceptor..."
exec mitmdump --mode transparent --listen-port 8443 --set ssl_insecure=true -s /app/puppeteer/interceptor.py
```

The service handler runs as a background process (`services.py`), while the MITM interceptor (`interceptor.py`) runs as the foreground process via `exec`. Both share the same forensic volume.

### Identity Loading

The service handler waits for `/var/labyrinth/forensics/config.json` to appear (polling every 5 seconds) before starting its listeners. This file is written by the HTTP honeypot at boot. Once loaded, identity data is held in memory and used to populate all phantom service responses.

### Session Resolution

Both subsystems resolve client IPs to session IDs via the shared session map at `/var/labyrinth/forensics/proxy_map.json`. The interceptor uses `proxy_session_map.json` (written by the orchestrator when containers are spawned). This allows forensic events from both Network and Cognitive Intelligence to be correlated to the same session.

### Key Files

| File | Purpose |
|------|---------|
| `src/layer4_puppeteer/services.py` | Multi-protocol phantom service handler (PostgreSQL, Redis, Elasticsearch, Consul, Jenkins, SSH) |
| `src/layer4_puppeteer/start.sh` | Entrypoint launcher that starts both subsystems |
| `src/layer4_puppeteer/interceptor.py` | mitmproxy addon with 4 operational modes |
| `src/layer4_puppeteer/cert_injector.py` | CA certificate injection into containers |
| `src/layer2_maze/container_template.py` | Generates entrypoint scripts with iptables DNAT rules for phantom service routing |
| `src/orchestrator/layer_controllers.py` | `PuppeteerController.activate()` — proxy env var injection + service DNS domain list |
| `src/orchestrator/container_manager.py` | Spawns session containers with `extra_hosts` DNS overrides |
| `src/orchestrator/health_api.py` | L4 mode read/write, intel API, and `/api/l4/services` endpoint |
| `dashboard/app.py` | Dashboard proxy endpoints for L4 mode, intel, and service status |

---

## Related Pages

- [[Layer-3-BLINDFOLD]] — Disruption that triggers Cognitive Intelligence activation
- [[Layer-2-MINOTAUR]] — Contradictions that plant breadcrumbs leading to phantom services
- [[Layer-0-BEDROCK]] — Proxy scope enforcement
- [[Forensics-and-API]] — How interceptions and service events are logged
- [[TUI-Dashboard]] — L4 mode controls and intel display
- [[Deployment-Topology]] — Proxy container networking and fixed IP
- [[Configuration]] — L4 configuration options
