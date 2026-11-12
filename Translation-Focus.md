---
type: concept
up: "[[UAOA-Translation-Review]]"
partOf: "[[UAOA-Translation-Review]]"
dependsOn: "[[Supabase-Hub-Schema]]"
related: "[[Locale-Lease]]"
tags: [collaboration, locking]
---

# Translation focus

One live editor per translation key within a project locale. Replaces the retired exclusive [locale lease](Locale-Lease).

## Table

`translation_focus` primary key `(project_id, locale, key)`: `user_id`, `display_name` (display-only), `updated_at`. Members can SELECT; claim / release / heartbeat go through RPCs. `authenticated` needs table `GRANT`s (select/insert/update/delete) in addition to RLS — missing grants produce `permission denied for table translation_focus`.

## RPCs

| RPC | Behavior |
|---|---|
| `claim_translation_focus` | Succeeds if free, already yours, or holder’s `updated_at` is older than 45 seconds. Otherwise returns the current holder’s row. |
| `release_translation_focus` | Deletes the row only when `user_id = auth.uid()`. |
| `heartbeat_translation_focus` | Touches `updated_at` for the holder. |
| `require_focus_or_free` | Raises if a fresh focus is held by someone else. |

`save_translation`, `approve_translation_keys`, and `unapprove_translation_key` call `require_focus_or_free` after `app.can_review`.

## Client

Entering Edit claims the key and heartbeats every 15 seconds while the editor is open. Cancel, Save, module change, or locale change releases. A row held by someone else shows their display name and disables Edit / Approve. Display name comes from the session (GitHub name or email) and is not used for authorization.

`translation_focus` is in the `supabase_realtime` publication. Peers patch focus pills live while the locale is open (same channel as translation row updates).

## See also

- [Locale lease](Locale-Lease)
- [Review UI](Review-UI)
- [Supabase hub schema](Supabase-Hub-Schema)
- [Sticky approvals](Sticky-Approvals)
- [Site agent steering](Site-Agent-Steering)
