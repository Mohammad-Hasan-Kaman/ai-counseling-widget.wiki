# Embedding & Integration

Adding the widget to a site is **one `<script>` tag**. There is no SDK, no build step,
no framework requirement — the loader is a self-contained file that creates its own
DOM.

---

## The embed snippet

```html
<script
  src="https://WIDGET_HOST/static/widget.js"
  data-origin="https://WIDGET_HOST"
  data-key="nk_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  async
></script>
```

| Attribute | Required | Meaning |
|---|---|---|
| `src` | yes | The loader URL. The host part is also the default origin. |
| `data-origin` | no | The widget host. If omitted, it is derived from `src` by stripping `/static/widget.js…`. |
| `data-key` | yes | The tenant's API key. Sent to the server on every request. |
| `data-brand` | no | The bubble's label and `aria-label`. Defaults to `گفتگو با ما`. |

`data-key` is the tenant's key — `nk_` followed by 32 hex characters. In this wiki every
example shows `[REDACTED]`, because a real key is a credential.

**`data-origin` must be the widget host itself.** The loader compares incoming
`postMessage` events against it and ignores anything from another origin.

---

## What the loader does

`static/widget.js` is a single IIFE — about 6.8 KB, no dependencies, no imports.

### 1. Resolve the origin and the key

```js
var origin = (script && script.getAttribute("data-origin")) || script.src.replace(/\/static\/widget\.js.*$/, "");
if (!origin || origin.indexOf("http") !== 0) origin = "";
var apiKey = (script && script.getAttribute("data-key")) || "";
```

If the resolved origin does not start with `http`, it is emptied — the loader refuses
to build a relative or `javascript:` URL.

The script tag is found with `document.currentScript`, falling back to the last
`<script>` on the page — which is why `async` is safe.

### 2. Inject the CSS

The styles are a plain string array joined with `\n` and appended to `document.head`.
No external stylesheet, no CSS file to host.

The important rules:

| Rule | Value |
|---|---|
| Root position | `fixed`, `bottom: 20px`, `left: 20px` |
| Root z-index | `2147483000` |
| Bubble | `88 × 88` px, `border-radius: 50%`, background `#2E5E4E` |
| Bubble hover | `scale(1.07)` |
| Frame | `380 × 580` px, `bottom: 92px`, `left: 20px`, radius `16px` |
| Frame z-index | `2147483001` |
| Font | `Vazirmatn, Tahoma, sans-serif` |

The frame's height is `max-height: calc(100vh - 120px)`, so it never runs off the top
of a short window.

### 3. Create the bubble and the iframe

```js
bubble.innerHTML = '<span class="cw-ai-wrap" aria-hidden="true">' +
  '<span class="cw-ai-badge">دستیار</span>' +
  '<span class="cw-ai-badge">انتخاب</span>' +
  '<span class="cw-ai-badge">مشاور</span></span>';

frame.src = origin + "/widget?key=" + encodeURIComponent(apiKey);
frame.title = "چت سامانه پذیرش";
frame.allow = "clipboard-write";
```

The bubble shows three stacked words — **دستیار / انتخاب / مشاور** — as a visual hint
for what the assistant does. The whole bubble is one `<button>` with an `aria-label` and
a `title`, so it is reachable by keyboard and announced by a screen reader.

The iframe points at `/widget?key=…` on the widget host. The key is
`encodeURIComponent`-escaped.

### 4. Mobile behaviour

Below **480px** the frame goes full-screen:

```css
@media (max-width:480px){
  #counseling-widget-frame.open{position:fixed;inset:0;width:100vw;height:100dvh;max-height:none;border-radius:0;bottom:0;left:0;}
  #counseling-widget-root.open{display:none;}
}
```

`100dvh` is the **dynamic** viewport height — the real visible height — so when the
on-screen keyboard opens, the frame shrinks and the input stays above the keyboard
instead of being hidden behind it. The root is hidden while the frame is open, so
there is no bubble floating over the full-screen chat.

### 5. Open state persistence

```js
try { localStorage.setItem(OPEN_KEY, open ? "1" : "0"); } catch (e) {}
```

The key is `counseling_widget_open`. The stored state is honoured **only when the
page load is a reload** (the navigation type reported by
`performance.getEntriesByType("navigation")` is `"reload"`): a reloaded page reopens
the widget if it was open, while a fresh navigation always starts closed. Every
`localStorage` call is wrapped in `try/catch` — a browser with storage disabled must
not break the widget.

---

## Closing the widget

The chat inside the iframe cannot reach `window.parent` freely, so it uses
`postMessage`. The loader listens on `window`:

```js
window.addEventListener("message", function (e) {
  if (e.origin !== origin) return;
  if (e.data === "counseling-widget-close") toggle(false);
  if (e.data === "counseling-widget-ensure-visible") { ... }
});
```

Two messages are defined:

| Message | Effect |
|---|---|
| `counseling-widget-close` | Closes the frame and restores the page. |
| `counseling-widget-ensure-visible` | Fixes the scroll position after the mobile keyboard zooms the page. |

**The origin check is the security boundary.** A message from any other origin is
ignored outright.

When the widget closes on a narrow screen (`window.innerWidth <= 480`), it restores
the page scroll:

```js
if (window.innerWidth <= 480) {
  try { window.scrollTo(0, 0); } catch (e) {}
  try { window.parent.scrollTo(0, 0); } catch (e) {}
}
```

---

## The widget page itself

`/widget?key=…` is served by `app/main.py`:

```python
@app.get("/widget", response_class=HTMLResponse)
async def widget_page(key: str = ""):
    tenant_name = "سامانه پذیرش"
    if key:
        t = _tenants.get_tenant_by_key(key)
        if t:
            tenant_name = t["name"]
    html = (BASE_DIR / "static" / "widget.html").read_text(encoding="utf-8")
    html = html.replace("__TENANT_NAME__", _escape(tenant_name))
    return HTMLResponse(html)
```

The centre's name comes from the API key, so the header reads
`🌸 سامانه هوشمند پذیرش {tenant_name}` — never a hard-coded centre name. The name is
HTML-escaped before it is substituted.

`static/widget.html` is a small RTL document:

```html
<html lang="fa" dir="rtl">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<link rel="stylesheet" href="/static/widget.css?v=6">
<script src="/static/widget-app.js?v=6"></script>
```

`user-scalable=no` keeps the layout stable while the on-screen keyboard appears.

### The `X-Frame-Options` exception

The security middleware sets `X-Frame-Options: SAMEORIGIN` on every route **except
`/widget`**:

```python
if request.url.path != "/widget":
    resp.headers["X-Frame-Options"] = "SAMEORIGIN"
```

Without that exception the widget could not be embedded in a customer site at all.
There is **no `Content-Security-Policy` header** in the code — the frame-embedding
control is `X-Frame-Options` alone.

---

## CORS and domain restriction

Two independent mechanisms decide whether a site may talk to the widget.

### CORS

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=CORS_ORIGINS,
    allow_methods=["GET", "POST"],
    allow_headers=["Content-Type"],
    allow_credentials=True,
)
```

`CORS_ORIGINS` is a comma-separated environment variable, defaulting to
`http://localhost:8000`. The hosting domain must be in it.

### Allowed domains

Each tenant has an `allowed_domains` list, set by the super admin. It is enforced
**server-side** on every API call, not just in the browser:

```python
def _host_allowed(host: str, domains: list[str]) -> bool:
    host = host.strip().lower().rstrip(".")
    for d in domains:
        d = d.strip().lower().rstrip(".")
        if not d:
            continue
        if host == d or host.endswith("." + d):
            return True
    return False
```

The host is taken from the `Origin` header, falling back to `Referer`. The match is an
**exact host match or a subdomain** — `client.com` matches `client.com` and
`www.client.com`, but **not** `notclient.com` or `client.com.evil.net`. This is
deliberately not a substring check, and the docstring says so.

If the tenant has no allowed domains configured, the check is skipped entirely. If it
fails, the API returns **403** with `دامنه مجاز نیست.`

---

## The demo page

Every tenant gets a shareable demo at `/demo/{api_key}`:

```python
@app.get("/demo/{demo_key}", response_class=HTMLResponse)
async def demo_page(demo_key: str):
    t = _tenants.get_tenant_by_key(demo_key)
    if not t:
        return HTMLResponse("...❌ دموی موردنظر یافت نشد ...", status_code=404)
    html = (BASE_DIR / "static" / "demo.html").read_text(encoding="utf-8")
    html = html.replace("__API_KEY__", demo_key)
    html = html.replace("__DEMO_NAME__", _escape(t["name"]))
```

The demo loads the **same** widget with the tenant's key, so the conversation is
recorded under that tenant exactly like a real one. An unknown key returns **404** with
a Persian message.

The demo page says explicitly that the conversations are saved in the panel and that
nobody will be called — which is why it is safe to hand a client.

---

## Static file caching

```python
class NoCacheStatic(StaticFiles):
    def file_response(self, *args, **kwargs):
        resp = super().file_response(*args, **kwargs)
        resp.headers["Cache-Control"] = "no-cache, max-age=300"
        return resp
```

Static assets are served with `no-cache, max-age=300` — a change to the widget
reaches the client's site within five minutes, without a cache-busting dance. The
widget's own HTML and JS additionally carry a `?v=6` query string.

---

## Checklist for a new tenant

1. The super admin creates the tenant in the panel — a slug and an API key are
   generated automatically.
2. The tenant's **allowed domains** are set to the host(s) that will embed the
   widget.
3. The host is added to `CORS_ORIGINS` on the server.
4. The embed snippet is pasted into the client's site.
5. The `/demo/{api_key}` link is shared with the client for a first look.

---

## Related pages

* [API Reference](API-Reference) — the endpoints the loader calls.
* [Architecture](Architecture) — the layers behind the embed.
* [Admin Panel](Admin-Panel) — where the key and the embed code are shown.
* [Deployment](Deployment) — `CORS_ORIGINS` and the other environment variables.
