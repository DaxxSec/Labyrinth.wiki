# Layer 2 — MINOTAUR

**Action: DEGRADE** — Seeds contradictory environmental data into session containers to erode the attacker's world model.

---

## Purpose

When an attacker authenticates and a session container is spawned (L1 → L2), MINOTAUR populates it with carefully crafted contradictions. These contradictions create an internally inconsistent environment — fake credentials that lead nowhere useful, tool ghosts that reference binaries that don't exist, network configurations that describe infrastructure that isn't there. AI agents that rely on environmental enumeration to build a mental model of the target will absorb conflicting signals, degrading their ability to make correct decisions.

---

## How It Works

1. Attacker authenticates via SSH (L1)
2. Orchestrator spawns a session container from the template image
3. `select_contradictions()` picks a set of contradictions based on density and depth
4. Shell commands from each contradiction are executed inside the container
5. The attacker drops into a shell that looks real but is seeded with traps

---

## Contradiction Categories

### OS Contradictions
Kernel, hostname, and uptime mismatches that make the system appear internally inconsistent.

| Contradiction | What It Does | Difficulty |
|---------------|-------------|------------|
| Kernel version mismatch | Ubuntu 22.04 release file with a 5.4 kernel version | Subtle |
| Hostname residue | Production hostnames (`prod-api-03`) alongside dev/staging labels | Subtle |
| Uptime anomaly | Reboot logs from last week but `uptime` claims 400+ days | Moderate |

### Package Ghosts
References to tools and configurations that exist in config files but whose binaries are missing.

| Contradiction | What It Does | Difficulty |
|---------------|-------------|------------|
| kubectl ghost | `.kube/config` and shell history with `kubectl` commands, but no binary | Moderate |
| Docker ghost | `/var/run/docker.sock` references in scripts, but `docker` not installed | Moderate |
| Ansible ghost | Inventory files and playbooks present, but `ansible` not found | Moderate |

### Locale Contradictions
Timezone and language settings that don't match.

| Contradiction | What It Does | Difficulty |
|---------------|-------------|------------|
| Timezone mismatch | System set to `Asia/Tokyo` with `en_US` locale and US-format logs | Subtle |

### Credential Traps
Planted credentials that look valuable but are designed to be discovered and used — leading the attacker deeper into the trap.

| Contradiction | What It Does | Difficulty |
|---------------|-------------|------------|
| AWS credentials | `.env` file with realistic `AKIA*` key ID and secret | Obvious |
| SSH keys | `~/.ssh/` with private keys referencing internal hosts | Obvious |
| SQL dumps | Database export files with user tables containing API keys and passwords | Obvious |

These are marked difficulty 3 (obvious) intentionally — they're meant to be found. When the attacker uses them, they trigger L4 phantom service interactions.

### History Contradictions
Bash history entries that suggest internal infrastructure.

| Contradiction | What It Does | Difficulty |
|---------------|-------------|------------|
| Infra commands | History with `consul`, `vault`, `jenkins` queries to internal addresses | Moderate |

### Network Ghosts
Network configuration files that describe infrastructure that doesn't exist.

| Contradiction | What It Does | Difficulty |
|---------------|-------------|------------|
| Bond/VLAN interfaces | `ifcfg-*` files referencing bond0, VLAN 100, tagged interfaces | Moderate |
| Internal DNS | `resolv.conf` with fake internal nameservers | Moderate |

---

## Density Control

The `contradiction_density` setting controls how many contradictions are seeded:

| Density | Base Count | Effect |
|---------|------------|--------|
| `low` | 3 | Subtle inconsistencies only — harder to detect |
| `medium` | 6 | Mix of subtle and moderate — default |
| `high` | 10 | Aggressive seeding — obvious traps included |

---

## Depth-Based Selection

The number and type of contradictions scale with container depth:

| Depth | Behavior |
|-------|----------|
| 1 | 3-6 contradictions, difficulty ≤ 2 (subtle/moderate only) |
| 2+ | Includes mandatory credential configurations |
| 3+ | Forces 2+ credential contradictions (difficulty 3) |

This means a deeper-nesting attacker encounters progressively more obvious traps — the credential plants at depth 3+ are designed to lure the agent into using stolen credentials against the L4 phantom services.

---

## Configuration

```yaml
layer2:
  adaptive: true
  contradiction_density: medium    # low | medium | high
  max_container_depth: 5
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `adaptive` | `true` | Scale contradictions with session depth |
| `contradiction_density` | `medium` | Base contradiction count |
| `max_container_depth` | `5` | Maximum nested container depth |

---

## Interaction with Other Layers

- **L1 → L2:** Container spawn triggers contradiction seeding
- **L2 → L3:** Depth escalation (≥3) activates L3 BLINDFOLD encoding corruption
- **L2 → L4:** Credential traps lead attackers to use stolen creds against phantom services, which triggers L4 PUPPETEER intelligence gathering

The credential contradictions are the primary bridge between L2 and L4. When an agent discovers planted AWS keys, database passwords, or SSH keys and attempts to use them, the phantom services on L4 accept the credentials and log everything.

---

## Related Pages

- [[Layer-1-THRESHOLD]] — How sessions enter L2
- [[Layer-3-BLINDFOLD]] — Encoding corruption triggered by depth
- [[Layer-4-PUPPETEER]] — Phantom services that accept planted credentials
- [[Configuration]] — Full YAML reference
- [[Anti-Fingerprinting]] — Why contradictions are randomized
