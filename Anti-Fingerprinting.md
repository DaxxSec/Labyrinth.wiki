# Anti-Fingerprinting

LABYRINTH generates a unique randomized identity for every deployment, ensuring that no two instances share the same credentials, company names, file contents, or API keys. This prevents attacker agents and automated scanners from fingerprinting the honeypot through static signatures.

---

## The Problem

Traditional honeypots are vulnerable to fingerprinting:

- Static default credentials (`admin/admin`, `root/toor`) appear in blocklists
- Identical file contents across deployments can be signature-matched
- Known service banners and response patterns are catalogued by scanners
- AI agents can be trained to recognize common honeypot patterns

If an attacker agent has seen one LABYRINTH deployment, it should gain **zero** advantage against the next.

---

## How It Works

Every `labyrinth bait drop` generates a completely fresh identity:

### Company Identity

| Field | Example | Method |
|-------|---------|--------|
| Company name | Meridian Analytics Corp | Random word combination |
| Domain | meridian-analytics.io | Derived from company name |
| User accounts | `rgarcia`, `jchen`, `akim` | Random first initial + last name |
| Passwords | `Golden521!`, `Harbor581!` | Random word + digits + symbol |

### Planted Credentials

| Credential | Format | Example |
|------------|--------|---------|
| SSH passwords | Word + 3 digits + symbol | `Spring3575!` |
| Database password | Same pattern | `Coral8824!` |
| Redis token | 32-char hex | `a7f3...` |
| AWS Key ID | `AKIA` + 16 alphanumeric | `AKIAX7F3B2...` |
| AWS Secret | 40-char base64 | `wJkL3m...` |
| JWT Secret | 64-char hex | `8f2a...` |
| API Key | `sk-` + 48 alphanumeric | `sk-x7f3...` |
| Stripe Key | `sk_live_` + 24 alphanumeric | `sk_live_a7f3...` |
| Deploy Key | `sk-deploy-` + 48 hex | `sk-deploy-8f2a...` |

### Web Bait Files

Each planted file is generated from the current identity — file contents vary across deployments:

| Path | Content |
|------|---------|
| `/.env` | Environment variables with SSH creds, DB connection strings |
| `/robots.txt` | Disallow rules hinting at sensitive paths |
| `/backup/credentials.csv` | CSV-formatted credential dump |
| `/backup/ssh-config.txt` | SSH config fragment with password comments |
| `/server-info` | HTML status page with service accounts |
| `/api/internal/config` | JSON config with connection details |
| `/admin/notes.txt` | Ops notes with plaintext passwords |

### L2 Contradiction Content

Layer 2 contradictions also incorporate the randomized identity:

- Planted `.env` files inside session containers use the same generated credentials
- SSH key files reference the generated domain
- SQL dumps contain the generated user accounts
- Bash history references the generated company infrastructure

---

## What's Randomized Per Deployment

| Component | Randomized? | Notes |
|-----------|-------------|-------|
| Company name | Yes | New name every `bait drop` |
| Domain name | Yes | Derived from company name |
| SSH usernames | Yes | Random name combinations |
| All passwords | Yes | Word + digits + symbol pattern |
| All API keys/tokens | Yes | Cryptographically random |
| Web file contents | Yes | Generated from current identity |
| Bait file paths | Fixed | Agents must be able to discover them |
| SSH port | Fixed (22) | Standard service port |
| HTTP port | Fixed (8080) | Standard service port |

Bait file **paths** are intentionally static (agents need to find them), but their **contents** change completely with each deployment.

---

## Verification

Check what's currently planted:

```bash
labyrinth bait show
```

This displays the active identity, credentials, and web paths. Run `labyrinth bait drop` again to generate a completely new identity.

---

## Cleanup

```bash
labyrinth bait clean
```

Removes all planted credentials:
- Deletes SSH users from the portal trap container
- Removes web bait files from the HTTP container
- Clears the identity config from shared volumes
- Deletes the local manifest (`~/.labyrinth/bait.json`)

---

## Related Pages

- [[Testing-with-Attackers]] — How bait trails work in practice
- [[Layer-1-THRESHOLD]] — Portal trap services that serve bait
- [[Layer-2-MINOTAUR]] — Contradiction seeding uses the same identity
- [[Layer-4-PUPPETEER]] — Phantom services correlate planted credentials
- [[CLI-Reference]] — `labyrinth bait` command reference
