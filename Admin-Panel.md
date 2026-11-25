# Admin Panel

The admin panel is a **server-rendered FastAPI app** — Jinja2 templates, no SPA, no
JavaScript framework. It lives at `/admin` and is mounted from five router modules
(`app/routers/admin.py`, `inbox_leads.py`, `plans.py`, `report.py`, `super_routes.py`,
with shared helpers in `panel_common.py`). Templates live in `app/templates/`.

There are **58 routes**. Beyond the pages described below, clinic admins also get
branch management (`/admin/branches`), a report page with CSV export (`/admin/report`)
and top-up purchasing (`/admin/topups`). Everything below is what the code actually
does — not a product wishlist.

---

## Two roles, two panels

| Role | Sees | Home |
|---|---|---|
| `admin` | One clinic. Its conversations, leads, flow, roster, feedback. | `/admin` |
| `super_admin` | All clinics. Creates tenants, issues keys, resets passwords, toggles clinics. | `/admin` (renders the super view) |

`super_admin` users are **blocked** from the clinic pages with `403`:

```python
if user["role"] == "super_admin":
    raise HTTPException(status_code=403, detail="این صفحه مخصوص مشتریان است.")
```

That guard is on `/inbox`, `/leads`, `/export`, `/conflicts`, `/announcement`, `/flow`,
`/upload`, `/consultants`, `/feedback`, and `/crawl*`.

---

## Authentication

### Session cookies

Login is a `POST` form at `/admin/login` with `username` and `password`. On success the
server sets a **signed** cookie (`itsdangerous`), with `httponly` and `samesite=lax`,
and `secure` when the deployment is HTTPS. The cookie carries the user id and the role;
it is not a JWT and is not readable by the client.

Every protected route calls `_current_user(request)` and redirects to `/admin/login`
with a `303` when there is no valid session.

### Password hashing

Passwords are hashed with **PBKDF2-HMAC-SHA256, 100,000 iterations**, with a per-user
random salt (`app/auth.py`). Verification is `hmac.compare_digest` — constant time.

### Login rate limit

**10 attempts per 5 minutes per IP**, enforced by the same database-backed limiter as
the chat API (`app/ratelimit.py`), so the counter is shared across workers. Over the
limit, the login page is re-rendered with status `429` and the message «تلاش‌های ورود
بیش از حد مجاز. ۵ دقیقه صبر کنید.»

### Changing a password

`/admin/password` is **super-admin only** — a clinic admin is told to contact the
super admin. The form requires the current password, a new password of **at least 8
characters**, and the new password twice.

---

## The clinic dashboard — `/admin`

`_collect_tenant_stats(tenant_id)` reads the numbers straight out of SQLite:

* total users for the tenant,
* total requests,
* active chats,
* and the last crawl information.

The page also shows the **active announcement** (if any) and the **GHQ toggle state** of
the flow, and it exposes the action buttons for everything below.

---

## The conversation inbox

### `/admin/inbox`

Lists every session for the tenant: token, state, the stored `data` blob, creation and
update timestamps, and the first line of the last bot message. The list is scoped by
`tenant_id` for `admin` users.

### `/admin/inbox/{token}`

The full transcript of one conversation — every message from `widget_messages`, in
order, with the bot messages rendered as HTML and the visitor's as plain text. This is
where staff read what actually happened before they call back.

The inbox is the reason `widget_messages` is written on **every** turn, including the
welcome message. A session that was never answered is still visible.

---

## Leads

### `/admin/leads`

`_list_leads(tenant_id)` returns one row per request:

```sql
SELECT id, full_name, phone, gender, age, topic, ghq_total, request_number,
       created_at, recommendations
FROM user_requests WHERE tenant_id=? ORDER BY created_at ...
```

So a lead is a **completed intake**: who, how to reach them, the basic profile, the
GHQ total if the screening was taken, which visit number it is, and the counselors that
were recommended.

### `/admin/export`

The same data as a **Persian Excel file** — the header row and the cells are written
right-to-left so it opens correctly in Excel with a Persian locale.

---

## Conflict resolution

### `/admin/conflicts`

Two panels:

1. **Phone conflicts** — `user_db.list_phone_conflicts(tenant_id)`. A conflict exists
   when one phone number is registered under more than one name. This is the natural
   consequence of shared family numbers, and it needs a human decision, not a heuristic.
2. **Suspicious numbers** — `user_db.get_suspicious_phones(tenant_id)`.

### `POST /admin/conflicts/resolve`

Marks a specific record as resolved, and redirects back with `?ok=1` so the page can
flash `"✅ تعارض رسیدگی شد."`.

---

## Announcements

### `POST /admin/announcement`

Sets the tenant's broadcast text. The active announcement is delivered to every new
session: `POST /api/chat/session` reads the latest row where `active = 1` and returns
it in the `announcement` field, and the widget renders it as a banner above the first
message.

---

## The flow editor

### `POST /admin/flow`

The intake flow is edited as a form, not as code. The form posts:

| Field | Meaning |
|---|---|
| `welcome` | The first message the visitor sees. |
| `ghq` | Whether the GHQ screen is offered. |
| `ending` | Which ending to use: `recommend` or `lead_capture`. |
| `thanks_text` | The text shown in the `lead_capture` ending. |
| `steps_json` | The step list, as a JSON array. |

The server parses `steps_json` with `json.loads`, requires it to be a **non-empty list**,
and then **sanitises every step** before saving — so the panel cannot store a malformed
flow that would break the state machine at runtime.

Because the flow is stored in the database and read at request time, **a change takes
effect on the next session — no redeploy.** That is the whole point of the design.

The step format, the conditional mechanism, and the two endings are described in
[Architecture](Architecture) and [Intake-Flow](Intake-Flow).

---

## The counselor roster

### `POST /admin/upload`

Uploads an Excel file (`.xlsx`) that replaces the clinic's counselor data.

The handler checks three things before it touches the database:

1. the file is **at most 5 MB**,
2. it starts with the `PK` magic bytes — a real ZIP container, i.e. a real `.xlsx`
   rather than a renamed CSV,
3. the filename ends in `.xlsx` or `.xlsm`.

The parsing itself is `app/excel_to_json.py`, and it is **block-aware**: in the
center's real file each counselor spans several rows — the first row of the block holds
the name, and the rows below carry the rest of the data. The parser therefore
aggregates from each name row to the next one. It also normalises the work location
into exactly three forms (`ظفر` / `خیابان ایران` / `هر دو`) and clamps the ability
coefficient to `1.0`, `2.0` or `3.0`.

`replace_consultants()` **fully replaces** the tenant's roster in one transaction, and
returns a diff — `old_count`, `new_count`, `added`, `removed` — which is shown in the
flash message and written to `upload_history`.

### `/admin/consultants`

Lists the current roster: name, ability, location, age range, education and experience,
general area, license.

### `/admin/consultants/download`

Downloads the current roster as an Excel file, so an admin can edit it offline and
upload it back.

---

## Feedback and the learning weights

### `POST /admin/feedback`

Staff can mark a recommendation as right or wrong, per concept.

The form posts `counselor_name`, `concept_num` and `verdict`. `concept_num` indexes
`FEEDBACK_CONCEPTS`, a table of **11 clinical concepts** — each entry pairs a Persian
label with the engine's key. An out-of-range number is rejected with
`"❌ شماره مفهوم نامعتبر است."`.

The verdict is written through `engine.record_feedback_direct(...)`, which adjusts the
**self-learning weight** for that concept. Over time, a concept that keeps being
rejected gets down-weighted, and one that keeps being accepted gets up-weighted. The
mechanism is described in [Matching Engine](Matching-Engine).

---

## The crawler

### `GET /admin/crawl/status`

Returns live progress as JSON so the dashboard can poll it:

```json
{
  "running": false,
  "last_finished": "2026-10-19 21:14:02",
  "started_at": "2026-10-19 21:13:40",
  "total": 47,
  "done": 47,
  "current": ""
}
```

### `POST /admin/crawl`

Starts a manual crawl of the availability calendar. The crawl is **single-flight**: a
second request while one is running is rejected, and the status endpoint reports
`running: true`.

Both crawler routes are **restricted to the `demo` tenant** — the manual crawl is
wired to the seeded demo tenant's center, so another clinic's admin gets `403`:

```python
if tenant["slug"] != "demo":
    return JSONResponse({"running": False}, status_code=403)
```

The crawler itself is described in [Crawler](Crawler).

---

## The super-admin panel

Six routes under `/admin/super/`:

| Route | What it does |
|---|---|
| `POST /admin/super/tenants` | Creates a new clinic: name, slug, password, API key, flow. |
| `POST /admin/super/tenants/{id}/regenerate-key` | Issues a new API key and invalidates the old one. |
| `POST /admin/super/tenants/{id}/reset-password` | Sets a new password for a clinic admin. |
| `POST /admin/super/tenants/{id}/toggle` | Enables or disables a clinic. A disabled clinic's chat API returns `403`. |
| `POST /admin/super/tenants/{id}/domains` | Sets the `allowed_domains` list that the chat API enforces. |
| `POST /admin/super/tenants/{id}/add-admin` | Adds another admin account for a clinic. |
| `POST /admin/super/tenants/{id}/assign-plan` | Assigns a plan to a clinic; the same area resets quotas and applies a quota override. |
| `POST /admin/super/tenants/{id}/llm` | Sets the clinic's LLM endpoint and (Fernet-encrypted) API key; `/llm/models` and `/llm/test` probe the provider. |
| `GET/POST /admin/super/plans` (+ `/new`, `/{id}/edit`) | The plan catalogue: create and edit plans (mode, tier, LLM settings, and the two monthly limits — see below). |
| `GET/POST /admin/super/topups` | Top-up packages and tenants' purchase requests. |
| `GET/POST /admin/super/examples` | Few-shot examples that steer the LLM plans. |

The super-admin dashboard (`super_tenants.html`) lists every clinic with its slug,
status, key, user count and request count.

### Plan tiers and limits

Since migration 16 the catalogue has three commercial tiers (the old
fourth tier was removed and its features merged upward; names shifted
one step down):

| Tier | Mode | Smart messages / month | Introductions / month | Production price |
|---|---|---|---|---|
| Base | Weak (rule engine, no AI) | unlimited (not metered) | 30 | 1,960,000 تومان |
| Standard | Advanced, DeepSeek | 1,500 | 80 | 4,980,000 تومان |
| Professional | Advanced, customer's own model | unlimited | 200 | negotiated |

The Professional tier is the only one with the periodic report; the
learning-from-feedback and multi-admin features are Standard and
Professional. Gates read the tier stored on the plan (`plans.tier`),
never the quota values.

Both monthly limits are edited per plan in the plan form
(`super_plan_form.html`) and saved through `plan_service.update_plan`.
Blank or `-1` means unlimited; `0` locks from the start. Values are
range-validated (an oversized value is a form error, not a database
overflow), and the `plan.update` audit entry records the new limits
together with the previous ones. Enforcement (`check_lock`,
`increment_messages`, `increment_introductions`) reads only the stored
plan row, so a panel change takes effect immediately with no code
change. Prices themselves are presentation data on the public pricing
page — plan records carry no price column and there is no payment
gateway; plans are assigned by the super admin.

---

## Templates

| File | Screen |
|---|---|
| `base.html` | The shared layout: header, navigation, flash messages, RTL styling. |
| `admin_login.html` | The login form. |
| `admin_dashboard.html` | The clinic dashboard. |
| `admin_inbox.html` | The conversation list. |
| `admin_inbox_detail.html` | One full transcript. |
| `admin_leads.html` | The lead table. |
| `admin_conflicts.html` | Conflict resolution and suspicious numbers. |
| `admin_consultants.html` | The roster manager. |
| `admin_password.html` | The super-admin password change. |
| `admin_branches.html` | Branch management for the clinic. |
| `admin_report.html` | The report page (with CSV export). |
| `admin_topups.html` | Top-up packages and purchase flow. |
| `_nav.html` | The shared navigation partial. |
| `super_tenants.html` | The tenant management table. |
| `super_plans.html` / `super_plan_form.html` | The plan catalogue and its editor. |
| `super_topups.html` | Top-up package administration. |
| `super_examples.html` | Few-shot example management. |

All of them inherit from `base.html`, which carries the `dir="rtl"` and the Persian
typography.

---

## What the panel does *not* have

Being explicit about this is more useful than a feature list:

* **No API for the panel itself.** Every panel action is a form POST that re-renders a
  page. There is no JSON admin API.
* **No real-time updates.** The crawler status is polled by the dashboard with a plain
  `fetch` loop; the inbox does not push.
* **No CSRF tokens.** The panel relies on `SameSite=Lax` cookies and the login rate
  limit. A form POST from a cross-site page would carry the cookie on a top-level
  navigation, so this is a deliberate simplification, not an oversight — but it is a
  real gap if you deploy this to the open internet.
* **An audit log exists.** Panel actions are written to the `audit_log` table by
  `app/audit_service.py`; plan changes are recorded in `plan_history`, and roster
  uploads in `upload_history`.

---

## Related pages

* [Multi-Tenancy](Architecture) — how a tenant is created, and what it isolates.
* [Intake-Flow](Intake-Flow) — the step format the flow editor writes.
* [Crawler](Crawler) — the availability crawl and the booking links.
* [API Reference](API-Reference) — the chat API the widget talks to.
* [Architecture](Architecture) — the request pipeline and the middleware stack.
