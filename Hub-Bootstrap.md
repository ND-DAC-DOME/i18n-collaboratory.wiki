---
type: entity
up: "[[GitHub-Pages-Supabase-Target]]"
partOf: "[[UAOA-Translation-Review]]"
dependsOn: "[[Keep-Alive-Workflow]]"
related: "[[Ingest-And-Credentials]]"
tags: [ops, supabase, github-pages, secrets]
---

# Hub bootstrap

Live production wiring for this fork, as the operator reported it complete on 2026-11-11. Secret **values** are not stored here. A later agent should read `config.js` and `docs/DEPLOY.md` in the app repo, and should not recreate the Supabase project.

## Live project

| Fact | Value |
|---|---|
| Supabase project | `i18n_collab` |
| Region | EU |
| Project ref | `oonwmasekprdsepfyupq` |
| API URL | `https://oonwmasekprdsepfyupq.supabase.co` |
| Public client config | `config.js` keys `supabaseUrl` and `supabaseAnonKey` (anon / publishable only) |
| GitHub repo | `ND-DAC-DOME/i18n-collaboratory` (private Team plan; the Pages site is public) |
| App branch | `feature/supabase-pages-hub` |
| Pages source (operator-reported) | That branch, folder `/` (root) |
| Expected site | `https://nd-dac-dome.github.io/i18n-collaboratory/` |

Auth Site URL and redirect URLs were pointed at that Pages URL (and local `http://127.0.0.1:8787/` when used). GitHub OAuth is configured in Supabase Auth. The Client ID and Client Secret stay in the Supabase dashboard only.

`public.hub_admins` was seeded for the signed-in GitHub user `creinkin` after first sign-in. The `auth.users` uuid is not recorded in this wiki; look it up in the dashboard if a new hub admin must be inserted.

The first applied schema rejected authenticated calls with `permission denied for schema app`. The fix is `GRANT USAGE ON SCHEMA app TO authenticated` (also `postgres`, `service_role`), now in `supabase/migrations/20261111140000_hub_schema.sql` and applied on this project. See [Supabase hub schema](Supabase-Hub-Schema).

## Secrets that are set

Operator reported both remaining dashboard steps done. Values were generated locally and pasted into dashboards; they are not in git.

| Where | Name | What it is |
|---|---|---|
| Supabase → Edge Function secrets | `CREDENTIALS_ENCRYPTION_KEY` | Long random string (`openssl rand -hex 32`). Encrypts each project's GitHub push token. Used by `credentials` and `push`. Not in `config.js` and not a GitHub Action secret. |
| Repo → Actions secrets | `SUPABASE_ACCESS_TOKEN` | Scoped personal access token. See least privilege below. |
| Repo → Actions secrets | `SUPABASE_PROJECT_REF` | `oonwmasekprdsepfyupq` |
| Repo → Actions secrets | `SUPABASE_URL` | `https://oonwmasekprdsepfyupq.supabase.co` |
| Repo → Actions secrets | `SUPABASE_ANON_KEY` | Same publishable key as `config.js` `supabaseAnonKey` |

## Keep-alive token (least privilege)

The workflow in [Keep-alive workflow](Keep-Alive-Workflow) uses the PAT for only two Management API calls:

1. `GET /v1/projects/{ref}` — read `status`
2. `POST /v1/projects/{ref}/restore` — only when status is `INACTIVE` or `GOING_DOWN`

The activity ping uses `SUPABASE_ANON_KEY`, not the PAT.

Create a **scoped** token (not Legacy / full-account) at Account → Access Tokens:

- Scope it to the organization that owns `oonwmasekprdsepfyupq`, and to that project alone when the UI allows it.
- Enable only **Project → Project Settings → Read-write**.

That dashboard permission is what the restore docs call `projects:write` / fine-grained `project_admin_write`. It is the smallest checkbox that can restore. The same bucket also allows pause, restart, update, and delete on projects in scope. There is no restore-only permission. A `403` with `missing_permissions` names the exact extra permission; add only that and rotate.

## What was not verified from this session

`gh` was not available and the GitHub MCP connection failed, so these were not observed:

- A green **supabase-keepalive** run (manual `workflow_dispatch` was recommended after the secrets were saved; the operator did not confirm that run).
- The live Pages URL responding.

Custom SMTP for magic-link mail to people outside the Supabase org team was left optional and is not recorded as done.

## See also

- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [Keep-alive workflow](Keep-Alive-Workflow)
- [Ingest and credentials](Ingest-And-Credentials)
- [Supabase hub schema](Supabase-Hub-Schema)
- [Review UI](Review-UI)
