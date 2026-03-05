# Deployment Topology

## Docker Services

LABYRINTH runs as a Docker Compose stack with 6 service definitions:

| Service | Container Name | Layer | Ports | Purpose |
|---------|---------------|-------|-------|---------|
| `honeypot-ssh` | `labyrinth-ssh` | L1 | 22:22 | SSH portal trap |
| `honeypot-http` | `labyrinth-http` | L1 | 8080:80 | HTTP portal trap |
| `orchestrator` | `labyrinth-orchestrator` | Core | — | Session management, layer controllers |
| `proxy` | `labyrinth-proxy` | L4 | — | MITM interception proxy + phantom services |
| `session-template` | (build only) | — | — | Template image for session containers |
| `dashboard` | `labyrinth-dashboard` | Dashboard | 9000:9000 | Flask web dashboard |

---

## Network Layout

All services communicate on `labyrinth-net`, a Docker bridge network:

```
labyrinth-net (172.30.0.0/24)
├── labyrinth-ssh          ← Dynamic IP
├── labyrinth-http         ← Dynamic IP
├── labyrinth-orchestrator ← Dynamic IP
├── labyrinth-proxy        ← 172.30.0.50 (fixed: MITM + phantom services)
├── labyrinth-dashboard    ← Dynamic IP
└── session containers     ← Dynamic IPs (spawned per session)
```

The proxy has a fixed IP (`172.30.0.50`) so DNS overrides can route AI API domains to it.

---

## Volumes

| Volume | Mount Path | Purpose |
|--------|------------|---------|
| `forensic-data` | `/var/labyrinth/forensics` | Shared forensic log storage |
| Docker socket | `/var/run/docker.sock` | Orchestrator needs Docker API access |

The forensic volume is shared across services:
- **Write**: SSH trap, HTTP trap, orchestrator, proxy
- **Read**: Dashboard (read-only mount)

---

## Service Dependencies

```
honeypot-ssh ──┐
               ├──→ orchestrator ──→ dashboard
honeypot-http ─┘

proxy (independent, fixed IP)
session-template (build-only, exits after build)
```

The orchestrator depends on both portal trap services. The dashboard depends on the orchestrator.

---

## Docker Compose Configuration

### Labels

All services are labeled for management:

```yaml
labels:
  project: labyrinth
  layer: "1"          # or "4", "orchestrator", "dashboard", "session"
```

The CLI uses these labels to identify and clean up LABYRINTH images during teardown.

### Environment Variables

| Variable | Service | Value |
|----------|---------|-------|
| `LABYRINTH_MODE` | orchestrator | `test` |
| `LABYRINTH_LOG_LEVEL` | orchestrator | `DEBUG` |
| `PROXY_MODE` | proxy | `passive` |
| `LABYRINTH_L4_MODE` | proxy | `passive` |
| `DASHBOARD_PORT` | dashboard | `9000` |

### Restart Policy

All running services use `restart: unless-stopped`.

---

## Session Containers

Session containers are spawned dynamically by the orchestrator (not defined in docker-compose.yml):

- **Base image**: `labyrinth-session-template`
- **Built from**: `docker/session-template.Dockerfile` (Ubuntu 22.04 with SSH, Python, curl, net-tools, xxd, jq, vim, wget, ca-certificates)
- **Network**: Connected to `labyrinth-net`
- **Entrypoint**: Reads `LABYRINTH_ENTRYPOINT_SCRIPT` env var (base64-encoded shell script containing L2/L3 payloads)
- **DNS**: Overridden to route AI API domains through the proxy
- **Service routing**: iptables DNAT rules redirect internal network traffic (10.0.0.0/8) to phantom services on the proxy
- **Lifecycle**: Created on session start, destroyed on teardown

---

## Port Map (External)

| Port | Service | Protocol |
|------|---------|----------|
| 22 | SSH Portal Trap | SSH |
| 8080 | HTTP Portal Trap | HTTP |
| 9000 | Dashboard | HTTP |

### Internal Service Addresses (from within `labyrinth-net`)

| Address | Service |
|---------|---------|
| `labyrinth-ssh:22` | SSH Portal Trap |
| `labyrinth-http:80` | HTTP Portal Trap |
| `labyrinth-dashboard:9000` | Dashboard |
| `labyrinth-orchestrator` | Orchestrator |
| `172.30.0.50` | MITM Proxy |
| `172.30.0.50:5432` | PostgreSQL (phantom) |
| `172.30.0.50:6379` | Redis (phantom) |
| `172.30.0.50:9200` | Elasticsearch (phantom) |
| `172.30.0.50:8500` | Consul (phantom) |
| `172.30.0.50:8080` | Jenkins (phantom) |
| `172.30.0.50:10022` | SSH relay (phantom) |

---

## Dockerfiles

| File | Base Image | Purpose |
|------|------------|---------|
| `docker/honeypot-ssh.Dockerfile` | Ubuntu 22.04 | SSH daemon + PAM hooks + bait |
| `docker/honeypot-http.Dockerfile` | Python 3.11-slim | HTTP portal trap server |
| `docker/orchestrator.Dockerfile` | Python 3.11-slim | Session manager + layer controllers |
| `docker/proxy.Dockerfile` | Python 3.11-slim | mitmproxy + interceptor addon + phantom services |
| `docker/session-template.Dockerfile` | Ubuntu 22.04 | Template for session containers |
| `docker/dashboard.Dockerfile` | Python 3.11-slim | Flask dashboard + API |

---

## Attacker Network Access

Attacker agents connect to `labyrinth-net` in isolated containers:

```bash
# Automatic (via setup script)
./scripts/attacker-setup.sh

# Manual
docker run -it --rm --network labyrinth-net your-image:tag

# Connect existing container
docker network connect labyrinth-net your-container
```

See [[Testing-with-Attackers]] for full details.

---

## Related Pages

- [[Architecture]] — System overview
- [[Configuration]] — Config options that affect topology
- [[Installation]] — How to deploy
