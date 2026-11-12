---
type: concept
up: "[[UAOA-Translation-Review]]"
partOf: "[[UAOA-Translation-Review]]"
tags: [approvals]
---

# Sticky approvals

An approval stays valid only while the English source text for that key still matches the SHA-256 hex stored at approve time (`en_fp` / legacy `enFp`, UTF-8, empty string if missing). Re-syncing catalogs does not clear approvals when English is unchanged. Saving a translation clears that key’s approval until the reviewer approves again.

On the Supabase hub, `translations.approved_by` is the auth user id and `approved_by_name` is a display-only string set at approve time (GitHub name or email). The stamp UI shows that name plus `approved_at`. Initial import keeps `approved_by` null (UI: “initial import”). Legacy Python code still uses `approval_util.py` / `state/approvals/{locale}.json`.

## Entry shapes

Approved:

```json
{
  "approved": true,
  "by": "Reviewer Name",
  "at": "2026-10-21T20:00:00Z",
  "enFp": "<sha256 hex>"
}
```

English changed since approve (`staleReason` is always `en_source_changed` when the reconciler marks it):

```json
{
  "approved": false,
  "stale": true,
  "staleReason": "en_source_changed",
  "staleAt": "2026-10-21T21:00:00Z",
  "by": "Reviewer Name",
  "at": "2026-10-21T20:00:00Z",
  "enFp": "<previous fingerprint>"
}
```

The UI shows “Source updated — re-approve” and no stamp while stale. If English later matches the stored `enFp` again, reconcile restores `approved: true` and clears `stale`. Legacy values `true`, or `{by}` / `{reviewer}` without `approved`, are treated as approved. A missing `enFp` is backfilled from **current** English and kept approved (migration, not a stale mark). Keys absent from English are dropped. `is_effectively_approved` is `approved` and not `stale`.

Files: `state/approvals/{locale}.json`, one object keyed by dotted catalog path. GitHub mode caches the blob SHA per locale and retries a 409 once by re-reading and re-applying the same key updates. English text for fingerprints is cached 60 seconds (`_EN_MAP_TTL_SEC`).

## Counts in this checkout

Compared with the 1020 English leaves from [catalog shape](Catalog-Shape), on 2026-11-11, no entry was stale:

| Locale | Approval entries | Effectively approved | English leaves with no entry |
|---|---:|---:|---:|
| es | 1013 | 1013 | 7 |
| cs | 686 | 686 | 334 |
| sl | 1013 | 1013 | 7 |
| sv | 1013 | 1013 | 7 |
| fr | 1013 | 1013 | 7 |

The 7 missing from es/sl/sv/fr are the same URL or image leaves the UI hides: `m4.lawTabs.tabs.t1.image`, `t2.image`, `t3.image`, and four `summary.quiz.questions.q11.links.*` `.url` keys. Czech’s 334 missing leaves are real unapproved strings, by module: `m2` 107, `m3` 106, `player` 87, `summary` 31, `m4` 3.

## See also

- [UAOA Translation Review](UAOA-Translation-Review)
- [Catalog shape](Catalog-Shape)
- [Review API](Review-API)
- [Review UI](Review-UI)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [Supabase hub schema](Supabase-Hub-Schema)
- [Ingest and credentials](Ingest-And-Credentials)
- [Site agent steering](Site-Agent-Steering)
- [Readme — UAOA Translation Review](Readme-UAOA-Translation-Review)
