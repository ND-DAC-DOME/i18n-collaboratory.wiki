---
type: entity
up: "[[GitHub-Pages-Supabase-Target]]"
partOf: "[[UAOA-Translation-Review]]"
tags: [supabase, free-tier, github-actions]
---

# Keep-alive workflow

Free Supabase projects pause after about a week with too little database activity. A request to the project URL does **not** resume a paused project. Resume is the dashboard **Resume** button, or `POST /v1/projects/{ref}/restore` on the Management API with a personal access token (`projects:write`).

The Pages site must not hold that token. Edge Functions are paused with the project, so they cannot restore it either.

`.github/workflows/supabase-keepalive.yml` runs daily in this private repo:

1. Read project status with `SUPABASE_ACCESS_TOKEN`.
2. If paused (`INACTIVE`), call restore.
3. If active, run one PostgREST read with the anon key so the day counts as database activity.

Secrets: `SUPABASE_ACCESS_TOKEN`, `SUPABASE_PROJECT_REF`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`. Documented in `docs/DEPLOY.md`.

When the UI cannot reach Supabase, it says the database is starting and asks the reviewer to retry. It does not call restore from the browser.

## See also

- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [Review UI](Review-UI)
- [Ingest and credentials](Ingest-And-Credentials)
