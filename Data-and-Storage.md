# Data & Storage

Everything is **SQLite**. There is no Postgres, no Redis, no ORM — the whole application
state lives in a handful of `.db` files under `data/`, and the connections are opened
per operation.

---

## The database files

`app/config.py` defines the paths. All of them live under `BASE_DIR/data/`, and the
directory is created on import:

```python
BASE_DIR = Path(__file__).resolve().parent.parent
DATA_DIR = BASE_DIR / "data"
DATA_DIR.mkdir(exist_ok=True)

PROFILES_JSON      = DATA_DIR / "consultants_profile_full.json"
MAPPING_JSON       = DATA_DIR / "mapping.json"
APPOINTMENTS_DB    = DATA_DIR / "appointments.db"
USER_RECORDS_DB    = DATA_DIR / "user_records.db"
AI_KNOWLEDGE_DB    = DATA_DIR / "ai_knowledge.db"
```

| File | Holds |
|---|---|
| `user_records.db` | Sessions, transcripts, tenants, panel users, users, requests, consultants, plans and subscriptions, top-ups, audit log, rate-limit counters. |
| `appointments.db` | Crawled availability and the crawl-run history. |
| `ai_knowledge.db` | The learning weights: the `concept_feedback` table (one row per tenant × counselor × concept). |
| `mapping.json` | Counselor name → booking-page URL, written by the crawler. |
| `consultants_profile_full.json` | The seed roster, imported into the `consultants` table on first run. |

`data/` is in `.gitignore` — the databases are runtime state, not source.

---

## The connection helper

`app/db.py` is the single place that opens a connection:

```python
def get_conn(db_path: Path) -> sqlite3.Connection:
    conn = sqlite3.connect(str(db_path), check_same_thread=False, timeout=10)
    conn.execute("PRAGMA journal_mode=WAL")
    conn.execute("PRAGMA busy_timeout=5000")
    return conn
```

Three details matter:

* **`check_same_thread=False`** — the app is async and the same connection object is
  used across the request; SQLite's own thread check would reject it.
* **`journal_mode=WAL`** — readers do not block the writer. This is what lets the
  crawler write while the panel reads.
* **`busy_timeout=5000`** — a concurrent write waits up to 5 seconds instead of raising
  `database is locked` immediately.

---

## The tables

### `widget_sessions` — the conversation state

```sql
CREATE TABLE IF NOT EXISTS widget_sessions (
    token TEXT PRIMARY KEY,
    state INTEGER NOT NULL,
    data TEXT NOT NULL DEFAULT '{}',
    tenant_id INTEGER DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL
)
```

* `token` is `uuid4().hex` — 32 hex characters.
* `state` is the integer state machine (see [Intake Flow](Intake-Flow)).
* `data` is a **JSON blob** holding the collected answers, the GHQ progress, and the
  `_custom` dictionary.
* `expires_at` is set at creation to `now + WIDGET_SESSION_TTL` (24 hours by default).

### `widget_messages` — the transcript

```sql
CREATE TABLE IF NOT EXISTS widget_messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    token TEXT NOT NULL,
    role TEXT NOT NULL,
    text TEXT NOT NULL,
    tenant_id INTEGER DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

`role` is `"user"` or `"bot"`. Every message in and out is written here, which is what
makes the session resumable and the transcript auditable.

### `tenants` — the multi-tenant spine

```sql
CREATE TABLE IF NOT EXISTS tenants (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    api_key TEXT UNIQUE NOT NULL,
    allowed_domains TEXT DEFAULT '',
    active INTEGER DEFAULT 1,
    flow_config TEXT DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

* `api_key` is `"nk_" + secrets.token_hex(16)` — 32 hex characters after the prefix.
* `slug` is derived from the name, with `-2`, `-3`, … appended until it is unique.
* `flow_config` is the flow JSON described in [Intake Flow](Intake-Flow).
* `allowed_domains` is a comma-separated list; an empty list means "no domain check".

### `panel_users` — admin accounts

```sql
CREATE TABLE IF NOT EXISTS panel_users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL,
    tenant_id INTEGER,
    active INTEGER DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

`role` is `super_admin` or `admin`. A `super_admin` account has `tenant_id = NULL` and
sees every tenant; a regular `admin` is bound to one tenant. The password is stored as a
**hash**, never in plain text.

### `announcements` — the banner

```sql
CREATE TABLE IF NOT EXISTS announcements (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id INTEGER NOT NULL,
    text TEXT NOT NULL,
    active INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

One active announcement per tenant; the widget renders it above the chat.

### `users` — the visitor

```sql
CREATE TABLE IF NOT EXISTS users (
    tenant_id INTEGER NOT NULL DEFAULT 1,
    phone TEXT NOT NULL,
    full_name TEXT NOT NULL,
    name_norm TEXT NOT NULL DEFAULT '',
    first_telegram_id INTEGER,
    request_count INTEGER DEFAULT 0,
    status TEXT NOT NULL DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_seen TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (tenant_id, phone, name_norm)
)
```

The primary key is **composite**: `(tenant_id, phone, name_norm)`. `name_norm` is a
normalised form of the name, so the same person under two spellings is one row, while
two different people sharing a phone number stay separate.

`status` is `active` by default. **Nobody is blocked by the widget** — a repeated
phone number only raises a conflict for the panel to review.

### `user_requests` — the request record

```sql
CREATE TABLE IF NOT EXISTS user_requests (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id INTEGER DEFAULT 1,
    telegram_id INTEGER,
    phone TEXT,
    full_name TEXT,
    gender TEXT,
    age INTEGER,
    topic TEXT,
    has_prev_therapy INTEGER,
    prev_detail TEXT,
    expectation TEXT,
    preferred_gender TEXT,
    branch TEXT,
    ghq_scores TEXT,
    ghq_total INTEGER,
    recommendations TEXT,
    request_number INTEGER,
    session_token TEXT,
    custom_data TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

This is the table the admin panel and the Excel export read.

* `ghq_scores` holds the four sub-scores as JSON; `ghq_total` holds the total as an
  integer, so it can be sorted and filtered without parsing JSON.
* `recommendations` holds the matched counselors as JSON.
* `custom_data` holds everything the tenant added beyond the standard fields.
* `request_number` is the **sequential per-tenant** number shown to the visitor
  (`ثبت درخواست نوبت ۱۲`). It is not the primary key.

### `consultants` — the roster

```sql
CREATE TABLE IF NOT EXISTS consultants (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id INTEGER DEFAULT 1,
    name TEXT NOT NULL,
    ability REAL DEFAULT 2.0,
    location TEXT DEFAULT 'هر دو',
    education_experience TEXT,
    general_area TEXT,
    general_area_2 TEXT,
    specializations TEXT,
    detailed_topics TEXT,
    age_range TEXT,
    license TEXT,
    notes TEXT,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

The text columns are the **free-text profile** the matching engine searches. `ability`
is the coefficient (1.0 / 2.0 / 3.0), `location` is `ظفر` / `خیابان ایران` / `هر دو`,
and `age_range` is a text range like `25-60`.

There is **no UNIQUE index on `name`** — the same name can appear in different tenants.

### `upload_history` — the import log

```sql
CREATE TABLE IF NOT EXISTS upload_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id INTEGER DEFAULT 1,
    consultant_count INTEGER,
    file_size_bytes INTEGER,
    uploaded_by INTEGER,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

### `concept_feedback` — the learning weights

```sql
CREATE TABLE IF NOT EXISTS concept_feedback (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id INTEGER DEFAULT 1,
    counselor_name TEXT NOT NULL,
    concept TEXT NOT NULL,
    ghq_level TEXT DEFAULT 'normal',
    positive_signals INTEGER DEFAULT 0,
    negative_signals INTEGER DEFAULT 0,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(tenant_id, counselor_name, concept)
)
```

One row per `(tenant, counselor, concept)` triple. The uniqueness constraint is what
makes the counters accumulate with an `ON CONFLICT ... DO UPDATE` upsert instead of
duplicating.

### `appointments` — the crawled availability

```sql
CREATE TABLE IF NOT EXISTS appointments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    counselor_name TEXT, date TEXT, time TEXT, room TEXT,
    status TEXT, branch TEXT, fetched_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

Indexed on `(counselor_name, status)`, because that is exactly the query the matching
engine runs to count free slots.

### `crawl_runs` — the health log

```sql
CREATE TABLE IF NOT EXISTS crawl_runs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    finished_at TIMESTAMP,
    total INTEGER DEFAULT 0,
    done INTEGER DEFAULT 0,
    free_slots INTEGER DEFAULT 0,
    ok INTEGER DEFAULT 0,
    error TEXT
)
```

Every crawl — scheduled or manual — writes a row here. The admin dashboard reads the
last one to show whether the data is fresh, and `CRAWL_STALE_AFTER_SECONDS` (6 hours
by default) is the threshold at which the panel warns that the data is stale.

---

## Tenant isolation

Almost every table carries a `tenant_id` column, defaulting to `1` — the primary
(demo) tenant. `_migrate_tenant_columns()` walks this list and adds the column if an older
database is missing it:

```python
_TENANT_TABLES = [
    "widget_sessions", "widget_messages", "users", "user_requests",
    "consultants", "upload_history", "concept_feedback",
]
```

`tenants`, `panel_users` and `announcements` are tenant-scoped by design, so they are
not in the list.

Every read and write of a session, a request, a consultant or a learning weight is
filtered by `tenant_id`. Two centres sharing one deployment never see each other's
data.

---

## Startup sequence

`init_all_dbs()` runs at application start and is deliberately ordered:

```python
user_db.init_user_db()                    # users, user_requests
user_db.init_consultants_db()             # consultants, upload_history
internal_ai_engine.init_learning_db()     # concept_feedback
crawler.init_db()                         # appointments, crawl_runs
tenants_mod.seed_initial_data()           # tenants, panel_users, announcements
init_widget_sessions_db()                 # widget_sessions, widget_messages
_migrate_tenant_columns()
_seed_consultants_from_json(user_db)
```

* Every `CREATE TABLE` is `IF NOT EXISTS` — the sequence is safe to repeat.
* The session tables are created **before** `_migrate_tenant_columns()`, because the
  migration builds indexes on those very tables.
* `_seed_consultants_from_json()` only imports the JSON roster **if the `consultants`
  table is empty** — a fresh database is seeded, an existing one is left alone.

`seed_initial_data()` also creates the demo tenant if it is missing, and the
super-admin account when `SUPER_ADMIN_PASSWORD` is set, so a fresh deployment is
usable immediately.

---

## Plans, top-ups and bookkeeping tables

The v2 tables all live in `user_records.db` and are created by the versioned migrations
in `app/migrations.py` (the applied version is recorded in `schema_version`):

| Table | Purpose |
|---|---|
| `plans` | The plan catalogue: name, mode, tier, LLM settings, and the two monthly limits (`message_quota`, `introduction_quota`; `-1` = unlimited). No price column — prices live on the public pricing page. |
| `tenant_plans` | Each tenant's current plan and period usage. |
| `plan_history` | One row per plan change, for the record. |
| `topup_packages` | Purchasable request top-ups. |
| `topup_requests` | Tenants' top-up purchase requests and their approval status. |
| `audit_log` | The panel audit trail, written by `app/audit_service.py`. |
| `few_shot_examples` | Super-admin examples that steer the LLM plans. |
| `rate_limits` | Fixed-window rate-limit counters, written by `app/ratelimit.py`. |
| `schema_version` | The applied-migration marker. |

---

## Retention

`gc_expired_sessions()` is called by the scheduler:

```python
conn.execute("DELETE FROM widget_sessions WHERE expires_at < datetime('now', '-30 days')")
conn.execute("DELETE FROM widget_messages WHERE created_at < datetime('now', '-30 days')")
conn.execute("DELETE FROM widget_messages WHERE token NOT IN (SELECT token FROM widget_sessions)")
```

Three deletions, in order:

1. Sessions **30 days past** their expiry — expired sessions are kept for a month so
   the admin inbox can still show recent conversations.
2. Messages older than 30 days, regardless of the session.
3. Messages whose session no longer exists — the orphan cleanup.

**Requests are never deleted by the GC.** `user_requests` is the business record and
lives until an operator removes it.

---

## The four timeouts and limits

From `app/config.py`:

| Setting | Default | Meaning |
|---|---|---|
| `WIDGET_SESSION_TTL` | 24 hours | How long a visitor session stays valid. |
| `ADMIN_SESSION_TTL` | 4 hours | How long a panel login stays valid. |
| `MAX_MESSAGE_LENGTH` | 2000 | Longest accepted message; longer input is **truncated**, not rejected. |
| `CRAWL_STALE_AFTER_SECONDS` | 6 hours | When the panel warns that availability data is old. |

---

## Related pages

* [Intake Flow](Intake-Flow) — what the `data` JSON blob holds.
* [GHQ-28 Screening](GHQ-28-Screening) — the answer format stored in `ghq_scores`.
* [Matching Engine](Matching-Engine) — the tables the engine reads and writes.
* [Crawler](Crawler) — the `appointments` and `crawl_runs` tables.
* [Architecture](Architecture) — the layers and the request path.
