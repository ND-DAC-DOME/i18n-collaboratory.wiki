---
type: entity
up: "[[GitHub-Pages-Supabase-Target]]"
partOf: "[[UAOA-Translation-Review]]"
tags: [supabase, free-tier, github-actions]
---

# Keep-alive workflow

Free Supabase projects pause after about a week with too little database activity. A request to the project URL does **not** resume a paused project. Resume is the dashboard **Resume** button, or `POST /v1/projects/{ref}/restore` on the Management API with a personal access token (`projects:write`).

The Pages site must not hold that token. Edge Functions are paused with the project, so they cannot restore it either.

`.github/workflows/supabase-keepalive.yml` runs in this private repo on `workflow_dispatch` and on cron `17 13 * * *` (13:17 UTC daily):

1. `GET /v1/projects/{ref}` with `SUPABASE_ACCESS_TOKEN` and print `status`.
2. If status is `INACTIVE` or `GOING_DOWN`, `POST /v1/projects/{ref}/restore` and exit 0 (no ping on that run).
3. If active, `GET {SUPABASE_URL}/rest/v1/projects?select=id&limit=1` with the anon key as `apikey` and `Authorization: Bearer`. Any HTTP status other than `000` counts; `401` from RLS is still a database round-trip.

Action secrets: `SUPABASE_ACCESS_TOKEN`, `SUPABASE_PROJECT_REF`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`. Live values and the least-privilege PAT (scoped, **Project Settings → Read-write** only) are on [Hub bootstrap](Hub-Bootstrap). Also documented in `docs/DEPLOY.md`.

When the UI cannot reach Supabase, it says the database is starting and asks the reviewer to retry. It does not call restore from the browser.

## See also

- [Hub bootstrap](Hub-Bootstrap)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [Review UI](Review-UI)
- [Ingest and credentials](Ingest-And-Credentials)
