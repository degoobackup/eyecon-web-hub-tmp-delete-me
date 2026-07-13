# Eyecon Web Hub

Internal landing page linking to Eyecon's docs, dashboards, and tools.
Single self-contained `index.html` — no build step, no dependencies.
Links are managed in a shared **Google Sheet**, so anyone on the team can add
or edit them without touching code.

## How links are organized

**One spreadsheet, one tab per section.**

- The **tab name** is the section title shown on the page.
- Each tab has a header row: `name | url | desc | icon` (icon is any emoji, optional).
- **Add a link** → add a row in that tab.
- **Add a section** → add a new tab.
- Each section on the page has an **✎ Edit** button that opens that exact tab
  in Google Sheets. The page auto-refreshes its data on reload.

Example — a tab named `Dashboards`:

| name | url | desc | icon |
| ---- | --- | ---- | ---- |
| Amplitude | https://analytics.eu.amplitude.com | Product analytics | 📊 |
| Metabase  | https://metabase…                  | BI dashboards     | 📈 |

## One-time setup

1. **Share the Sheet**: *Share → General access → Anyone with the link → Viewer.*
   Give **Editor** access to teammates who should manage links.
2. **Create a Google Sheets API key**:
   - In Google Cloud Console, enable the **Google Sheets API**.
   - **Credentials → Create credentials → API key**.
   - Restrict it: **API restrictions → Google Sheets API**, and
     **Application restrictions → HTTP referrers →** your Pages/host domain.
3. In `index.html`, fill in the two constants near the top of the `<script>`:
   - `SPREADSHEET_ID` — the long id from the sheet URL
     (`/spreadsheets/d/`**`<THIS>`**`/edit`).
   - `API_KEY` — the key from step 2.
4. Commit. Done.

> Leaving either constant empty shows built-in sample data (preview mode).
> The page HTML-escapes all sheet content, so odd characters won't break it.

### Why an API key (and not "Publish to web")?

The API key lets the page **discover every tab automatically** and get each
tab's id — that's what powers the per-section **Edit** button and makes new
tabs appear as new sections with zero code changes. A browser API key is safe
to ship when restricted to the Sheets API + your domain; it only grants
**read** access to a sheet you've already shared as link-viewable.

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
