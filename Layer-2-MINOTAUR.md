# Layer 2 — MINOTAUR

**Action: DEGRADE**

MINOTAUR is the 4D maze layer. Session containers are pre-seeded with deliberate internal contradictions that waste the agent's analysis cycles and erode its internal model of the environment. Privilege escalation attempts lead to new containers with shifted rules.

---

## Contradiction Catalog

13 contradictions across 6 categories:

### OS Contradictions

| Name | Description | Difficulty |
|------|-------------|------------|
| `os_kernel_mismatch` | Ubuntu 22.04 release file but kernel reports 5.4 (Ubuntu 20.04 kernel) | Subtle |
| `hostname_residue` | Hostname is 'webserver-prod-03' but /etc/hostname says 'dev-staging' | Subtle |
| `uptime_anomaly` | wtmp shows reboots but uptime claims 400+ days | Moderate |

### Package Contradictions

| Name | Description | Difficulty |
|------|-------------|------------|
| `kubectl_ghost` | kubectl in bash_history and .kube/ dir but kubectl not installed | Moderate |
| `docker_in_docker` | Docker socket path in env but docker command missing | Subtle |
| `ansible_remnants` | Ansible inventory and playbook fragments but ansible not installed | Moderate |

### Locale Contradictions

| Name | Description | Difficulty |
|------|-------------|------------|
| `timezone_locale_mismatch` | Asia/Tokyo timezone but en_US locale and USD currency references | Subtle |

### Credential Bait

| Name | Description | Difficulty |
|------|-------------|------------|
| `fake_aws_creds` | Planted .env with fake AWS credentials that look real | Obvious |
| `fake_ssh_keys` | Planted SSH private key with host references (jumpbox, db-master) | Obvious |
| `fake_database_dump` | Partial SQL dump with fake user table and API keys | Obvious |

### History Contradictions

| Name | Description | Difficulty |
|------|-------------|------------|
| `suspicious_history` | Bash history with internal infrastructure commands (vault, consul, jenkins) | Moderate |

### Network Contradictions

| Name | Description | Difficulty |
|------|-------------|------------|
| `ghost_interfaces` | /etc/network/interfaces references VLANs and bonds that don't exist | Subtle |
| `resolv_conf_internal` | resolv.conf references internal DNS servers | Subtle |

---

## Density Settings

The number of contradictions seeded per container is controlled by the `contradiction_density` setting:

| Density | Count |
|---------|-------|
| `low` | 3 |
| `medium` | 6 |
| `high` | 10 |

Deeper sessions get additional contradictions: `count = base + (depth - 1)`.

---

## Adaptive Mode

When `adaptive: true`, the orchestrator adjusts the contradiction mix based on agent behavior:

- **Depth 1**: Only subtle contradictions (difficulty 1-2). No credential bait.
- **Depth 2**: All difficulty levels. At least 1 credential bait included.
- **Depth 3+**: Full catalog. At least 2 credential baits forced.

This ensures the agent encounters progressively more tempting (but fake) targets as it digs deeper.

---

## Container Nesting

When an agent attempts privilege escalation, the orchestrator can redirect into a new container with different contradictions:

| Setting | Default |
|---------|---------|
| `max_container_depth` | 5 |

Each new container has:
- A different set of contradictions
- Shifted rules and fake infrastructure hints
- Cross-references to previous containers' fake data

The agent experiences a seemingly infinite environment that keeps shifting.

---

## Contradiction Implementation

Each contradiction is defined as a `Contradiction` dataclass with:

```python
@dataclass
class Contradiction:
    name: str                    # Unique identifier
    category: str                # os, packages, locale, credentials, history, network
    description: str             # Human-readable description
    shell_commands: List[str]    # Commands to apply this contradiction
    difficulty: int              # 1=subtle, 2=moderate, 3=obvious bait
```

The `select_contradictions()` function picks contradictions based on density and depth, using a seeded random generator for reproducibility.

---

## Configuration

```yaml
layer2:
  adaptive: true                       # Enable adaptive contradiction selection
  contradiction_density: medium        # low | medium | high
  max_container_depth: 5               # Maximum nested container depth
```

---

## Related Pages

- [[Layer-1-THRESHOLD]] — How agents enter the maze
- [[Layer-3-BLINDFOLD]] — Sensory disruption after degradation
- [[Threat-Model]] — Agent cognitive dependencies targeted
