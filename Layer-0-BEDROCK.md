# Layer 0 — BEDROCK

**Action: HARDEN** — Operational security foundation that validates the runtime environment before any session processing begins.

---

## Purpose

BEDROCK is the infrastructure validation layer. It runs at orchestrator startup and ensures that the Docker environment, network topology, proxy container, and session template image are all correctly configured before LABYRINTH accepts any connections. If any check fails, the orchestrator logs errors and refuses to start session processing.

---

## Runtime Validation

The `BedrockValidator` class performs four checks on startup:

### 1. Docker Socket

Pings the Docker daemon via the mounted socket (`/var/run/docker.sock`) to confirm connectivity. If the socket isn't mounted or the daemon isn't running, all container management fails.

### 2. Network Topology

Verifies the `labyrinth-net` Docker network exists with the expected subnet (`172.30.0.0/24`). Handles Docker Compose name prefixing — the actual network name varies by project (e.g., `labyrinth-labyrinth-test_labyrinth-net`), so the validator searches for any network ending in `_labyrinth-net`.

### 3. Proxy Container

Confirms the L4 proxy container is running at its expected static IP (default: `172.30.0.50`, configurable via `config.layer4.proxy_ip`). The proxy must be reachable before session containers can route traffic through it.

### 4. Session Template Image

Verifies the session template Docker image exists locally. This image is used to spawn L2 session containers on demand. If it hasn't been built (`docker compose build`), container spawning will fail.

---

## Encryption

LABYRINTH uses AES-256-GCM for forensic data at rest. The encryption key can be sourced from:

| Source | Description |
|--------|-------------|
| `vault` | HashiCorp Vault (production) |
| `env` | Environment variable (`LABYRINTH_KEY`) |
| `file` | Key file on disk |

```yaml
layer0:
  encryption:
    algorithm: AES-256-GCM
    key_source: env
```

---

## Network Isolation

LABYRINTH operates on an isolated Docker bridge network with a dedicated subnet:

| Parameter | Default |
|-----------|---------|
| Subnet | `172.30.0.0/24` |
| Proxy IP | `172.30.0.50` (static) |
| Gateway | `172.30.0.1` |
| Production route | `deny` (no egress by default) |

Session containers are attached to this network at spawn time. The proxy container has a static IP so that iptables DNAT rules can route outbound traffic through the MITM interceptor.

```yaml
layer0:
  network:
    honeypot_vlan: 100
    production_route: deny
```

---

## Proxy Scope Validation

On startup, BEDROCK validates that the proxy's interception scope is correctly configured:

- Transparent proxy listening on port 8443
- Phantom service ports bound (5432, 6379, 9200, 8500, 8080, 10022)
- Fail mode: **closed** (if the proxy fails, traffic is dropped rather than bypassed)

```yaml
layer0:
  proxy:
    validate_scope_on_start: true
    fail_mode: closed
```

---

## Data Retention

Forensic data retention is enforced automatically by the orchestrator:

| Data Type | Default Retention |
|-----------|-------------------|
| Credentials | 7 days |
| Fingerprints | 90 days |
| Decision logs | Indefinite |

```yaml
layer0:
  retention:
    credentials: 7d
    fingerprints: 90d
    decision_logs: indefinite
```

The retention policy (`src/orchestrator/retention.py`) runs on a configurable interval, aging out expired forensic files from `/var/labyrinth/forensics/`.

---

## Configuration

See [[Configuration]] for the full `labyrinth.yaml` reference.

```yaml
layer0:
  encryption:
    algorithm: AES-256-GCM
    key_source: env          # vault | env | file
  network:
    honeypot_vlan: 100
    production_route: deny
  proxy:
    validate_scope_on_start: true
    fail_mode: closed        # closed | open
  retention:
    credentials: 7d
    fingerprints: 90d
    decision_logs: indefinite
```

---

## Related Pages

- [[Architecture]] — How L0 fits into the reverse kill chain
- [[Configuration]] — Full YAML schema
- [[Deployment-Topology]] — Network layout and Docker services
- [[Layer-1-THRESHOLD]] — The next layer up
