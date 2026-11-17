# Architecture

How a message typed by a stranger in Tehran reaches a counselor's name in a SQLite row, and
what stands between them.

---

## The four layers

```mermaid
graph TB
    subgraph Browser["Browser"]
        L["static/widget.js<br/>loader · bubble · iframe"]
        A["static/widget-app.js<br/>in-iframe app"]
    end
    subgraph Server["FastAPI process"]
        M["app/main.py<br/>middleware · headers · CORS · scheduler"]
        C["app/routers/chat.py<br/>/api/chat/*"]
        AD["app/routers/*<br/>/admin/* (five modules)"]
        S["app/session_store.py<br/>flow state machine"]
        E["app/internal_ai_engine.py<br/>SpiralMatchEngine"]
        G["app/ghq_analyzer.py<br/>GHQ-28"]
        U["app/user_db.py<br/>users · requests · roster"]
    end
    subgraph Storage["SQLite (data/)"]
        D1[("user_records.db")]
        D2[("appointments.db")]
        D3[("ai_knowledge.db")]
    end
    L -->|"iframe src<br/>/widget?key=…"| M
    A -->|"fetch JSON"| M
    M --> C
    M --> AD
    C --> S
    S --> G
    S --> E
    E --> U
    C --> U
    AD --> U
    U --> D1
    G -.-> D3
    C -.-> D2
    AP["app/crawler.py"] --> D2
    AP -->|"scheduled every 2h"| External(("center's<br/>public pages"))
```

**Layer 1 — the browser.** Two files do the work. `static/widget.js` is the embed loader
that a clinic's site includes; it injects a stylesheet, a bubble button and a hidden
`iframe`. `static/widget-app.js` runs *inside* that iframe and owns the conversation.

**Layer 2 — the HTTP surface.** `app/main.py` builds the FastAPI app, installs the
middleware, mounts the static directory, and starts the scheduler. The routers hang off
it: `app/routers/chat.py` (what the widget talks to) and five `/admin` modules —
`admin.py`, `inbox_leads.py`, `plans.py`, `report.py` and `super_routes.py`, with shared
helpers in `panel_common.py` (what the staff talk to).

**Layer 3 — the domain logic.** `app/session_store.py` is the flow engine: it holds the
state machine, validates each answer against the current step's type, and decides what the
next prompt is. `app/internal_ai_engine.py` and `app/ghq_analyzer.py` are pure functions
over the data — they do not know about HTTP.

**Layer 4 — storage.** Three SQLite files under `data/`. `user_records.db` holds tenants,
panel users, announcements, visitors, requests and the consultant roster.
`appointments.db` holds crawled free slots and crawl history. `ai_knowledge.db` holds the
concept-feedback weights.

---

## Tenant isolation

Every table that holds visitor or roster data carries a `tenant_id` column, and every
query in the admin panel filters on it. The `tenant_id` is never taken from the request
body — it is derived from the signed session cookie, and for the chat API from the API key.
A panel user with `role='admin'` sees only their own tenant; `role='super_admin'` sees all
of them.

The isolation boundary is therefore **three layers deep**:

1. **Credential** — the chat API key or the panel session cookie.
2. **Lookup** — key → tenant row; cookie → `(username, role, tenant_id)`.
3. **Filter** — every SELECT and UPDATE appends `WHERE tenant_id = ?`.

The API key is looked up with `SELECT ... FROM tenants WHERE api_key = ? AND active = 1`,
so a deactivated tenant's key stops working immediately — no restart needed.

---

## The flow state machine

The engine in `app/session_store.py` stores a **numeric state** per session, not a string
enum. That keeps the transitions a plain integer comparison, and the persistence a single
INTEGER column.

| State | Meaning | What the next message does |
|---|---|---|
| `0` | Just started. Nothing collected yet. | Reads the first step of the flow. |
| `1…N` | Answering step *N* of the flow. | Validates the answer, stores it in `data`, advances to step *N+1* — or to the GHQ stage, or to an ending. |
| `-3` | The GHQ opt-in question. | Records the yes/no answer; «بله» starts the screen, «خیر» skips straight to the ending. |
| `-1` | Running the 28-item screen. | Advances the question index, and at question 28 computes the scores. |
| `-2` | Finished — the flow's ending has been produced (the `recommend` shortlist or the `lead_capture` thank-you). | Returns the final message again (idempotent) and rejects further input. |

### The steps

A flow is a list of step dictionaries, stored per tenant in `tenants.flow_config` as JSON.
The seeded demo tenant's flow is `DEFAULT_DEMO_FLOW` in `app/tenants.py`; tenants created
in the panel start from `default_public_flow()` in the same module. A tenant's panel
editor rewrites the stored JSON live.

A step has a `type` and a `key`, and optionally a `label`, `options`, a `source` key, and
a `conditional` string.

| Type | Validation | Stored as |
|---|---|---|
| `text` | Non-empty after stripping. | String. |
| `phone` | Normalized first (+98 / 0098 prefixes and separators are folded to the local form), then exactly 11 digits in the Iranian mobile prefix ranges, and not a "suspicious" patterned number (see `is_suspicious_phone`). | String, normalized. |
| `number` | Parses as an integer; accepted only when `0 < n < 150`. | Integer. |
| `choice` | Must be one of the step's `options`. | The chosen option's value. |
| `chips` / `chips+text` | Rendered as tappable chips (with an optional free-text box); validated like `choice` / `text`. | The chosen option's value or the typed text. |

### Conditional steps

A step may carry a `conditional` — a single string of the form `"key=value"`. The step
is shown only when the stored answer for `key` equals `value` (compared as strings; a
stored boolean compares as «بله» / «خیر»). A step whose condition fails is **skipped**,
and the visitor never sees it.

This is how the flows ask for the details of a previous therapy only when the visitor
said they have had therapy before (`conditional: "has_prev_therapy=بله"`), and how the
demo flow asks about the spouse's relationship only when the visitor is seeking
counseling for their child (`conditional: "relationship=برای فرزندم"`).

### The two endings

| Ending | When it is chosen | What it does |
|---|---|---|
| `RECOMMEND` | The flow's `ending` is `recommend` and the engine found at least one counselor. | Renders the two best matches with a reason line and a booking link, and records positive feedback for the concepts that were matched. |
| `LEAD_CAPTURE` | The flow's `ending` is `lead_capture`, **or** the engine found nothing. | Saves the request and shows a "we will call you" message. A visitor is never left with nothing. |

---

## The request lifecycle of one session

```mermaid
sequenceDiagram
    participant V as Visitor
    participant W as widget-app.js
    participant C as /api/chat
    participant S as session_store
    participant U as user_db
    participant E as SpiralMatchEngine

    V->>W: clicks the bubble
    W->>C: POST /api/chat/session {key}
    C->>C: resolve tenant by key, check domain
    C->>S: create_session(tenant_id, flow)
    S-->>C: {token, state, message, prompt, quick_replies}
    C-->>W: 200 JSON
    W-->>V: renders the welcome message

    loop for each step
        V->>W: types an answer
        W->>C: POST /api/chat/message {token, message}
        C->>S: handle_message(token, message)
        S->>S: validate against the current step
        S->>U: write the collected field
        S-->>C: {state, message, prompt, done}
        C-->>W: 200 JSON
        W-->>V: renders the next prompt
    end

    V->>W: answers the 28th GHQ item
    W->>C: POST /api/chat/message
    C->>S: handle_message → GHQ complete
    S->>U: save_user_consultation(...)  %% persisted BEFORE matching
    S->>E: match(profile, concepts, ghq)
    E-->>S: top 2 counselors + reasons
    S-->>C: {done: true, message: …}
    C-->>W: 200 JSON
    W-->>V: shows the shortlist
```

The order in the last block is deliberate and is the reason a lead is never lost: the
request is written to `user_requests` **before** the engine runs, so an engine failure or an
empty roster still leaves a callable lead in the panel.

---

## Storage layout

### `data/user_records.db`

| Table | Purpose | Key columns |
|---|---|---|
| `tenants` | One row per clinic. | `slug` (unique), `api_key` (unique), `allowed_domains`, `flow_config` (JSON), `active` |
| `panel_users` | Admin accounts. | `username` (unique), `password_hash`, `role` (`super_admin` / `admin`), `tenant_id` |
| `announcements` | Broadcast messages shown to visitors. | `tenant_id`, `text`, `active` |
| `users` | Visitor identities. | composite PK `(tenant_id, phone, name_norm)`, `status`, `request_count` |
| `user_requests` | One row per intake request. | `tenant_id`, `full_name`, `phone`, `topic`, `ghq_scores`, `ghq_total`, `recommendations` (JSON), `request_number`, `session_token`, `custom_data` (JSON) |
| `consultants` | The counselor roster. | `tenant_id`, `name`, `ability`, `location`, `education_experience`, `general_area`, `general_area_2`, `specializations`, `detailed_topics`, `age_range`, `license`, `notes` |
| `upload_history` | Roster import log. | `tenant_id`, `consultant_count`, `file_size_bytes`, `uploaded_by` |
| `widget_sessions` / `widget_messages` | Live chat sessions and their messages. | `token`, `tenant_id`, `state`, `data` (JSON), `expires_at` |
| `plans` / `tenant_plans` | The plan catalogue and each tenant's subscription. | `code`, `monthly_quota`, `llm_mode`, `current_period_requests` |
| `plan_history` | Plan changes per tenant. | `tenant_id`, `action`, `details` |
| `topup_packages` / `topup_requests` | Purchasable top-ups and tenants' purchase requests. | `price_rials`, `requests_count`, `status` |
| `audit_log` | The panel audit trail. | `actor`, `action`, `details` |
| `few_shot_examples` | Super-admin examples that steer LLM plans. | `tenant_id`, `input`, `output` |
| `rate_limits` | Rate-limit counters (fixed windows). | `key`, `window_start`, `count` |
| `schema_version` | The applied-migration marker. | `version` |

### `data/appointments.db`

| Table | Purpose | Key columns |
|---|---|---|
| `appointments` | One row per free slot. | `tenant_id`, `counselor_name`, `date`, `time`, `room`, `status`, `branch`, `fetched_at` |
| `crawl_runs` | One row per crawl execution. | `started_at`, `finished_at`, `total`, `done`, `free_slots`, `ok`, `error` |

### `data/ai_knowledge.db`

| Table | Purpose | Key columns |
|---|---|---|
| `concept_feedback` | The learning weights. | unique `(tenant_id, counselor_name, concept)`, `positive_signals`, `negative_signals`, `ghq_level` |

### Migrations

Schema changes are **versioned migrations** in `app/migrations.py`: a `schema_version`
table records what has run, and each migration applies once. Two older mechanisms still
run alongside: `app/db.py` adds missing `tenant_id` columns at startup, and the `users`
table is special-cased in `app/user_db.py` — if its primary key is not exactly
`(tenant_id, phone, name_norm)`, the table is rebuilt and swapped. That exists because an
older single-tenant schema keyed users on the phone number alone, and the composite key
is what makes per-tenant identity correct.

SQLite is opened in **WAL mode** with `busy_timeout=5000`, which is what allows the admin
panel to read while the crawler writes.

---

## The scheduler

`app/main.py` registers three jobs on an `AsyncIOScheduler` during `lifespan`:

| Job | Interval | What it does |
|---|---|---|
| `crawl` | every 2 hours | Re-scrapes the center's public pages for free slots. |
| `gc_sessions` | every 60 minutes | Deletes sessions 30 days past expiry and purges messages older than 30 days. |
| `monthly_quota_reset` | every 60 minutes | Resets plan quotas whose billing period has rolled over. |

The jobs are registered in every worker, but each run takes a **database lease**
(`app/crawl_state.py`), so only one worker actually executes a given job. That is what
makes the shipped multi-worker setup (`--workers ${WEB_CONCURRENCY:-2}`) safe.

---

## The crawler

`app/crawler.py` fetches the center's public counselor/appointment pages, parses them with
BeautifulSoup, and writes the open slots into `appointments`. It has three behaviours worth
knowing:

* **Retry with backoff** — a failed request is retried up to a small number of times with
  an increasing delay.
* **A direct-connection fallback** — when the request path through the network is blocked,
  the crawler retries the same URL with a fresh, direct session.
* **Run bookkeeping** — every execution writes a `crawl_runs` row with `total`, `done`,
  `free_slots`, `ok` and `error`, and the admin panel's crawl section reads the last of
  them.

The crawl result is what the matcher uses as the "live availability" signal — a counselor
with open slots this week outranks an equally-suitable colleague with none.

---

## Request pipeline and middleware

`app/main.py` installs a middleware that, for every response:

1. Adds `X-Content-Type-Options: nosniff`.
2. Adds `X-Frame-Options: SAMEORIGIN` — **except** for `/widget`, which must be embeddable
   in an iframe on a third-party domain.
3. Adds `Referrer-Policy: strict-origin-when-cross-origin`.

CORS is an explicit allow-list built from `CORS_ORIGINS` (comma-separated domains).
`"*"` is never used; the widget talks to its own server from an iframe, so the browser's
same-origin iframe rules apply and the chat API is not CORS-dependent in the normal
deployment.

---

## Rate limiting

| Surface | Limit | Key | Enforcement |
|---|---|---|---|
| `/api/chat/*` | 60 requests / 60 seconds | client IP + session token | Database-backed fixed window in `app/ratelimit.py`; the 61st request in a window returns `429`. |
| `/admin/login` | 10 attempts / 5 minutes | client IP | The same database-backed limiter; further attempts return `429`. |

Because the counters live in SQLite, they are shared by every worker and survive
restarts.

---

## Configuration

`app/config.py` reads the environment (populated from `.env`) and exposes typed module-level
constants. The full list, with defaults and production guidance, is in
[Setup and Deployment](Deployment#environment-variables).

The most important ones:

| Variable | Purpose | Production value |
|---|---|---|
| `SECRET_KEY` | Signs panel session cookies. | Random 32-byte hex. Rotating it invalidates all panel sessions. |
| `CORS_ORIGINS` | Allowed browser origins. | Exactly the domains that embed the widget. Never `*`. |
| `SUPER_ADMIN_PASSWORD` | Initial super-admin password, used once at seed time. | Long random value; change it in the panel afterwards. |
| `ADMIN_PANEL_PASSWORD` | Initial tenant-admin password. | Same. |
| `COOKIE_SECURE` | Sets the `secure` flag on session cookies. | `1` behind HTTPS. |

---

## What is deliberately *not* here

* **No required external LLM.** The built-in engine is local and deterministic — see
  [Matching Engine](Matching-Engine). Tenants on an LLM plan can optionally call an
  operator-configured LLM endpoint (`app/llm_service.py`), with the rule engine as the
  fallback.
* **No websocket layer.** The widget uses plain `fetch` request/response; there is no
  streaming, so a message is rendered when the whole response is ready.
* **No message queue.** The crawler runs in-process on the scheduler.
* **Multi-worker is supported.** Rate limiting is database-backed and the scheduler jobs are lease-guarded, as described above.
* **No client-side PHI storage.** The visitor's answers live in the server-side session
  row and in `user_requests`; the browser only holds the opaque session token.

---

## Related pages

* [API Reference](API-Reference) — the HTTP contract these layers implement.
* [Matching Engine](Matching-Engine) — the scoring layer in detail.
* [Multi-Tenancy](Architecture) — the isolation model and the tenant panel.
* [Admin Panel](Admin-Panel) — the staff-facing surface.
