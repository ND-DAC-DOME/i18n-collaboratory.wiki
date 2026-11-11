---
type: index
up: "[[Home_i18n-collaboratory]]"
---

# Log — i18n-collaboratory

Chronological record of wiki activity.

## [2026-11-11] create | Wiki initialized
- by: creinkin via cursor
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-11-11] ingest | UAOA Translation Review system
- by: creinkin via cursor
- Filed the static review UI, Python API, catalog leaf rule, sticky `enFp` approvals, and locale lease from this checkout
- Recorded measured catalog size: 1020 leaves per locale in `data/*.json`, and approval counts on `state/approvals` (Czech 686 approved, other review locales 1013)
- Recorded the decision to keep the layout and replace Render plus GitHub Contents with GitHub Pages and Supabase
- Noted `scripts/sync_catalogs.py` still uses the monorepo `parents[3]` path, and `render.yaml` still names `jhendri4/uaoa-i18n-review`

## [2026-11-11] update | Supabase Pages hub implementation
- by: creinkin via cursor
- Recorded schema (`supabase/migrations`), Edge Functions (`ingest`, `credentials`, `push`), and static UI Auth/RLS rewrite on branch `feature/supabase-pages-hub`
- Documented `initialApproval` first-push flag, browser zip download, admin push-to-repo, and daily keep-alive / restore workflow
- Marked Render as legacy; production ops live in `docs/DEPLOY.md`

## [2026-11-11] update | Live hub bootstrap
- by: creinkin via cursor
- Filed [Hub bootstrap](Hub-Bootstrap): EU project `i18n_collab` / `oonwmasekprdsepfyupq`, Pages on `feature/supabase-pages-hub`, `hub_admins` for `creinkin`, and `GRANT USAGE` on schema `app`
- Recorded that `CREDENTIALS_ENCRYPTION_KEY` and the four keep-alive Action secrets are set; values stay out of the wiki
- Recorded the least-privilege PAT: scoped, Project Settings Read-write only (`projects:write` / `project_admin_write`), because restore has no narrower checkbox
- Noted the keepalive run and live Pages response were not observed from this session, and custom SMTP for magic link was not confirmed
