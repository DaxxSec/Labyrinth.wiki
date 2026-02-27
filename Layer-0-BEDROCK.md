# Layer 0 — BEDROCK

**Action: HARDEN**

BEDROCK is the foundation layer that ensures the portal trap itself cannot become a liability. It provides operational security and governance for the entire LABYRINTH deployment.

---

## Four Pillars

### 1. Forensic Encryption

All forensic data is encrypted at rest using AES-256-GCM.

| Setting | Options | Default |
|---------|---------|---------|
| `algorithm` | AES-256-GCM | AES-256-GCM |
| `key_source` | `vault` / `env` / `file` | `vault` |

Key sources:
- **vault** — HashiCorp Vault or similar secret manager
- **env** — Environment variable
- **file** — Key file on disk

### 2. Network Isolation

Dedicated VLAN with zero route to production infrastructure.

| Setting | Value |
|---------|-------|
| `honeypot_vlan` | 100 |
| `production_route` | `deny` |

The LABYRINTH network (`labyrinth-net`, `172.30.0.0/24`) is a Docker bridge network. No routes exist to production systems.

### 3. Proxy Scope Enforcement

The MITM proxy validates its scope on startup to prevent accidental interception of non-target traffic.

| Setting | Options | Default |
|---------|---------|---------|
| `validate_scope_on_startup` | `true` / `false` | `true` |
| `fail_mode` | `closed` / `open` | `closed` |

**Fail-closed** means if validation fails, the proxy refuses to start.

### 4. Data Retention Policy

Tiered retention ensures sensitive captured data ages out automatically.

| Data Type | Retention | Purpose |
|-----------|-----------|---------|
| Credentials | 7 days | Captured passwords, tokens |
| Fingerprints | 90 days | Agent behavioral signatures |
| Decision logs | Indefinite | Operational audit trail |

Implemented by the retention manager (`src/orchestrator/retention.py`), which runs automated cleanup of aged forensic files.

---

## Runtime Validation

The `BedrockValidator` class (`src/layer0_foundation/bedrock.py`) performs startup checks before the orchestrator enters its main loop:

1. **Docker connectivity** — Docker socket is reachable
2. **Network exists** — `labyrinth-net` exists with correct subnet (`172.30.0.0/24`)
3. **Proxy IP** — Proxy container running at expected IP (`172.30.0.50`)
4. **Template image** — Session template image (`labyrinth-session-template`) exists

All checks must pass before the orchestrator proceeds.

---

## Configuration

```yaml
layer0:
  encryption:
    algorithm: AES-256-GCM
    key_source: vault       # vault | env | file
  network:
    honeypot_vlan: 100
    production_route: deny
  proxy:
    validate_scope_on_startup: true
    fail_mode: closed       # closed | open
  retention:
    credentials_days: 7
    fingerprints_days: 90
    decision_logs: indefinite
```

---

## Related Pages

- [[Architecture]] — Full system overview
- [[Configuration]] — Complete config reference
- [[Deployment-Topology]] — Network and service layout
