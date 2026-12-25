# BRXSolutions — Booking &amp; Ops Console

A white-label booking, payments and operations console for rental and hire businesses. Configure it in the app, point it at your own backend, and brand it per client — no code changes required.

Built by **Brix Lucero Catausan**, Automation &amp; Integrations Engineer.

---

## What it does

- Bookings overview with live status, balances and who still owes
- Instant quote calculator with extras and promo codes
- Automation activity feed
- White-label **Settings** panel — product name, accent colour, API base URL and account ID, saved in-app
- Light and dark themes
- Pure front end: a single `index.html`, no build step, no dependencies

Out of the box it runs on demo data so you can show it immediately. Point the **API base URL** in Settings at your own n8n backend to make it live.

## Quick start

1. Open `index.html` in any browser, or host it (see below).
2. Click **Settings** and set your product name, colour, and API base URL.
3. That's it — no files to edit.

## Host it free on GitHub Pages

1. Put these files in a public repo.
2. Repo **Settings → Pages → Deploy from branch → main → /root**.
3. Your console is live at `https://<your-username>.github.io/<repo>/`.

## Connect your own backend (n8n)

The data layer lives in one place in `index.html` (the `BOOKINGS`, `VANS`, `FEED` arrays, clearly marked). To go live, replace those with `fetch(cfg.api + '/your-endpoint')` calls to your own n8n webhooks.

You do **not** need a paid n8n plan. n8n is free to self-host:

- **Local** — run it on your own machine for building and demos (`npx n8n`, or Docker).
- **Oracle Cloud Free Tier** — an always-free VM that can run n8n 24/7.

Put your exported n8n workflow JSON in `/workflows` and import it into your own n8n instance.

## Configuration

Settings are stored in the browser per visitor. For a fixed deployment you can also ship a `config.json` (see `config.example.json`) and load it on startup.

| Setting | What it is |
|---|---|
| Product name | Brand shown in the header, footer and tab |
| Accent colour | Primary colour across the UI |
| API base URL | Your n8n webhook base. Blank = demo mode |
| Location / account ID | Optional CRM / account identifier |

## License &amp; ownership

© Brix Lucero Catausan. This is an independent product built from the author's own work. It contains no third-party customer data, credentials or branding.
