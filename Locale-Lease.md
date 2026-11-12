---
type: concept
up: "[[UAOA-Translation-Review]]"
partOf: "[[UAOA-Translation-Review]]"
dependsOn: "[[Review-API]]"
tags: [locking, retired]
---

# Locale lease

Exclusive one-editor-per-locale checkout is **retired**. Approve, unapprove, and save no longer call `require_lease_holder`. Writes are gated only by `app.can_review` (project admin, hub admin, or reviewer assigned that locale). The header no longer shows Start Review / Release / lock pill; anyone who may review the open locale can edit immediately.

The `locale_leases` table and claim / heartbeat / release RPCs remain in the schema but the static client does not call them. Old lease rows are harmless.

Per-cell focus (who is editing a single key) is the intended replacement for avoiding collisions; that work is not in the product yet. Until it lands, concurrent edits on the same key can overwrite each other.

## History

Previously one active editor per review locale held a timed lease (`locale_leases`, 5–180 minutes, default 15) with heartbeat while the tab was open. Mutations required the holder. Legacy filesystem / GitHub Contents backends stored `state/locks/{locale}.json`.

## See also

- [UAOA Translation Review](UAOA-Translation-Review)
- [Review API](Review-API)
- [Review UI](Review-UI)
- [Supabase hub schema](Supabase-Hub-Schema)
- [Render deployment](Render-Deployment)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [Ingest and credentials](Ingest-And-Credentials)
