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
