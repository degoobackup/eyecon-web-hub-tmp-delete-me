# Eyecon Web Hub

Internal landing page linking to Eyecon's docs, dashboards, and tools.
Single self-contained `index.html` — no build step, no dependencies.

## Edit the links

Open `index.html` and edit the `LINKS` object near the bottom of the file
(inside the `<script>` tag). Each entry:

```js
{ name: "Amplitude", url: "https://...", desc: "Product analytics", icon: "📊" }
```

Add/remove sections by editing the object keys. Save and refresh — no build needed.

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
