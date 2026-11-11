---
type: entity
up: "[[UAOA-Translation-Review]]"
partOf: "[[UAOA-Translation-Review]]"
tags: [api, python]
---

# Review API

`api/server.py` is a `ThreadingHTTPServer` (stdlib) that serves the static tree from the repo root and the JSON API. Default bind `127.0.0.1:8787`. Render starts `python api/server.py --host 0.0.0.0 --port $PORT`. Dependency in `requirements.txt`: `certifi>=2024.0.0`, used as the TLS CA bundle for GitHub calls.

Storage mode: if both `GITHUB_TOKEN` (or `GH_TOKEN`) and `GITHUB_REPO` are set, writes go through the GitHub Contents API (`Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`, user agent `uaoa-i18n-review`). Otherwise the process reads and writes `data/` and `state/` on disk. `GITHUB_BRANCH` defaults to `main`. The token never goes to the browser. There is no other authentication: CORS is `Access-Control-Allow-Origin: *`, and the lease `sessionId` is the only write gate.

## Routes

| Method | Path | Role |
|---|---|---|
| GET | `/api/health` | `{ok, storage: github\|filesystem, repo}` |
| GET | `/api/catalog/{locale}` | Locale JSON. `en` plus the five review locales. Any other code raises `ValueError`, and `do_GET` returns HTTP 500 for that (mutating routes map `ValueError` to 400). |
| GET | `/api/approvals/{locale}` | Approvals after reconcile |
| GET | `/api/lock/{locale}` | Live lock or null |
| POST | `/api/lock/claim` | Acquire or report the current holder; also returns approvals |
| POST | `/api/lock/heartbeat` | Extend `until` if this session holds it |
| POST | `/api/lock/release` | Clear lock if this session holds it |
| POST | `/api/approve` | One key; body `locale`, `key`, `name`, `sessionId` |
| POST | `/api/approve-batch` | Many keys; unknown keys return in `errors` and do not roll back known keys |
| POST | `/api/unapprove` | Delete one approval key |
| PUT | `/api/translation` | `set_by_path` on the locale catalog, then delete that key’s approval |

Review locale set hardcoded in the server: `es`, `cs`, `sl`, `sv`, `fr`. English can be read, not saved. Commit messages look like `i18n-review: {name} claimed {locale}`, `heartbeat {locale}`, `approve {locale} {key}`, `approve {locale} N strings`, `unlock {locale} {key}`, `{name} updated {locale} {key}`.

Approval writes take a per-locale thread lock, use the cached blob SHA, and on GitHub HTTP 409 invalidate the cache and retry once. Catalog and lock writes GET the SHA immediately before PUT. A missing GitHub file falls back to the copy shipped in `data/` for catalog reads.

## See also

- [UAOA Translation Review](UAOA-Translation-Review)
- [Review UI](Review-UI)
- [Locale lease](Locale-Lease)
- [Sticky approvals](Sticky-Approvals)
- [Catalog shape](Catalog-Shape)
- [Render deployment](Render-Deployment)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
