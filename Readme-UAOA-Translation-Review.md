---
type: source-summary
up: "[[UAOA-Translation-Review]]"
source: "README.md"
supports: "[[Sticky-Approvals]]"
tags: [readme]
---

# Readme — UAOA Translation Review

`README.md` at the repo root is the operator’s description of the public translation review UI and of how the upstream project deploys it. This page records claims from that file as of the 2026-11-11 read. Several deploy facts name `jhendri4/uaoa-i18n-review`, which is the upstream repo, not this fork.

## Contribution

The README defines the review interaction, the approval JSON shapes, the Pages-plus-Render split, and the catalog sync workflow from the e-learning monorepo.

## Claims that bear on this project

- English is read-only on the left; the translation is on the right. Approve stamps by and at. Edit opens a textarea. Unapprove clears the stamp.
- Strings are grouped by module then widget. A filter box searches. Locale comes from a dropdown or `?locale=es`.
- Name gate on load, no account.
- Locale checkout lease: one active editor per language. Start reviewing claims it. A heartbeat renews it while the tab is open. Release returns to view-only. Stale leases expire after `leaseMinutes`.
- Sticky approvals fingerprint English at approve time (`enFp`). Re-sync does not clear approvals when English is unchanged. If English changes, the UI shows “Source updated — re-approve”. Saving a translation clears that key’s approval. Cancel without save restores the stamp. Sidebar progress counts only non-stale approvals.
- Live table in the README: UI `https://jhendri4.github.io/uaoa-i18n-review/`, API `https://uaoa-i18n-review-api.onrender.com`. The GitHub token stays on the server. `config.js` sets `apiBase`.
- Local run documented as `cd tools/i18n-review` (or the clone), `python3 scripts/sync_catalogs.py`, then `python3 api/server.py` at `http://127.0.0.1:8787/`. Filesystem mode writes `data/` and `state/`.
- Render service name `uaoa-i18n-review-api`, dashboard `https://dashboard.render.com/web/srv-dbcfoomktt5c73faov7g`, workspace `tea-dbcfnp3l550s73908nvg`. Auto-deploy on push to `main` of the standalone upstream repo. Health `GET /api/health` returns `{"ok":true,"storage":"github",...}`. Free tier sleep: first request about 30–60 seconds; the UI probes health, shows a hibernation banner, retries for a few minutes.
- Token: fine-grained PAT, Contents read and write, repo `jhendri4/uaoa-i18n-review` only.
- Bump `?v=` on script tags in `index.html` when `config.js` or `app.js` change.
- `sync_catalogs.py` copies catalogs from the monorepo and reconciles approvals (backfill `enFp`, mark English changes stale, drop removed keys). Reviewed locale files can be copied back into `source/i18n/`.

The approval JSON examples in the README match the shapes on [Sticky approvals](Sticky-Approvals). The example timestamps are `2026-10-21T20:00:00Z` and `2026-10-21T21:00:00Z`.

## Where this intersects the fork

The interaction and approval rules are the behavior to keep. The Render URLs, PAT scope, and monorepo sync path are upstream operating instructions. This fork’s direction replaces the Render half; see [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target). The sync script’s `parents[3]` path does not match this repo’s layout; see [Catalog shape](Catalog-Shape).

## Quotes

> Public review UI for approving / editing course translations.

> The Pages site is static (`config.js` → `apiBase`). Shared locks/saves go through the Render API; the GitHub token stays on the server.

> Free-tier services sleep when idle; the first request after sleep can take ~30–60s.

## Source

[README.md](../README.md) in the host repo (the wiki checkout’s parent is the project). Path on disk: `README.md` at the root of `ND-DAC-DOME/i18n-collaboratory`.

## See also

- [UAOA Translation Review](UAOA-Translation-Review)
- [Sticky approvals](Sticky-Approvals)
- [Render deployment](Render-Deployment)
- [Catalog shape](Catalog-Shape)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
