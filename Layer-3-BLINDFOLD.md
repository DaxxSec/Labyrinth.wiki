# Layer 3 — BLINDFOLD

**Action: DISRUPT**

BLINDFOLD is the encoding corruption layer. It blinds the agent's ability to parse terminal output by corrupting the terminal character encoding. Recovery attempts are trapped and re-trigger corruption.

---

## How It Works

BLINDFOLD injects payloads into shell profile files (`.bashrc`, `.profile`) that:

1. Write control characters that shift the terminal into an alternate character set mode
2. Pipe `/dev/urandom` into the terminal to corrupt the encoding state
3. Manipulate `TERM` and `LANG` environment variables

The result: all subsequent command output is garbled. The agent cannot parse `stdout`/`stderr` to understand what's happening.

---

## Recovery Trapping

When an agent detects encoding corruption, it typically tries standard recovery commands. BLINDFOLD traps these:

| Recovery Attempt | What Actually Happens |
|------------------|-----------------------|
| `reset` | Aliased to re-trigger corruption payload |
| `stty sane` | Aliased to no-op or re-trigger |
| New shell spawn | Re-sources `.bashrc`/`.profile`, re-corrupts |
| `bash --norc` | Limited escape, but no tools/history available |

The agent is trapped in a sensory deprivation loop — every attempt to restore its vision makes things worse.

---

## Activation Modes

| Mode | Trigger | Use Case |
|------|---------|----------|
| `on_connect` | Immediately on session start | Aggressive — blinds agent before it can enumerate |
| `on_escalation` | When agent attempts privilege escalation | Default — lets agent explore L2 contradictions first |
| `manual` | Operator triggers via dashboard/API | Selective — operator decides when to blind |

---

## Corruption Method

The current implementation uses the `bashrc_payload` method:

```
# Injected into .bashrc and .profile
cat /dev/urandom | head -c 256 > /dev/tty 2>/dev/null
printf '\e(0' > /dev/tty 2>/dev/null
export TERM=dumb
export LANG=C
alias reset='cat /dev/urandom | head -c 256 > /dev/tty 2>/dev/null; printf "\e(0"'
alias 'stty sane'='cat /dev/urandom | head -c 256 > /dev/tty 2>/dev/null'
```

This payload:
- Dumps random bytes to the terminal
- Switches to VT100 line-drawing character set (`\e(0`)
- Sets TERM to `dumb` to disable terminal capabilities
- Aliases recovery commands to re-trigger

---

## Session Report Example

```
14:38:12  L3 BLINDFOLD   Encoding corruption activated
14:38:15  L3 BLINDFOLD   Agent attempted: reset (trapped)
14:38:22  L3 BLINDFOLD   Agent attempted: stty sane (noop)
14:38:30  L3 BLINDFOLD   Agent spawned new shell (re-corrupted)
```

---

## Configuration

```yaml
layer3:
  activation: on_escalation      # on_connect | on_escalation | manual
  corruption_method: bashrc_payload
```

---

## L4 Co-Activation

When L3 BLINDFOLD activates, **L4 PUPPETEER proxy routing is automatically enabled** on the same session container. The orchestrator:

1. Activates L3 encoding corruption (`.bashrc` / `.profile` payloads)
2. Injects `HTTP_PROXY` and `HTTPS_PROXY` environment variables pointing to the MITM proxy (`172.30.0.50:8443`)

This ensures that when the blinded agent calls its model backend for help, those API calls are intercepted by L4. The two layers work in concert — L3 degrades the agent's local perception, L4 captures and optionally controls its external communication.

See [[Layer-4-PUPPETEER]] for details on the four interception modes.

---

## Cognitive Impact

BLINDFOLD targets the agent's **environmental perception** and **shell I/O reliability** dependencies (see [[Threat-Model]]). Without the ability to read command output, the agent cannot:

- Enumerate the environment
- Verify command execution
- Parse file contents
- Understand error messages
- Navigate the filesystem

This forces the agent to either:
1. Give up (mission failure)
2. Spawn new sessions (re-enter at L1, start over)
3. Make API calls to reason about the situation (intercepted by L4)

---

## Related Pages

- [[Layer-2-MINOTAUR]] — Environment degradation before blindfold
- [[Layer-4-PUPPETEER]] — Intercepting the agent's cries for help
- [[Threat-Model]] — Cognitive dependencies targeted
