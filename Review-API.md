---
type: entity
up: "[[UAOA-Translation-Review]]"
partOf: "[[UAOA-Translation-Review]]"
tags: [api, supabase]
---

# Review API

Production API is **Supabase PostgREST + RPCs + Edge Functions**, not the Python server.

## Browser (JWT + RLS)

- Tables: projects, locales, source_strings, translations, leases, invites, members (see [Supabase hub schema](Supabase-Hub-Schema)).
- RPCs: `accept_my_invites`, `claim_locale_lease`, `release_locale_lease`, `heartbeat_locale_lease`, `approve_translation_keys`, `unapprove_translation_key`, `save_translation`, `is_hub_admin`, `can_review`.

## Edge Functions

Documented in [Ingest and credentials](Ingest-And-Credentials): `ingest`, `credentials`, `push`.

## Legacy Python server

`api/server.py` remains in the tree for offline filesystem / GitHub-Contents experiments. It is not the production deploy path. See [Render deployment](Render-Deployment).

## See also

- [Supabase hub schema](Supabase-Hub-Schema)
- [Ingest and credentials](Ingest-And-Credentials)
- [Review UI](Review-UI)
- [Locale lease](Locale-Lease)
- [Sticky approvals](Sticky-Approvals)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
