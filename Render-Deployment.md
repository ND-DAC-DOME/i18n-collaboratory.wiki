---
type: entity
up: "[[Review-API]]"
partOf: "[[UAOA-Translation-Review]]"
tags: [hosting, render]
---

# Render deployment

This is the **inherited** host for [Review API](Review-API), described in `render.yaml` and `README.md`. It is not the target host for this fork. See [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target).

## Service as written in this repo

`render.yaml` defines one web service:

- name `uaoa-i18n-review-api`
- runtime Python, plan `free`
- `PYTHON_VERSION` `3.12.8`
- build `pip install -r requirements.txt`
- start `python api/server.py --host 0.0.0.0 --port $PORT`
- health check `GET /api/health`
- `GITHUB_REPO` value `jhendri4/uaoa-i18n-review` (upstream, not `ND-DAC-DOME/i18n-collaboratory`)
- `GITHUB_BRANCH` `main`
- `GITHUB_TOKEN` marked `sync: false` (set in the dashboard, not in the file)

`config.js` points `apiBase` at `https://uaoa-i18n-review-api.onrender.com`. The README’s live table lists UI `https://jhendri4.github.io/uaoa-i18n-review/` and that same API. Those URLs and the Render dashboard id `srv-dbcfoomktt5c73faov7g` / workspace `tea-dbcfnp3l550s73908nvg` are upstream facts copied into this fork’s README. They were not re-checked against a live request in the 2026-11-11 ingest.

The README says free-tier Render sleeps when idle and the first request can take about 30–60 seconds. The client’s wake banner exists for that pause. Health JSON when GitHub storage is on looks like `{"ok":true,"storage":"github",...}`.

The README’s token guidance: a fine-grained PAT with Contents read and write on `jhendri4/uaoa-i18n-review` only, stored as `GITHUB_TOKEN`. Prefer that over a short-lived `gh` OAuth token. Every shared lock, approval, and translation save becomes a commit on the configured branch, including heartbeats.

## See also

- [Review API](Review-API)
- [Review UI](Review-UI)
- [Locale lease](Locale-Lease)
- [UAOA Translation Review](UAOA-Translation-Review)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [Readme — UAOA Translation Review](Readme-UAOA-Translation-Review)
