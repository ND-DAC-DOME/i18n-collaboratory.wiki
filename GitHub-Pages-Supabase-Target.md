---
type: decision
up: "[[UAOA-Translation-Review]]"
decided_at: 2026-11-11
dependsOn: "[[Review-UI]]"
tags: [architecture, supabase, github-pages]
---

# GitHub Pages and Supabase target

## Question

How should this fork host UAOA Translation Review after leaving the upstream Render service?

## Options considered

**Keep the static UI and the Python API on Render, with GitHub Contents as the database.** Matches the code today. Shared state is a git commit per save and per heartbeat. Free-tier sleep adds a 30–60 second wake, which the client special-cases. The token lives only on the server. `render.yaml` and `config.js` still name the upstream repo and API, not this fork.

**GitHub Pages for the static client and Supabase for shared state.** The UI is already a static site (`index.html` plus three scripts and one stylesheet) whose only server need is the JSON API. Pages can host that tree. Supabase replaces the Contents API as the place locks, approvals, and catalog writes live, so the browser never holds a GitHub token and heartbeats are row updates rather than commits.

## Decision

Reuse the review concepts and the current layout. Serve the client on GitHub Pages. Replace the Render process with a Supabase backend. Do not treat Render, `render.yaml`, or the upstream `apiBase` as the destination for this fork.

Behaviors to keep while the backend changes:

- English left, translation right; module sidebar; widget groups; search; `?locale=`.
- Name gate with no account, unless a later decision replaces it. Supabase Auth was not chosen here.
- One live [locale lease](Locale-Lease) per language, session-scoped, 15 minute default, clamp 5–180, heartbeat while the tab is open, release back to read-only.
- [Sticky approvals](Sticky-Approvals): `enFp` is SHA-256 of the English text; unchanged English keeps the stamp; changed English is stale until re-approve; save clears that key.
- [Markup preservation](Markup-Preservation): edit segments, reapply the English template, do not let reviewers rewrite tags or link targets.
- Hide URL-only leaves from the review list.
- Optimistic approve queue with a visible failure on the row.

What changes: persistence. Today `data/*.json`, `state/approvals/*.json`, and `state/locks/*.json` are the schema, and GitHub mode commits those files. Supabase should store the same fields (catalog text, approval entry, lease record). It should not mirror commit-per-heartbeat. The wake banner and Render cold-start copy become obsolete once the API is not a sleeping free-tier web service. `scripts/sync_catalogs.py` still assumes the monorepo path `parents[3]/source/i18n` and must be re-homed or replaced before catalog import.

## Rejected alternatives

Continuing Render plus the GitHub Contents API as this fork’s shared backend. It works for the upstream repo, and it forces a git commit for every heartbeat, puts deploy config on the wrong GitHub repo (`jhendri4/uaoa-i18n-review`), and depends on a free-tier process that sleeps.

## Revisit triggers

- A requirement that every translation save remain a git commit on the catalog files.
- A decision to require real accounts (Supabase Auth) instead of the typed name plus `sessionId`.
- Row-level security or anon-key exposure that cannot enforce “only the lease holder may write” without a server function.
- Catalog size or HTML fields that do not fit the chosen table shape (1020 leaves per locale in this checkout).

## See also

- [UAOA Translation Review](UAOA-Translation-Review)
- [Review UI](Review-UI)
- [Review API](Review-API)
- [Render deployment](Render-Deployment)
- [Locale lease](Locale-Lease)
- [Sticky approvals](Sticky-Approvals)
- [Catalog shape](Catalog-Shape)
- [Markup preservation](Markup-Preservation)
- [Readme — UAOA Translation Review](Readme-UAOA-Translation-Review)
