# TUI Dashboard

The TUI (Terminal User Interface) dashboard provides real-time monitoring of LABYRINTH environments directly in the terminal. Built with Bubbletea v2 and Lipgloss v2.

```bash
labyrinth tui
```

---

## Tabs

The dashboard has 5 tabs, accessible via number keys or Tab/Shift+Tab:

### 1. Overview

Displays high-level environment information:

- **Environment card** — name, type (test/production), mode (docker-compose), health status
- **Stats cards** — active sessions, captured prompts, total events
- **Service table** — all LABYRINTH services with status and port mappings:

| Service | Container | Port |
|---------|-----------|------|
| SSH Portal Trap | labyrinth-ssh | 2222:22 |
| HTTP Portal Trap | labyrinth-http | 8080:80 |
| Orchestrator | labyrinth-orchestrator | — |
| MITM Proxy | labyrinth-proxy | — |
| Dashboard | labyrinth-dashboard | 9000:9000 |

### 2. Sessions

- Scrollable list of active and recent sessions
- Selecting a session shows its last event in a detail panel
- Displays session ID, event count, and parsed timestamp

### 3. Layers

Visual status display for all 5 layers:

```
┌─ L0 BEDROCK ──────────────────────┐
│ ● Active — Foundation layer       │
└───────────────────────────────────┘
┌─ L1 THRESHOLD ────────────────────┐
│ ● Active — Portal trap listening  │
└───────────────────────────────────┘
┌─ L2 MINOTAUR ─────────────────────┐
│ ○ Standby — Contradiction engine  │
└───────────────────────────────────┘
┌─ L3 BLINDFOLD ────────────────────┐
│ ○ Standby — Encoding corruption   │
└───────────────────────────────────┘
┌─ L4 PUPPETEER ────────────────────┐
│ ○ Standby — Prompt interception   │
└───────────────────────────────────┘
```

### 4. Analysis

- Captured intelligence summary
- Agent classification breakdown with visual bar charts:
  - Automated scanners
  - AI agents
  - Human operators
  - Unclassified
- Percentage bars for each category

### 5. Logs

- Live event log from all sessions
- Columns: timestamp, layer, session ID, event count
- Auto-refreshes with data polling

---

## Keybindings

| Key | Action |
|-----|--------|
| `Tab` / `Shift+Tab` | Cycle tabs forward/backward |
| `1`-`5` | Jump directly to tab |
| `j` / `↓` | Navigate down in lists |
| `k` / `↑` | Navigate up in lists |
| `r` | Force refresh data |
| `q` / `Ctrl+C` | Quit |

---

## Data Sources

The TUI header displays the current data source:

| Indicator | Source | Description |
|-----------|--------|-------------|
| `[LIVE]` | Dashboard API | Polling `localhost:9000/api/stats` every 2 seconds |
| `[FILES]` | Forensic files | Reading JSONL directly from `/var/labyrinth/forensics/` |
| `[NO DATA]` | None | No environment deployed; shows setup instructions |

**Fallback order:** Dashboard API → Forensic files → No data message

---

## Theme

The TUI uses a hacker-aesthetic color palette:

| Element | Color |
|---------|-------|
| Active elements | Green (`#00ff88`) |
| Info / headers | Cyan |
| Alerts / errors | Red |
| Layer 4 events | Purple |
| Warnings | Yellow |
| Cards / borders | Dark gray |
