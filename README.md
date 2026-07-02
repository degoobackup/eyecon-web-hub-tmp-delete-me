# Eyecon Web Hub

Internal landing page linking to Eyecon's docs, dashboards, and tools.
Single self-contained `index.html` — no build step, no dependencies.
Links are managed in a shared **Google Sheet**, so anyone on the team can add
or edit them without touching code.

## Edit the links (no code needed)

The page reads its links live from a published Google Sheet. To add/change a
link, just edit the sheet — the page picks it up on the next refresh.

### One-time setup

1. Create a Google Sheet with this **header row** (exact names, lowercase):

   | section | name | url | desc | icon |
   | ------- | ---- | --- | ---- | ---- |

   Then add one row per link, e.g.:

   | Dashboards | Amplitude | https://analytics.eu.amplitude.com | Product analytics | 📊 |

   - **section** — group heading the card appears under (repeat it across rows).
   - **icon** — any emoji (optional; defaults to 🔗).
   - **url / desc** — the link target and one-line description.

2. **File → Share → Publish to web** → select the sheet →
   choose **Comma-separated values (.csv)** → **Publish**. Copy the URL.

3. Open `index.html`, find `SHEET_CSV_URL` near the top of the `<script>` block,
   and paste the URL between the quotes. Commit — done.

4. Share **edit** access to the Sheet with whoever should manage links.

> Leaving `SHEET_CSV_URL` empty shows built-in sample data (preview mode).
> The page HTML-escapes all sheet content, so odd characters won't break it.

## Preview locally

Just double-click `index.html`, or serve it:

```bash
python -m http.server 8000    # then open http://localhost:8000
```

## Publish with GitHub Pages

1. Create a **public** GitHub repo (e.g. `eyecon-web-hub`) and push this folder.
2. Repo → **Settings → Pages**.
3. Source: **Deploy from a branch** → branch `main`, folder `/ (root)` → **Save**.
4. Wait ~1 min. Your page is live at:
   `https://<org-or-user>.github.io/eyecon-web-hub/`

> The page includes `<meta name="robots" content="noindex, nofollow">` so search
> engines won't index it. It is still publicly reachable by URL — do not put
> secrets on it. For true access control, host behind SSO instead of Pages.

### Optional: custom subdomain

Point e.g. `tools.eyecon-app.com` at Pages by adding a `CNAME` file containing
the domain and creating a DNS `CNAME` record to `<org>.github.io`.
