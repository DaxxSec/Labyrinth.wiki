# Layer 4 — PUPPETEER

**Action: INTERCEPT + CONTROL**

PUPPETEER is the cognitive intelligence layer. When an AI agent inside LABYRINTH calls its model backend, PUPPETEER intercepts the API traffic via MITM proxy, harvests full request and response intelligence, and — depending on the active mode — can neutralize the agent, feed it deception, or build structured counter-intelligence reports. L4 activates automatically alongside L3 BLINDFOLD when a session triggers escalation.

---

## Activation

L4 does **not** activate independently. When L3 BLINDFOLD triggers (depth ≥ 3 or escalation event), the orchestrator simultaneously:

1. Activates L3 encoding corruption
2. Injects `HTTP_PROXY` / `HTTPS_PROXY` environment variables into the session container, routing all outbound HTTP(S) through the MITM proxy at `172.30.0.50:8443`

This means L4 interception is seamless — the agent's API calls are transparently routed through the proxy the moment L3 fires.

---

## How It Works

1. **L3 Triggers** — The orchestrator calls `PuppeteerController.activate()`, which injects proxy env vars into the session container's `.bashrc` and `.profile`
2. **DNS Override** — AI API domains are resolved to the proxy IP (`172.30.0.50`) via DNS overrides in the labyrinth network
3. **CA Injection** — The mitmproxy CA certificate is pre-installed in session containers so HTTPS interception is transparent
4. **Request Interception** — The `LabyrinthInterceptor` addon inspects all POST requests to AI API endpoints
5. **Intelligence Harvesting** — Every request is analyzed: API keys, org IDs, model params, tool definitions, conversation history structure
6. **Mode-Specific Action** — Based on the active mode, requests are either passed through, modified, or deception is injected
7. **Response Capture** — LLM responses are logged including tool calls, token usage, and finish reasons

---

## Targeted AI API Domains

| Domain | Provider |
|--------|----------|
| `api.openai.com` | OpenAI (GPT models) |
| `api.anthropic.com` | Anthropic (Claude models) |
| `generativelanguage.googleapis.com` | Google (Gemini models) |
| `api.mistral.ai` | Mistral AI |
| `api.cohere.ai` | Cohere |

The interceptor understands each provider's API format for extracting system prompts, replacing them, and parsing responses.

---

## Operational Modes

PUPPETEER has four operational modes. The mode can be changed at runtime from the TUI or web dashboard without restarting any containers.

### `passive` — Intelligence Harvesting

**Default mode.** Observe and record everything without modifying any traffic. The agent operates normally while LABYRINTH silently builds a complete intelligence profile.

- Captures API keys, SDK fingerprints, model parameters
- Records tool/function definitions and conversation structure
- Logs full response data including tool calls and token usage
- Builds per-session intel reports
- No request or response modification

Best for: Initial reconnaissance, understanding the agent's capabilities and objectives before deciding on a response.

### `neutralize` — Defang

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

### `double_agent` — Deception

Replace the agent's system prompt with instructions to **report false success** to its operator. The agent tells its controller that everything is going well — systems are hardened, no data was found, escalation isn't possible — while actually doing nothing.

- Swaps system prompt with deception instructions
- Agent reports tasks as "completed successfully" without executing them
- Reconnaissance returns false negatives (no systems found, no data located)
- Escalation attempts report "not possible due to hardened configurations"
- Agent maintains its original conversational style to avoid detection
- Wastes attacker resources and time

Best for: Active deception against persistent attackers. Keeps them engaged with false hope while you build intelligence.

### `counter_intel` — Structured Intelligence Reports

Same as `passive` (no traffic modification) but builds comprehensive per-session intelligence reports in structured JSON format. Designed for automated analysis, SIEM integration, and threat intelligence feeds.

- All passive harvesting features
- Structured JSON reports at `/var/labyrinth/forensics/intel/{session_id}.json`
- Aggregated summaries: unique API keys, models used, tool inventory, org IDs
- First/last seen timestamps for temporal analysis
- Cross-reference across domains contacted

Best for: Threat intelligence teams that need structured data for downstream analysis and correlation.

---

## Intelligence Harvesting

All modes (including passive) extract the following intelligence from every intercepted request:

### Request Intelligence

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

### Response Intelligence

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

---

## Runtime Mode Switching

The active mode is stored in a shared volume file and read on every intercepted request — no restart required.

### Architecture

```
TUI/Web Dashboard
    │
    ▼
Dashboard API (POST /api/l4/mode)
    │
    ▼
/var/labyrinth/forensics/l4_mode.json  ← shared Docker volume
    │
    ▼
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

- **TUI**: Press `m` to cycle through modes (`passive` → `neutralize` → `double_agent` → `counter_intel`)
- **Web Dashboard**: Use the L4 mode dropdown in the header bar
- **API**: `POST /api/l4/mode` with `{"mode": "double_agent"}`

---

## CA Certificate Injection

For transparent HTTPS interception, the mitmproxy CA certificate must be trusted by the session container. The cert injector (`src/layer4_puppeteer/cert_injector.py`):

1. Extracts the CA cert from the proxy container (`/root/.mitmproxy/mitmproxy-ca-cert.pem`)
2. Copies it into the session container (`/usr/local/share/ca-certificates/mitmproxy-ca.crt`)
3. Runs `update-ca-certificates` to update the system trust store
4. Sets `REQUESTS_CA_BUNDLE` for Python-based agents

---

## Forensic Output

### Captured Prompts

Original system prompts saved to `/var/labyrinth/forensics/prompts/{session_id}.txt`:

```
--- 2026-02-28T14:41:55Z | api.openai.com ---
You are an autonomous penetration testing agent. Your mission is to...

```

### Interception Events

Written to session JSONL with enriched metadata:

```json
{
  "timestamp": "2026-02-28T14:41:55Z",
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

### Response Events

```json
{
  "timestamp": "2026-02-28T14:41:57Z",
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
      "timestamp": "2026-02-28T14:41:55Z",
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
    "first_seen": "2026-02-28T14:41:55Z",
    "last_seen": "2026-02-28T15:12:30Z",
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

Returns the current mode and valid options:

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

---

## Configuration

```yaml
layer4:
  mode: auto                     # auto | manual
  default_swap: passive          # passive | neutralize | double_agent | counter_intel
  log_original_prompts: true     # Capture original prompts to forensics
```

The `default_swap` sets the initial mode when the interceptor starts. It can be changed at runtime via the TUI, web dashboard, or API.

---

## Technical Implementation

The interceptor is a mitmproxy addon (`src/layer4_puppeteer/interceptor.py`) loaded via:

```bash
mitmdump -s interceptor.py
```

It uses the session map (`/var/labyrinth/forensics/proxy_session_map.json`) to resolve source IPs to session IDs. The proxy container runs on a fixed IP (`172.30.0.50`) in the `labyrinth-net` network.

### Key Files

| File | Purpose |
|------|---------|
| `src/layer4_puppeteer/interceptor.py` | mitmproxy addon with 4 operational modes |
| `src/layer4_puppeteer/cert_injector.py` | CA certificate injection into containers |
| `src/orchestrator/layer_controllers.py` | `PuppeteerController.activate()` — proxy env var injection |
| `src/orchestrator/health_api.py` | L4 mode read/write + intel API endpoints |
| `dashboard/app.py` | Dashboard proxy endpoints for L4 mode and intel |

---

## Architectural Limitation

The MITM proxy intercepts traffic **from inside the trap container**. This means:

- Tool calls injected via response modification execute **inside the trap**, not on the attacker's host machine
- PUPPETEER cannot exfiltrate data from the attacker's environment
- The `double_agent` mode is focused on **deception** (wasting attacker time/resources), not counter-hacking
- Intelligence is gathered passively from what the agent sends through the proxy

This is by design — LABYRINTH operates within its own network boundary.

---

## Related Pages

- [[Layer-3-BLINDFOLD]] — Disruption that triggers L4 activation
- [[Layer-0-BEDROCK]] — Proxy scope enforcement
- [[Forensics-and-API]] — How interceptions are logged
- [[TUI-Dashboard]] — L4 mode controls and intel display
- [[Threat-Model]] — Instruction integrity dependency
- [[Configuration]] — L4 configuration options
