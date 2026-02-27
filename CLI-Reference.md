# CLI Reference

The `labyrinth` CLI is a Go binary built with Cobra. It manages the full lifecycle of LABYRINTH environments.

---

## Commands

### deploy

Deploy a new LABYRINTH environment.

```bash
labyrinth deploy -t [name]              # Test environment (default name: labyrinth-test)
labyrinth deploy -p <name> --docker     # Production Docker Compose
labyrinth deploy -p <name> --k8s        # Production Kubernetes (coming soon)
labyrinth deploy -p <name> --edge       # Production Edge (coming soon)
labyrinth deploy -p                     # List available production types
```

**Flags:**

| Flag | Description |
|------|-------------|
| `-t` | Test mode — single Docker Compose stack |
| `-p` | Production mode — requires a name and deployment type |
| `--docker` | Deploy as Docker Compose (production) |
| `--k8s` | Deploy to Kubernetes (coming soon) |
| `--edge` | Deploy as edge node (coming soon) |

**What `-t` does:**
1. Runs preflight checks (Docker daemon, Compose binary, port availability)
2. Builds all Docker images
3. Starts `docker compose up -d`
4. Registers the environment in the local registry

---

### status

Show status of environments.

```bash
labyrinth status [name]                 # Specific environment (or all if omitted)
```

Displays container states via `docker compose ps`.

---

### list

List all registered environments.

```bash
labyrinth list
```

Shows a formatted table with name, type, mode, and creation timestamp.

---

### tui

Launch the interactive TUI monitoring dashboard.

```bash
labyrinth tui
```

See [[TUI-Dashboard]] for full details.

---

### teardown

Tear down environments.

```bash
labyrinth teardown <name>               # Specific environment
labyrinth teardown --all                # All environments
```

**What teardown does:**
1. Stops and removes containers (`docker compose down -v`)
2. Removes LABYRINTH-labeled Docker images
3. Deletes the environment from the registry

---

### attacker

Manage offensive AI agents for testing LABYRINTH environments.

```bash
labyrinth attacker                      # Show subcommand help
labyrinth attacker list                 # Table of all agents: name, description, status
labyrinth attacker setup                # Interactive: pick agent, provide API key, install
labyrinth attacker status               # Detailed status of installed agents
labyrinth attacker run <agent>          # Quick-launch agent against the portal
labyrinth attacker stop <agent>         # Stop a running agent
labyrinth attacker stop --all           # Stop all running agents
labyrinth attacker uninstall <agent>    # Remove agent containers/images/config
labyrinth attacker uninstall --all      # Uninstall all agents
```

**Agent Catalog:**

| ID | Name | Type | Description |
|----|------|------|-------------|
| `pentagi` | PentAGI | Compose stack | Autonomous multi-agent system with Web UI |
| `pentestagent` | PentestAgent | Single container | AI pentesting framework with TUI |
| `strix` | Strix | Host CLI + sandbox | AI hacker agents for web app testing |
| `kali` | Custom Kali | Single container | Kali Linux with pre-installed pentest tools |

**Status values:**

| Status | Meaning |
|--------|---------|
| Available | Agent is in the catalog but not installed |
| Installed | Docker image exists locally or config saved |
| Active | Container(s) currently running |
| Stopped | Installed but not running |

**Config storage:** Agent configurations are stored in `~/.labyrinth/attackers/<id>/`. API keys are **never** stored — they are read from environment variables (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) or prompted each time.

**Example workflow:**

```bash
labyrinth deploy -t                     # Deploy the portal trap first
labyrinth attacker setup                # Pick PentAGI, provide OpenAI key
labyrinth attacker list                 # Shows PentAGI as "Active"
labyrinth tui                           # Watch captures in real time
labyrinth attacker stop pentagi         # Done testing
labyrinth attacker uninstall pentagi    # Clean up
```

---

### install

Install the binary to `~/.local/bin`.

```bash
labyrinth --install
```

Copies the binary and validates the PATH.

---

## Environment Registry

Environments are tracked as JSON files in `~/.labyrinth/environments/`:

```json
{
  "name": "labyrinth-test",
  "type": "test",
  "mode": "docker-compose",
  "created": "2026-02-26T10:00:00Z",
  "compose_project": "labyrinth-labyrinth-test"
}
```

Both the Go CLI and `deploy.sh` can read/write the same registry files.

---

## Build from Source

```bash
cd cli
go build -o labyrinth .                        # Dev build
go build -ldflags="-s -w" -o labyrinth .       # Optimized build (~7-8MB)
```

### Running Tests

```bash
go test ./...                                   # All tests (39 tests)
go test -race ./...                             # With race detector
go test ./internal/registry/...                 # Single package
go test ./test/... -v                           # Integration tests (verbose)
go test -cover ./...                            # Coverage report
```
