---
type: entity
up: "[[UAOA-Translation-Review]]"
partOf: "[[UAOA-Translation-Review]]"
dependsOn: "[[Review-API]]"
tags: [frontend, static]
---

# Review UI

Vanilla static client: `index.html`, `config.js`, `markup.js`, `app.js`, `styles.css`. No bundler, framework, or package.json. `app.js` is one IIFE that calls `boot()` at the bottom.

`config.js` assigns `window.UAOA_I18N_REVIEW` (callers may pre-set that object; `Object.assign` keeps prior keys and fills defaults). Current defaults: `apiBase` `https://uaoa-i18n-review-api.onrender.com`, locales Spanish/Czech/Slovenian/Swedish/French, `leaseMinutes: 15`, `pageSizeHint: 50`. `pageSizeHint` is unused by `app.js` in this checkout. Script tags in `index.html` use `?v=36`; bump that query when `config.js`, `markup.js`, or `app.js` change so browsers drop a cached copy. The title in the page is still “UAOA Translation Review”.

## Layout

Header: locale `<select>`, reviewer pill, lock pill, **Start Review**, **Release**. Sticky wake banner for a slow API. Sidebar module list plus a note that styling is preserved and placeholders such as `{n}` must stay. Main column: status banner, stats, search, rows. Name modal on first load. Toast for short results.

`styles.css` tokens on `:root`: navy `#1C3564`, teal `#21B7CB`, ink `#091324`. Font stack starts at “Cerebri Sans Pro”. Layout grid is `220px` sidebar plus main, max width `1280px`. Sidebar stacks at `860px`; a row stacks at `900px`.

## Client state

`sessionStorage`: `uaoa.reviewer` (name) and `uaoa.sessionId` (generated `s-` + random + timestamp). Locale is the `locale` query param, defaulting to the first configured locale.

Module order in `app.js`: `common`, `course`, `welcome`, `survey`, `m1`–`m5`, `summary`, `embeds`, `player`. Widget id is the first two dotted segments, except `player.*` which uses the first three. URL-only English leaves (key ending in `.url`, `.href`, or `.image`, or plain text that is only an `http(s)` URL) are omitted from the review list. Sidebar counts use non-stale approvals only.

Approvals are optimistic. Clicks queue for `2500` ms (`APPROVE_FLUSH_MS`), then `POST /api/approve-batch`. If that route is missing, the client falls back to sequential `POST /api/approve` and remembers `approveBatchSupported`. A failed row shows “Did not save … Press Approve to retry.” Switching locale flushes first and blocks the switch when any row failed. `pagehide` / `beforeunload` beacons queued approvals and, only if none are in flight, `POST /api/lock/release`.

Heartbeat interval is `120000` ms. Wake probe: banner after `2500` ms, health timeout `55000` ms, up to `6` attempts, `2000` ms apart. Ordinary `api()` calls retry twice (three tries) on network errors, abort, or HTTP ≥ 500, with a `45000` ms timeout. A `Bypass-Tunnel-Reminder` header is added only when `apiBase` host ends in `.loca.lt`.

Editing uses [markup preservation](Markup-Preservation). Writes require the [locale lease](Locale-Lease) held by this `sessionId`.

## See also

- [UAOA Translation Review](UAOA-Translation-Review)
- [Review API](Review-API)
- [Markup preservation](Markup-Preservation)
- [Locale lease](Locale-Lease)
- [Sticky approvals](Sticky-Approvals)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
