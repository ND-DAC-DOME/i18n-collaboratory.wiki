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

## [2026-11-11] update | Project create RLS
- by: creinkin via cursor
- Creating a project as a hub admin failed with `new row violates row-level security policy for table "projects"` because `INSERT ... RETURNING` also applies the SELECT policy, and `member_project_ids()` does not see the new row
- Replaced `projects_select` so a hub admin is allowed by `is_hub_admin()` directly (`20261111201500_projects_select_hub_admin.sql`), and applied it on `oonwmasekprdsepfyupq`

## [2026-11-11] update | Admin locale upload
- by: creinkin via cursor
- Extracted `_shared/applyCatalog.ts`; `ingest` and new JWT `import-catalog` both apply catalogs
- Admin UI accepts a locales folder or zip and posts trees without the push secret; content SHA-256 is the version hash
- Documented on [Ingest and credentials](Ingest-And-Credentials) and [Review UI](Review-UI); locale lease still required for writes until the next step

## [2026-11-11] update | Locale lease retired
- by: creinkin via cursor
- `approve_translation_keys`, `save_translation`, and `unapprove_translation_key` no longer call `require_lease_holder`; only `app.can_review`
- Removed Start Review / Release / lock pill from the static UI; `canEdit` follows assigned locales
- Rewrote [Locale lease](Locale-Lease); noted per-cell focus is not shipped yet

## [2026-11-11] create | Translation focus
- by: creinkin via cursor
- Added `translation_focus` table and claim / release / heartbeat RPCs with 45-second stale takeover
- Write RPCs refuse a fresh foreign focus; Edit claims a key and heartbeats while open
- Filed [Translation focus](Translation-Focus); pointed [Locale lease](Locale-Lease) at it as the replacement

## [2026-11-11] update | Live stamps and Realtime
- by: creinkin via cursor
- Added `translations.approved_by_name`; approve RPC takes `approver_display`; stamps show the name
- Added `translations` and `translation_focus` to `supabase_realtime`; Review UI patches rows without reload
- Updated [Sticky approvals](Sticky-Approvals), [Review UI](Review-UI), and [Translation focus](Translation-Focus)

## [2026-11-11] update | translation_focus grants
- by: creinkin via cursor
- Prod failed with `permission denied for table translation_focus` because RLS policies existed without table GRANTs to `authenticated`
- Applied `GRANT select, insert, update, delete` on live project; recorded on [Translation focus](Translation-Focus)

## [2026-11-11] create | ORP site adaptation workbench
- by: creinkin via cursor
- Copied `ORP_Website/frontend/locales` (`en`, `cs`) into gitignored `_workbench/orp-original/` and merged to collaboratory flat `locales/{lng}.json` (1280 keys, `ui`+`content` namespaces)
- Validated flatten parity, zip + dry-run ingest payload; round-trip split restores ORP two-file layout
- Filed [ORP site adaptation](ORP-Site-Adaptation); full checklist in `_workbench/orp-upload/ADAPTATION-PLAN.md`

## [2026-11-11] update | Module list from catalog prefixes
- by: creinkin via cursor
- Prod ORP upload had 1280 keys but UI showed Common UI · 0 strings because sidebar only walked hardcoded elearning `MODULE_ORDER`
- `app.js` now lists every top-level key segment present (`ui`, `content`, …) and defaults to the first nonempty module; bumped Pages `?v=46`
- Noted on [ORP site adaptation](ORP-Site-Adaptation)

## [2026-11-11] update | To-do only review filter
- by: creinkin via cursor
- Toolbar toggle hides approved strings; module sidebar shows only modules with remaining work; URL `?todo=1`
- Stats always include a to-do count; cache-bust `?v=47`
- Documented on [Review UI](Review-UI)

## [2026-11-11] create | Site agent steering
- by: creinkin via cursor
- Filed [Site agent steering](Site-Agent-Steering): a 30-line always-on rule plus a 72-line skill, copied from `scripts/templates/cursor/` into each consumer repo
- Recorded what the site agent must keep (interchange, leaf rule, `en_fp`, first-push `initialApproval`, export of unapproved text, `placeholder_style` enum, `rich_text` only for HTML) and what stays in this wiki (secrets, RLS, markup segment separator, measured catalog counts)
- Linked the templates from the README “Loading catalogs” section

## [2026-11-11] fix | 1-based numbered objects on export
- by: creinkin via cursor
- ORP reported Admin/push export turning `{ "1":…, "2":… }` into `[null, …]` for paths such as `ui.edu.labels` and `content.educationSteps`
- `hub.js` `nestFlat` and `_shared/catalog.ts` `nestStrings` now emit arrays only when every sibling key is decimal **and** `"0"` is present; otherwise numbered keys stay objects
- Added `npm run test:nest`; bumped Pages cache-bust to `hub.js?v=48`; documented on [Catalog shape](Catalog-Shape) and [ORP site adaptation](ORP-Site-Adaptation)
- Redeployed Edge Function `push` on `oonwmasekprdsepfyupq` (version 4). Zip download still needs the Pages publish of `hub.js?v=48`

## [2026-11-12] fix | Admin locales path snap-back
- by: creinkin via cursor
- `orp.locales_path` in Postgres is `frontend/locales` (queried 2026-11-12). The Admin form showed `locales` because `loadProject` replaced the saved row with the project list from sign-in, and opening Admin did not re-read the row. Saving that form writes `locales` back, which is what push uses
- Save now keeps the returned row; Admin open calls `getProject`; push confirms the saved path (`app.js` / `hub.js`, `?v=49`)
- Noted on [Review UI](Review-UI) and [ORP site adaptation](ORP-Site-Adaptation)

## [2026-11-12] update | Push-to-repo single tree commit
- by: creinkin via cursor
- `push` Edge Function now uses Git Data API (blobs → tree → commit → ref) with fixed author/committer `i18n-collaboratory` / `i18n-collaboratory@users.noreply.github.com`, instead of N Contents API PUTs
- Skips rewriting the source locale; only commits review-locale files (and `manifest.json`) that differ from the branch tip; returns `unchanged` when nothing changed
- Documented on [Ingest and credentials](Ingest-And-Credentials); site templates and [Site agent steering](Site-Agent-Steering) / [ORP site adaptation](ORP-Site-Adaptation) / [Review UI](Review-UI) updated (`app.js?v=50`)
