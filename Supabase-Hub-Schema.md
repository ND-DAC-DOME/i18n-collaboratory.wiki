---
type: entity
up: "[[GitHub-Pages-Supabase-Target]]"
partOf: "[[UAOA-Translation-Review]]"
dependsOn: "[[Sticky-Approvals]]"
tags: [supabase, schema, rls]
---

# Supabase hub schema

Postgres schema for the multi-project translation hub, applied from `supabase/migrations/20261111140000_hub_schema.sql` on branch `feature/supabase-pages-hub`.

## Tables

| Table | Role |
|---|---|
| `hub_admins` | Who may create projects |
| `projects` | slug, GitHub repo/branch/path, `source_locale`, `placeholder_style`, `rich_text`, `head_version_hash` |
| `project_locales` | Extra locales beyond the source |
| `project_members` | `admin` or `reviewer` per project |
| `member_languages` | Locales a reviewer may edit |
| `project_invites` | Email or GitHub login invites, applied on first sign-in via `accept_my_invites` |
| `source_strings` | Current English text, note, `text_fp`, `previous_text` |
| `translations` | Current locale text, sticky approval fields (`en_fp`, `stale`, …) |
| `revisions` / `revision_changes` | One row per push; only English keys that changed |
| `locale_leases` | One holder per project locale |
| `project_credentials` | Push-secret hash + encrypted GitHub token (no SELECT for `authenticated`) |

Auth helpers live in private schema `app` (`is_hub_admin`, `is_project_admin`, `can_review`, …). Mutations for approve / unapprove / save and lease claim/release/heartbeat are RPCs that check the lease holder.

`authenticated` must have `USAGE` on schema `app`. Without it, the browser fails with `permission denied for schema app` even when RLS would allow the row. The grant is in the hub migration (`postgres`, `service_role`, `authenticated`) and is applied on the live project.

`projects` SELECT allows a hub admin via `app.is_hub_admin()`, or a member via `app.is_project_member()`. It must not be `id IN (SELECT app.member_project_ids())`. That helper's hub-admin branch scans `projects`, and a `STABLE` scan does not see the row of an in-flight `INSERT ... RETURNING` (the shape supabase-js uses for create). Postgres then reports `new row violates row-level security policy for table "projects"` even though the INSERT check passed. The replacement is `20261111201500_projects_select_hub_admin.sql`, applied on the live project.

`public.hub_admins` includes the signed-in GitHub user `creinkin` so that account can create projects. The uuid is in Supabase Auth, not in this wiki. Live ref and secrets: [Hub bootstrap](Hub-Bootstrap).

## See also

- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [Hub bootstrap](Hub-Bootstrap)
- [Ingest and credentials](Ingest-And-Credentials)
- [Sticky approvals](Sticky-Approvals)
- [Locale lease](Locale-Lease)
- [Review API](Review-API)
