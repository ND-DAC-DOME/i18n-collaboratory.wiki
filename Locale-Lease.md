---
type: concept
up: "[[UAOA-Translation-Review]]"
partOf: "[[UAOA-Translation-Review]]"
dependsOn: "[[Review-API]]"
tags: [locking]
---

# Locale lease

One active editor per review locale. Others can read. A lease is `state/locks/{locale}.json` (or JSON `null` when released). The server treats a lock as absent when `until` is in the past.

## Record

```json
{
  "holder": "Reviewer Name",
  "sessionId": "s-…",
  "until": "2026-11-11T18:00:00Z",
  "claimedAt": "2026-11-11T17:45:00Z"
}
```

`sessionId` is the browser session, not a user account. The same person in two tabs has two ids. Claim succeeds only when there is no live lock or the caller’s `sessionId` already holds it. A different holder gets `acquired: false` and the current lock; the response still includes approvals. Name must be at least 2 characters. Requested minutes are clamped to 5–180. The client sends `leaseMinutes` from config, which is 15.

Heartbeat (`POST /api/lock/heartbeat`) extends `until` only for the holding `sessionId`. The client heartbeats every 120 seconds while `canEdit` is true. If the response says `acquired: false`, the UI drops edit rights. Release (`POST /api/lock/release`) writes `null` only when the session matches, then the UI stays view-only until **Start Review**. On `pagehide`, the client skips the release beacon if an approval batch is still being written, and the lease expires on its own.

Mutations that require the holder: approve, approve-batch, unapprove, and translation save (`require_holder`). Catalog and approval reads do not. `loadLocale` paints catalogs before claim; a failed claim leaves the page read-only instead of blank.

GitHub-backed mode writes a commit on claim, heartbeat, and release. Heartbeat commits are visible in `main` history (`i18n-review: heartbeat {locale}`). A database lease should update a row, not append a commit per heartbeat. See [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target).

## See also

- [UAOA Translation Review](UAOA-Translation-Review)
- [Review API](Review-API)
- [Review UI](Review-UI)
- [Render deployment](Render-Deployment)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
