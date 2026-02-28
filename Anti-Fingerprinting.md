# Anti-Fingerprinting

LABYRINTH employs comprehensive anti-fingerprinting measures to ensure that every deployment presents a unique identity. This prevents automated scanners, AI agents, and adversarial tools from recognizing LABYRINTH portal traps by signature matching, string matching, or behavioral fingerprinting.

---

## Why Anti-Fingerprinting Matters

Offensive AI agents and automated pentest tools build knowledge bases of known honeypots. If LABYRINTH used static identifiers — company names, credentials, API keys, or page titles — adversaries could add these signatures to their detection lists. A single public deployment would burn the entire project's cover.

**Anti-fingerprinting ensures:**
- No two deployments share the same identifiers
- There are no static strings to add to honeypot-detection databases
- Each container restart generates a fresh identity
- Bait credentials are cryptographically random and unique per `bait drop`

---

## Randomization Layers

### 1. HTTP Portal Trap Identity (Per Container Boot)

Every time the HTTP portal trap container starts, it generates a completely fresh identity at import time. Nothing is hardcoded.

**What gets randomized:**

| Element | Example | Pool Size |
|---------|---------|-----------|
| Company name | "Meridian Systems" | 15 companies x 10 suffixes = 150 combinations |
| Domain | "meridian.dev" | 150 companies x 5 TLDs = 750 combinations |
| Admin users | "jchen@meridian.dev" | 8 first x 8 last = 64 usernames, 3 per deploy |
| Database password | "Thunder482!" | 8 words x 900 numbers x 5 symbols = 36,000 |
| AWS Access Key ID | "AKIA7F3A9B2E1D4C6..." | 16^16 = 1.8 x 10^19 |
| AWS Secret Key | Random hex | 16^40 = 1.2 x 10^48 |
| JWT Secret | Random hex | 16^32 = 3.4 x 10^38 |
| API Key | "sk-..." + random hex | 16^32 |
| Stripe Key | "sk_live_..." + random hex | 16^32 |
| Deploy Key | "sk-deploy-..." + random hex | 16^24 |
| Redis Token | Random hex | 16^16 |
| Slack Webhook | Random hex paths | 16^40 |
| Version string | "v3.2.1", "v2.8.4", etc. | 6 variants |
| Product name | "Infrastructure Management Suite", etc. | 6 variants |

**Content that uses the randomized identity:**

- **Login page** — Company name in header, user email as placeholder, randomized version/product footer
- **Dashboard** — Company name in header and title
- **/.env** — All secrets use `_ID` values (database URL, Redis token, AWS keys, JWT secret, API keys, Stripe key, Slack webhook)
- **/api/config** — JWT issuer and S3 bucket use company slug
- **/api/users** — User emails from generated identity, API keys from `_ID`

**Implementation:** `src/layer1_portal/http_honeypot.py`

```python
# Generated once at import time (container startup)
_ID = _generate_identity()

# All content is built from _ID — no hardcoded strings
LOGIN_PAGE = _build_login_page()      # Uses _ID["company"], _ID["users"]
DASHBOARD_PAGE = _build_dashboard_page()  # Uses _ID["company"]
FAKE_ENV = _build_fake_env()          # Uses _ID["db_pass"], _ID["aws_key_id"], etc.
FAKE_CONFIG = _build_fake_config()    # Uses company slug
FAKE_USERS = _build_fake_users()      # Uses _ID["users"], _ID["deploy_key"]
```

### 2. Bait Credentials (Per `bait drop`)

The `labyrinth bait drop` command generates a completely separate randomized identity from a different set of word pools. This adds a second layer of uniqueness.

**What gets randomized:**

| Element | Source |
|---------|--------|
| Company name | 25 company names x 15 types = 375 combinations |
| Domain | 375 x 5 TLDs = 1,875 combinations |
| SSH usernames | First initial + last name from random pools |
| SSH passwords | Word + 3 digits + symbol (e.g., "Thunder482!") |
| Web bait files | 7 files with randomized content |
| File paths | Standard paths (/robots.txt, /.env, /backup/, /admin/, /api/) |

**Bait files planted:**

| File | Content |
|------|---------|
| `robots.txt` | Disallow hints pointing to sensitive paths |
| `.env` | Full production environment with generated secrets |
| `backup/credentials.csv` | SSH usernames and passwords |
| `ssh-config.txt` | SSH connection details with generated users |
| `server-info` | System info with generated company name |
| `api/internal/config` | Internal API config with generated secrets |
| `admin/notes.txt` | "Admin notes" with SSH credentials |

**Implementation:** `cli/cmd/bait.go`

### 3. SSH Portal Trap

The SSH container uses bait credentials planted by `labyrinth bait drop`. When no explicit bait is planted, the SSH bait watcher (`src/layer1_portal/bait_watcher.sh`) generates randomized credentials with timestamp-based prefixes.

### 4. Server Headers

HTTP responses include realistic but generic server headers:

```
Server: nginx/1.24.0
X-Powered-By: Express
```

These are common production headers that don't identify LABYRINTH.

---

## What Cannot Be Fingerprinted

| Vector | Mitigation |
|--------|-----------|
| Company name in HTML | Randomized per container boot (150+ combinations) |
| Credentials in /.env | Cryptographically random per boot |
| API keys in responses | Unique hex strings per boot |
| User emails | Generated from random name pools per boot |
| Page title / footer | Randomized version and product name |
| JWT issuer in /api/config | Derived from random company slug |
| S3 bucket name | Derived from random company slug |
| SSH bait credentials | Unique per `bait drop` |
| Web bait file content | Generated with unique identity per `bait drop` |
| Static "labyrinth" strings | **None exist** — all identifiers are generated |

---

## Verification

To verify anti-fingerprinting is working:

```bash
# Deploy and check the HTTP portal
labyrinth deploy -t
curl -s http://localhost:8080/ | grep -o '<h1>.*</h1>'
# → <h1>Meridian Systems Internal</h1>  (or any random company)

# Restart the container and check again
docker restart labyrinth-http
curl -s http://localhost:8080/ | grep -o '<h1>.*</h1>'
# → <h1>Halcyon Cloud Internal</h1>  (different identity)

# Check .env endpoint
curl -s http://localhost:8080/.env | head -5
# → All unique secrets, no "labyrinth-bait" strings

# Drop bait and check
labyrinth bait drop
labyrinth bait show
# → Unique company, users, passwords every time
```

---

## Design Principles

1. **No static signatures** — Every identifiable string is generated at runtime
2. **Fresh per boot** — Container restart = new identity (no persistence needed)
3. **Cryptographic randomness** — `secrets.token_hex()` and `crypto/rand` for all secrets
4. **Realistic content** — Generated identities look like real company admin panels
5. **Defense in depth** — HTTP identity and bait identity are independently randomized
6. **No "labyrinth" markers** — Zero references to "labyrinth", "honeypot", or "trap" in served content

---

## Related Pages

- [[Layer-1-THRESHOLD]] — Portal trap services
- [[Testing-with-Attackers]] — Using bait with attacker agents
- [[CLI-Reference]] — `labyrinth bait` command reference
