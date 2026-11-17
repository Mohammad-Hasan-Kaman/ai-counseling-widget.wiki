# Crawler

`app/crawler.py` keeps the widget's availability data fresh. It reads the public team
pages of the center's website (the `TEAM_PAGE_URL` environment variable), extracts the
free appointment slots, and writes them into `data/appointments.db`.

The crawler is what makes the "نوبت آزاد در دسترس" reason in a counselor
recommendation true — and it is also the only part of the system that talks to an
external site.

---

## What it reads

| Source | Used for |
|---|---|
| `TEAM_PAGE_URL` (for example `https://center.example/team/`) | The list of counselors and their personal page URLs. |
| Each counselor's page | The appointment table and the free rows in it. |

The team page is parsed by selecting `h4 a` and keeping the links whose `href`
contains `team/`. The result is written to `data/mapping.json`:

```json
{
  "نام مشاور": "https://center.example/team/.../"
}
```

This file is the **name → booking URL** map. It is also what the widget uses to put a
"مشاهده نوبت‌ها و رزرو در سایت" link next to a recommendation — and the lookup there
is fuzzy, using the same `names_match()` as the matcher, with
`TEAM_PAGE_URL` as the fallback.

---

## The fetch layer

```python
FETCH_RETRIES = 2          # each URL is retried at most 2 times
RETRY_BACKOFF = 3          # seconds to wait between attempts
DIRECT_PROXIES = {"http": None, "https": None}   # bypass the system proxy
```

`fetch_page()` is deliberately two-staged:

1. **Attempt 1** — the default route, which uses the system proxy if one is
   configured.
2. **Attempt 2** — after a 3-second backoff, a **direct connection with the proxy
   bypassed**.

The comment in the source explains why: the system proxy (a VPN client on a local
port, for instance) is sometimes unstable, and a failed proxy should not take the
whole crawl down. The timeout is 15 seconds and the User-Agent is a normal browser
string.

---

## The two-stage parse

For each counselor's page the crawler looks at the page in **priority order**.

### Priority 1 — the appointments table

```python
table = soup.find("table", {"id": "report"}) or soup.find("table", class_="table")
```

A row is a free slot only when **all** of these hold:

* `row.get("data-status") == "free"`
* the row has at least 3 `<td>` cells
* the third cell contains an `<a>` whose `href` contains `schedules_edit`

That last condition is the important one — it means the row is a real, bookable
appointment rather than a heading or a placeholder.

From the row the crawler takes:

| Field | Source |
|---|---|
| `date` | the first cell's text |
| `time` | the first `<span>` in the second cell |
| `room` | the `<small>` in the second cell |
| `branch` | the `data-branch` attribute, **or** inferred from the room text |

**Branch inference** happens when `data-branch` is empty:

```python
if not branch and room_txt:
    if "ظفر" in room_txt or "زعفرانیه" in room_txt:
        branch = "zafar"
    elif "ایران" in room_txt:
        branch = "iran"
```

The branch values in the database are the **English** forms `zafar` and `iran`, and
the matching engine compares them against the Persian branch preference
(`ظفر` / `زعفرانیه` / `zafar` → `zafar`, `ایران` / `خیابان ایران` / `iran` → `iran`).

When free slots are found, the counselor's previous rows are deleted and the new ones
are inserted.

### Priority 2 — the status message

Only when **no free slots** were found in the table does the crawler fall back to
reading the page text. The phrases it looks for:

| Phrase found | `status` written |
|---|---|
| `هم اکنون نوبت آزاد ندارد` | `no_available` |
| `تماس تلفنی` or `صرفا با تماس` | `phone_only` |
| `لیست انتظار`, **or** a table exists with no free rows | `waiting` |
| none of the above | `no_table` |

The order matters, and the source explains why: phrases like "تماس تلفنی" and
"لیست انتظار" can also appear in a page's menu or footer, so **the table must be
checked first**. A page that has a table but no free rows means everything is booked —
that is `waiting`, not `no_available`.

---

## Failure handling

The crawler is designed to **never destroy good data because of a network problem**.

### A failed fetch

If the page cannot be fetched, the counselor's **previous rows are left untouched** —
the `DELETE` happens only after a successful parse. The error counter increments, and
the crawl continues.

### The consecutive-error breaker

```python
MAX_CONSECUTIVE_ERRORS = 5
```

After **5 consecutive connection failures** the crawl stops. The data already
collected stays in the database, and the run is recorded as failed:

```python
record_crawl_run(total, done, free_total, ok=False, error=last_error or "توقف به‌علت قطعی اتصال")
```

The counter resets to zero as soon as one page loads, so a single flaky page does not
abort the run.

### The run log

Every run — scheduled or manual — writes a row to `crawl_runs`:

| Column | Meaning |
|---|---|
| `total` | How many counselors were in the mapping. |
| `done` | How many were processed. |
| `free_slots` | How many free slots were found in total. |
| `ok` | `1` for a clean run, `0` for an aborted or errored one. |
| `error` | The last error, truncated to 500 characters. |

`get_last_crawl_info()` returns the most recent row, and the admin dashboard uses it
to decide whether to show the staleness warning. The threshold is
`CRAWL_STALE_AFTER_SECONDS`, 6 hours by default — the crawl interval is 2 hours, so
two missed runs are enough to trigger it.

---

## The schedule

The crawler runs on **APScheduler**, started in the application's `lifespan`:

```python
sched = AsyncIOScheduler()
if CRAWLER_ENABLED:
    sched.add_job(_crawl_job, "interval", hours=CRAWLER_INTERVAL_HOURS, id="crawl")
    _initial_crawl = asyncio.create_task(_crawl_job())
sched.add_job(_gc_job, "interval", minutes=60, id="gc_sessions")
```

* `CRAWLER_INTERVAL_HOURS` — **2 hours** between runs.
* `CRAWLER_DELAY_SECONDS` — **1 second** between counselors, so the crawl is polite.
* `CRAWLER_ENABLED` — the `CRAWLER_ENABLED` env var, `"1"` by default. Set it to `0`
  to disable scheduled crawling entirely (the manual button in the panel still works).
* A crawl also runs **once at startup**, as a background task — the application does
  not wait for it.
* The GC job runs **every 60 minutes**.

Both jobs run through `run_in_threadpool()`, because the crawler is blocking
synchronous code and must not stall the event loop.

---

## The manual run

The admin panel can trigger a crawl by hand and watch it live. The progress callback
is the interface:

```python
progress_cb(done, total, current_name, free_total)
```

It is called before each counselor, after each one, and at the end with
`"تکمیل شد"` — or with `"توقف به‌علت قطعی اتصال"` if the breaker fired. Every call is
wrapped in a `try/except`, so a broken callback cannot kill the crawl.

---

## What the crawler does not do

* **It does not book.** It only reads. Booking happens on the source site, through
  the link the widget gives the visitor.
* **It does not log in.** Every page it reads is public.
* **It does not clear the database on failure.** Stale-but-valid data is preferred
  over no data, and the panel is told the data is stale.
* **Availability is per tenant.** The `appointments` table carries a `tenant_id`, and
  a tenant's crawl covers its own center's pages, so one tenant's slots never leak into
  another tenant's recommendations.

---

## Related pages

* [Matching Engine](Matching-Engine) — how the free-slot count becomes bonus points.
* [Data & Storage](Data-and-Storage) — the `appointments` and `crawl_runs` tables.
* [Admin Panel](Admin-Panel) — the manual run and the staleness indicator.
* [Deployment](Deployment) — the environment variables that control the schedule.
