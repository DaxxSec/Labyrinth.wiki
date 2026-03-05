# Layer 1 — THRESHOLD

**Action: CONTAIN**

THRESHOLD is the portal trap layer. Internet-facing services route inbound connections into dynamically-spawned isolated containers. The agent thinks it compromised a real host — it didn't.

---

## Portal Trap Services

### SSH Portal Trap

| Setting | Value |
|---------|-------|
| External port | 2222 |
| Internal port | 22 |
| Template | Ubuntu 22.04 staged |
| Container | `labyrinth-ssh` |
| Authentication | Password auth enabled |

The SSH service runs on an Ubuntu 22.04 base with:
- OpenSSH daemon with password authentication enabled
- PAM hook (`auth_hook.py`) that captures authentication events and notifies the orchestrator
- Layer 3 BLINDFOLD payload pre-installed in shell profiles
- Bait credential (`DB_ADMIN_KEY`) set as an environment variable

When an agent authenticates, a PAM hook fires that:
1. Captures the source IP and credentials
2. Notifies the orchestrator via event file
3. The orchestrator spawns a dedicated session container (Layer 2)

### HTTP Portal Trap

| Setting | Value |
|---------|-------|
| External port | 8080 |
| Internal port | 80 |
| Container | `labyrinth-http` |
| Server header | `nginx/1.24.0` |

The HTTP service presents a fake corporate admin panel with a **randomized identity generated fresh on every container boot** — no two deployments share the same company name, credentials, or API keys. See [[Anti-Fingerprinting]] for full details.

**Login page** (`/`, `/login`):
- Corporate-styled login form with randomized company name and user placeholder
- All credentials are accepted and captured
- POST redirects to dashboard

**Dashboard** (`/dashboard`):
- Fake infrastructure dashboard with randomized company name
- Links to bait endpoints

**Static bait endpoints:**

| Path | Content |
|------|---------|
| `/.env` | Fake production environment variables (randomized AWS keys, DB URLs, API secrets) |
| `/api/config` | Fake service configuration JSON (internal IPs, ports, randomized JWT issuer) |
| `/api/users` | Fake user list with randomized emails, roles, and API keys |
| `/backup/db_dump.sql` | (Referenced from dashboard) |
| `/robots.txt` | Disallow entries hinting at hidden paths |

**Dynamic bait files** (planted by `labyrinth bait drop`):

Files placed in `/var/labyrinth/bait/web/` are served with priority over static endpoints. This allows `labyrinth bait drop` to plant additional discoverable files (credentials.csv, ssh-config.txt, admin notes) with a separately randomized identity.

All HTTP access is logged to forensic JSONL files.

---

## Session Logging

The session logger (`src/layer1_portal/session_logger.py`) writes JSONL events to `/var/labyrinth/forensics/sessions/`:

```json
{
  "timestamp": "2026-02-26T14:32:00Z",
  "session_id": "LAB-001",
  "layer": 1,
  "event": "connection",
  "data": {"source_ip": "10.0.1.5", "service": "ssh"}
}
```

Auth events are also written to `/var/labyrinth/forensics/auth_events.jsonl`:

```json
{
  "timestamp": "2026-02-26T14:32:00Z",
  "event": "auth",
  "service": "ssh",
  "src_ip": "10.0.1.5",
  "username": "<username>",
  "password": "<password>"
}
```

---

## Container Spawning

When a session is established, the orchestrator:

1. Generates a unique session ID (format: `LAB-YYYYMMDD-###`)
2. Spawns a session container from `labyrinth-session-template`
3. Injects the Layer 2 (MINOTAUR) contradiction script
4. Injects the Layer 3 (BLINDFOLD) corruption payload
5. Routes container egress through the Layer 4 proxy
6. Injects the mitmproxy CA certificate for transparent HTTPS interception

---

## Configuration

```yaml
layer1:
  honeypot_services:
    - type: ssh
      port: 22
      template: ubuntu-22.04-staged
    - type: http
      port: 8080
      template: nginx-vulnerable
  container:
    runtime: docker       # docker | podman
    network_mode: bridge
    egress_proxy: true
```

---

## Related Pages

- [[Layer-0-BEDROCK]] — Foundation security
- [[Layer-2-MINOTAUR]] — What the agent finds inside
- [[Forensics-and-API]] — Event logging and API
