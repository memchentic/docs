# Environment Variables

Settings come from the process environment (Compose, Kubernetes, or your
host). There is no separate `DATABASE_URL` — database pieces are set with the
`POSTGRES_*` variables below.

Values marked **required at start** refuse weak placeholders and will not boot
until you set them.

## Compose ports and image

These control how Docker Compose publishes the stack. They select the image and
host ports; they are not application feature toggles.

| Variable | Default | Description |
| --- | --- | --- |
| `COMPOSE_FILE` | `docker-compose.yaml` | Which Compose files to load. |
| `APPLICATION_IMAGE` | `registry.memchentic.ai/memchentic/memchentic:latest` | Image for the Memchentic service (preferred registry; GHCR mirror available). |
| `GUI_PORT` | `18080` | Host port for the web UI, HTTP API (`/api`), and MCP (`/mcp`). |
| `BIND_ADDRESS` | `127.0.0.1` | Host address the port binds to. Use `0.0.0.0` to accept connections from other machines. |
| `APPLICATION_MEMORY_LIMIT` | `2g` | Memory limit for the Memchentic container. |
| `RUN_MIGRATIONS_ON_BOOT` | `true` | Run database migrations when the app starts. Set `false` when migrations run separately (`python -m memchentic.migrate`, the `migrate.yaml` Compose overlay, or the Helm `migrations.initContainer` option). |

## Public URL and logging

| Variable | Default | Description |
| --- | --- | --- |
| `BASE_URL` | `http://localhost:8080` | Public origin browsers and login callbacks use. |
| `CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | Comma-separated allowed browser origins. Set this to your real UI URL in production. |
| `LOG_LEVEL` | `INFO` | Log level (`DEBUG`, `INFO`, `WARNING`, `ERROR`, …). |
| `ENABLE_API_DOCS` | `false` | Serve the generated REST reference at `/docs`, `/redoc` and `/openapi.json`. Keep it off on any reachable deployment. |
| `FORWARDED_ALLOW_IPS` | *(unset)* | Read by uvicorn, not by the app settings. Comma-separated addresses or CIDR ranges of the reverse proxy allowed to set `X-Forwarded-For` / `X-Forwarded-Proto`. Set it behind a reverse proxy or ingress; otherwise all clients share one rate-limit bucket. |

## Admin bootstrap

| Variable | Default | Description |
| --- | --- | --- |
| `ADMIN_EMAIL` | `admin@example.com` | Email for the break-glass admin account. Changing it demotes the previous break-glass account to an ordinary user at the next start, and revokes the sessions and API keys the newly named account held before. |
| `ADMIN_DISPLAY_NAME` | `Admin` | Display name for that admin. |
| `ADMIN_PASSWORD` | *(must set)* | **Required at start.** At least 16 characters; not a known placeholder. |
| `ADMIN_API_KEY` | *(must set)* | **Required at start.** At least 16 characters. Break-glass API key for that admin. Prefer a personal API key from the UI for everyday agents. |
| `ENCRYPTION_KEY` | *(must set)* | **Required at start.** At least 32 characters. Encrypts signing keys and the SMTP password stored in Postgres; after a change those values cannot be read. |

## Login / identity

| Variable | Default | Description |
| --- | --- | --- |
| `OAUTH_PROVIDER` | `internal` | `internal` (built-in email/password) or an external provider: `google`, `github`, `okta`, `authentik`, `keycloak`, `auth0`, `entra`, `gitlab`, `generic`. |
| `OAUTH_CLIENT_ID` | *(empty)* | Client id from the external provider. |
| `OAUTH_CLIENT_SECRET` | *(empty)* | Client secret. May be empty for `internal`. |
| `OAUTH_ISSUER` | *(empty)* | Issuer URL for an external provider. |
| `OAUTH_AUDIENCE` | *(empty)* | Expected audience claim when verifying provider tokens. |
| `OAUTH_JWKS_URI` | *(empty)* | JWKS URL for verifying provider tokens. |
| `OAUTH_NATIVE_REDIRECT_SCHEMES` | `cursor` | Comma-separated private-use URI schemes (RFC 8252) that native MCP clients may register as OAuth redirect URIs. |
| `OAUTH_SCOPES` | *(blank)* | Comma-separated scopes requested from the provider. Blank uses the provider preset default (`read:user,user:email` for GitHub, `openid,profile,email,offline_access` for Entra, `openid,profile,email` otherwise). |

When `OAUTH_PROVIDER` is not `internal`, register this redirect URI on the
provider:

```text
{BASE_URL}/api/auth/oauth/callback
```

## Registration and sessions

| Variable | Default | Description |
| --- | --- | --- |
| `REGISTER_ENABLED` | `true` | Allow public self-registration for built-in login. With an external `OAUTH_PROVIDER` it gates first-time single sign-on instead; an auth-group IdP bind always admits its members, and a bound Users auth group admits only its members. First-boot value only; afterwards System Settings is the source of truth. |
| `SESSION_REMEMBER_DAYS` | `30` | Lifetime (days) for “remember me” sessions. Minimum `1`. |
| `SESSION_BROWSER_HOURS` | `12` | Lifetime (hours) for normal browser sessions. Minimum `1`. |
| `SESSION_COOKIE_SECURE` | *(derived)* | Force secure cookies: `true` / `false`. Leave unset (or blank) and the cookie is secure unless the `BASE_URL` host is a loopback host. Set `false` only for a plain-`http` origin. |

## Outbound mail (SMTP)

First-boot values only. Afterwards admins edit them under **System Settings →
Mail**. Empty `SMTP_HOST` or `SMTP_FROM` leaves outbound mail off.

| Variable | Default | Description |
| --- | --- | --- |
| `SMTP_HOST` | *(empty)* | SMTP server hostname. |
| `SMTP_PORT` | `587` | SMTP port. |
| `SMTP_USERNAME` | *(empty)* | Optional SMTP auth user. |
| `SMTP_PASSWORD` | *(empty)* | Optional SMTP auth password (stored encrypted after first boot). |
| `SMTP_FROM` | *(empty)* | From address for outbound mail. |
| `SMTP_USE_TLS` | `true` | Use STARTTLS. |

When mail is configured, new built-in registrations must confirm their email
(link valid 24 hours) before they can sign in or create API keys. The
break-glass admin and verified IdP sign-ins are not gated this way. Hygiene automation toggles and consolidation flags live only in **System
Settings → Automation** (not environment variables); see {doc}`hygiene`.

## Webhooks and related system settings

These are **not** environment variables. Admins configure them under **System
Settings → Webhooks**:

| Setting | Description |
| --- | --- |
| Enabled | When on, the server POSTs memory create/update/delete events to your HTTPS URL after commit. |
| URL | Destination for those POSTs. |
| Secret | Optional shared secret; when set, deliveries include an HMAC signature header (the value is never returned after save). |
| Fail count | Read-only counter of delivery failures (resets when you save settings). |

## Database

| Variable | Default | Description |
| --- | --- | --- |
| `POSTGRES_USER` | `memchentic` | Owner role: owns the tables and runs migrations. |
| `POSTGRES_PASSWORD` | *(must set)* | **Required at start.** At least 16 characters. Owner-role password. Postgres keeps the value it was first started with. |
| `POSTGRES_APP_USER` | `memchentic_app` | App role: serves every request; row-level security applies to it. |
| `POSTGRES_APP_PASSWORD` | *(must set)* | **Required at start.** At least 16 characters. App-role password. |
| `POSTGRES_HOSTNAME` | `postgres` | Database hostname. |
| `POSTGRES_PORT` | `5432` | Database port. |
| `POSTGRES_DB` | `memchentic` | Database name. |
| `POSTGRES_SSLMODE` | `prefer` | `disable`, `prefer`, `require`, `verify-ca` or `verify-full`. Use `verify-full` for a database on another host. |
| `POSTGRES_SSLROOTCERT` | *(empty)* | CA file for `verify-ca` / `verify-full`. Empty uses the system CA store. On Helm, mount it with `extraVolumes` / `extraVolumeMounts`. |
| `DB_POOL_SIZE` | `5` | SQLAlchemy pool size per application process. |
| `DB_MAX_OVERFLOW` | `10` | Extra connections above `DB_POOL_SIZE` under load. |
| `DB_POOL_TIMEOUT` | `30` | Seconds to wait for a free pooled connection. |

Size pools so
`replicas × (pool_size + max_overflow + 1 LISTEN) < postgres max_connections`
with headroom. Compose stays single-process; Helm multi-replica is the
productized scale path.

Postgres must support the `vector` extension (for example
`pgvector/pgvector:pg16`). The owner role must be a superuser when you point
at external or operator-managed Postgres.

## Search defaults

| Variable | Default | Description |
| --- | --- | --- |
| `NEAR_DUP_THRESHOLD` | `0.92` | How similar a new write must be before it is treated as a near-duplicate. |
| `RRF_K` | `60` | Ranking blend factor for hybrid search. |
| `SEARCH_DEFAULT_LIMIT` | `20` | Default number of search results when the client does not ask for a limit. |
| `BROWSE_DEFAULT_LIMIT` | `50` | Default number of browse results when the client does not ask for a limit. |
| `RESULT_MAX_LIMIT` | `100` | Maximum results allowed for search or browse. |
| `SEARCH_RECENCY_HALF_LIFE_DAYS` | `30` | Age in days at which a memory's recency boost drops to half. |
| `SEARCH_RECENCY_WEIGHT` | `0.25` | Largest recency boost (0 to 1). A memory edited now scores at most `1 +` this times an equally relevant old one. `0` turns recency off. |
| `SEARCH_PATH_BOOST` | `0.15` | Extra weight for memories whose path hint matches the search path. |
| `SEARCH_MIN_SIMILARITY` | `0.2` | Lowest meaning similarity (-1 to 1) at which a memory that matches no query keyword is still returned. `-1` turns the floor off. |
| `NEAR_DUP_CANDIDATES` | `5` | How many nearest existing memories are checked for a near-duplicate on write. |
| `OVERLAP_SCAN_LIMIT` | `2000` | How many recent memories the overlap report scans. |
| `MEMORY_USAGE_SCORE_WEIGHT` | `0.05` | Extra weight for memories that are recalled often. |
| `MEMORY_NUDGE_CAPTURE_MINUTES` | `20` | Minutes of MCP activity without a write before a tool result carries a short capture nudge. `0` turns nudges off. |
| `SEARCH_USAGE_DECAY_WEIGHT` | `0.15` | How much unused memories are down-ranked when they have not been recalled recently (0 to 1; `0` turns decay off). |
| `SEARCH_USAGE_DECAY_HALF_LIFE_DAYS` | `30` | Half-life for that usage-decay factor, measured from `last_recalled_at` (or `updated_at` when never recalled). |

## Optional LLM ingest

Used only when callers set `use_llm: true` on ingest suggest (REST or MCP).
Heuristics are the default; core remember/find never require an LLM.
LLM suggestions still pass through the same quality gate as heuristics.

| Variable | Default | Description |
| --- | --- | --- |
| `MEMORY_LLM_PROVIDER` | `openai` | `openai` (OpenAI-compatible `/chat/completions`, including OpenRouter), `anthropic`, or `google`. |
| `MEMORY_LLM_BASE_URL` | *(empty)* | For `openai`: required chat-completions base (for example `https://api.openai.com/v1` or `https://openrouter.ai/api/v1`). Empty disables the openai path. For `anthropic` / `google`: optional override of the public API host (`https://api.anthropic.com` / `https://generativelanguage.googleapis.com`). |
| `MEMORY_LLM_API_KEY` | *(empty)* | Provider API key (Bearer for openai; required for anthropic and google). |
| `MEMORY_LLM_MODEL` | `gpt-4o-mini` | Model id passed to the provider. |

Example setups:

- OpenAI: `MEMORY_LLM_PROVIDER=openai`, `MEMORY_LLM_BASE_URL=https://api.openai.com/v1`, key + model.
- OpenRouter: same provider `openai`, `MEMORY_LLM_BASE_URL=https://openrouter.ai/api/v1`, key + model.
- Anthropic: `MEMORY_LLM_PROVIDER=anthropic`, `MEMORY_LLM_API_KEY` set, model id; base URL optional.
- Google Gemini: `MEMORY_LLM_PROVIDER=google`, `MEMORY_LLM_API_KEY` set, model id; base URL optional.

## Optional decision-model ingest

Optional System One gate (TypeSafe **Jev** hosted, or open-weight **Kev**
self-hosted). Same HTTP API for both. When configured, every ingest suggest
run re-scores shaped candidates after heuristics or optional LLM propose
(kind / entry type / keep). Soft-fails to the proposed rows on error. Core
remember/find never require it.

| Variable | Default | Description |
| --- | --- | --- |
| `MEMORY_DECISION_BASE_URL` | *(empty)* | System One host root (for example a local Kev server `http://127.0.0.1:8009`, or your Jev/TypeSafe origin). Empty disables the decision gate. |
| `MEMORY_DECISION_API_KEY` | *(empty)* | Bearer token when the server requires auth. |
| `MEMORY_DECISION_MODEL` | `kev-latest` | Model id sent in the System One request body. |

When both `MEMORY_LLM_*` and `MEMORY_DECISION_*` are set: generative propose
(if `use_llm: true`) then decision re-score. Heuristics remain the default
propose path when `use_llm` is false.

## Memory lifetime

| Variable | Default | Description |
| --- | --- | --- |
| `MEMORY_DEFAULT_TTL_DAYS` | `90` | Days a new memory lives when the caller does not choose a lifetime. `0` makes new memories permanent by default. |
| `MEMORY_TTL_EXTEND_DAYS` | `90` | Each recall pushes a live memory's expiry to at least this many days from now. |
| `MEMORY_TTL_TOUCH_DEBOUNCE_HOURS` | `6` | A memory is renewed and counted at most once per this window. |
| `MEMORY_MAX_TTL_DAYS` | `730` | Renewal never pushes expiry past this many days after creation. `0` removes the ceiling. |

How these combine into a ranking and a lifetime is explained in {doc}`memory`.

## Development only

| Variable | Default | Description |
| --- | --- | --- |
| `ALLOW_HASH_EMBEDDINGS` | `false` | Start with hash vectors when the MiniLM model files are missing. Set by the local Compose overlay. Do not use it for data you want to keep: hash and MiniLM vectors cannot be compared. |

See also {doc}`docker` and {doc}`helm`.
