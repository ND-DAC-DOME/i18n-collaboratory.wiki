---
type: entity
up: "[[GitHub-Pages-Supabase-Target]]"
partOf: "[[UAOA-Translation-Review]]"
dependsOn: "[[Supabase-Hub-Schema]]"
tags: [edge-functions, ingest]
---

# Ingest and credentials

Edge Functions under `supabase/functions/`:

| Function | JWT | Auth |
|---|---|---|
| `ingest` | off | `Authorization: Bearer <push secret>` hashed against `project_credentials.push_secret_hash` |
| `credentials` | on | Project admin / hub admin; rotates push secret or stores encrypted GitHub token |
| `push` | on | Project admin; decrypts token and commits locale files + `manifest.json` |

`credentials` and `push` decrypt with the Edge Function secret `CREDENTIALS_ENCRYPTION_KEY` (long random string, not a user JWT and not an Action secret). It is set on the live project; the value is not in git. See [Hub bootstrap](Hub-Bootstrap). Without it, Admin save-token and push-to-repo fail.

## First-push flag

Body field `initialApproval`: `approved` or `unapproved`. Omitted or unrecognized → `unapproved`. Applies only when the project has no `head_version_hash` yet. `approved` stamps non-empty translations with the current English `en_fp` and `approved_at` at push time; `approved_by` is null (UI: “initial import”). Later pushes ignore the flag and use sticky rules from [Sticky approvals](Sticky-Approvals).

Same version hash twice is a no-op.

## Site Action template

`scripts/templates/push-catalogs.yml` + `push-catalogs.mjs` copy into site repos. Env: `INGEST_URL`, `I18N_PUSH_SECRET`, `VERSION_HASH`, `PROJECT_SLUG`, optional `INITIAL_APPROVAL`.

## See also

- [Hub bootstrap](Hub-Bootstrap)
- [Supabase hub schema](Supabase-Hub-Schema)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [Keep-alive workflow](Keep-Alive-Workflow)
- [Catalog shape](Catalog-Shape)
