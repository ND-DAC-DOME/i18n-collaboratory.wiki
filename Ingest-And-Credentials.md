---
type: entity
up: "[[GitHub-Pages-Supabase-Target]]"
partOf: "[[UAOA-Translation-Review]]"
dependsOn: "[[Supabase-Hub-Schema]]"
related: "[[Review-UI]]"
tags: [edge-functions, ingest]
---

# Ingest and credentials

Edge Functions under `supabase/functions/`:

| Function | JWT | Auth |
|---|---|---|
| `ingest` | off | `Authorization: Bearer <push secret>` hashed against `project_credentials.push_secret_hash` |
| `import-catalog` | on | Project admin / hub admin; browser-uploaded locale trees |
| `credentials` | on | Project admin / hub admin; rotates push secret or stores encrypted GitHub token |
| `push` | on | Project admin; decrypts token and commits locale files + `manifest.json` |

`credentials` and `push` decrypt with the Edge Function secret `CREDENTIALS_ENCRYPTION_KEY` (long random string, not a user JWT and not an Action secret). It is set on the live project; the value is not in git. See [Hub bootstrap](Hub-Bootstrap). Without it, Admin save-token and push-to-repo fail.

## Shared apply path

`ingest` and `import-catalog` both call `_shared/applyCatalog.ts` after their own auth. That module upserts `source_strings`, upserts `project_locales` for non-source codes in the payload, reconciles translations with sticky `en_fp` rules, writes a `revisions` row, and sets `projects.head_version_hash`. Same version hash twice is a no-op.

## Browser upload vs push secret

- **GitHub Action / curl → `ingest`**: caller supplies `versionHash` (usually the git SHA) and the push secret. Body: `projectSlug`, `versionHash`, `locales`, optional `sourceLocale`, optional `initialApproval`.
- **Admin UI → `import-catalog`**: session JWT; body: `projectId`, `locales`, optional `sourceLocale`, optional `initialApproval`. The function computes `versionHash` as SHA-256 of a stable JSON payload (sorted locale codes plus `sourceLocale`). The browser never sees the push secret.

Admin UI parses a folder (`webkitdirectory`) or a `.zip` of locale JSON files (skips `*.notes.json` and `manifest.json`), requires the project source locale file (default `en.json`), and posts the trees. See [Review UI](Review-UI).

## First-push flag

Body field `initialApproval`: `approved` or `unapproved`. Omitted or unrecognized → `unapproved`. Applies only when the project has no `head_version_hash` yet. `approved` stamps non-empty translations with the current English `en_fp` and `approved_at` at push time; `approved_by` is null (UI: “initial import”). Later pushes ignore the flag and use sticky rules from [Sticky approvals](Sticky-Approvals).

## Site Action template

`scripts/templates/push-catalogs.yml` + `push-catalogs.mjs` copy into site repos. Env: `INGEST_URL`, `I18N_PUSH_SECRET`, `VERSION_HASH`, `PROJECT_SLUG`, optional `INITIAL_APPROVAL`.

## See also

- [Hub bootstrap](Hub-Bootstrap)
- [Supabase hub schema](Supabase-Hub-Schema)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [Keep-alive workflow](Keep-Alive-Workflow)
- [Catalog shape](Catalog-Shape)
- [Review UI](Review-UI)
- [Sticky approvals](Sticky-Approvals)
- [ORP site adaptation](ORP-Site-Adaptation)
- [Site agent steering](Site-Agent-Steering)
