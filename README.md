# Lendwise — lendwise.usebuildflow.io

A private loan book built on BuildFlow: React on GitHub Pages, a Cloudflare Worker, Google Apps Script and a Google Sheet.

## Files
| File | Goes to |
|---|---|
| index.html, manifest.json, sw.js, icon-192.png, icon-512.png, buildflow-logo.png, CNAME | GitHub repo `lendwise` (Pages) |
| apps-script.gs | script.google.com (standalone project) |
| worker.js | Cloudflare Workers |

## Deploy (about 15 min)

1. **Google Sheet.** Create a blank Sheet called `Lendwise` and copy its ID from the URL.
2. **Apps Script.** script.google.com → New project → paste `apps-script.gs`.
   - Set `SHEET_ID`. Optionally change `START_PIN` (default `2026`).
   - Run `setup` once and approve permissions. This creates the `Loans` and `Payments` tabs and saves the PIN in Script Properties.
   - Deploy → New deployment → Web app → Execute as **Me**, Who has access **Anyone** → copy the `/exec` URL.
3. **Cloudflare Worker.** Create a Worker named `lendwise`, paste `worker.js`, set `APPS_SCRIPT_URL` to the `/exec` URL, then Deploy.
   - If the Worker URL isn't `https://lendwise.weblinallc.workers.dev/`, update `CONFIG.apiUrl` at the top of `index.html`.
4. **GitHub Pages.** Create a repo `lendwise`, upload all the frontend files (keep `CNAME`), then Settings → Pages → Deploy from branch `main` / root.
5. **DNS.** The `*.usebuildflow.io` wildcard already points at GitHub Pages, so the subdomain should resolve. If it doesn't, add a CNAME `lendwise` → `<github-user>.github.io` in Cloudflare (DNS only, grey cloud). In Pages settings, tick **Enforce HTTPS** once the certificate is issued.
6. Open https://lendwise.usebuildflow.io, enter the PIN, then change it under **Tools → Change PIN**.

## Notes
- The PIN is checked only in Apps Script and is never stored in the HTML. The app keeps it for the current browser tab only. **Tools → Lock app** signs you out.
- The Worker only accepts requests from lendwise.usebuildflow.io (and localhost for testing).
- When you redeploy Apps Script after code changes, use **Manage deployments → Edit → New version** so the `/exec` URL stays the same.
- Sheet tabs: `Loans` (one row per loan) and `Payments` (one row per payment, linked by `loanId`). Rates are stored as annual %. `rateUnit` only remembers how you typed the rate.
