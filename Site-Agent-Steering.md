---
type: decision
up: "[[Ingest-And-Credentials]]"
related: "[[Catalog-Shape]]"
decided_at: 2026-11-11
tags: [site-integration, agents]
---

# Site agent steering

Copy-out rule and skill so an agent in a consumer repo treats this hub as the translation backend and leaves the hub’s own schema alone.

## Question

What from this wiki and the operational design must be installed in each project that uses the collaboratory, and in what Cursor artifact?

## Options considered

1. **One always-on rule with the full procedure** — Present on every turn, including ordinary feature work where copy changes. Too long for the rule budget (aim under 50 lines) and mixes invariants with a first-connect checklist.
2. **Skill only** — Right length for pack/unpack and pull-back. Misses the turn where an agent edits a string inside a component and never says “i18n”.
3. **Short always-on rule plus a skill (chosen)** — The rule states the contract that must hold whenever copy changes. The skill holds first connection, pack/unpack, and pull-back, and is discovered from translation, locale, ingest, and collaboratory wording.

## Decision

Ship both from this repo and copy them into the site repo:

| Artifact | Path in this repo | Install in the site repo |
|---|---|---|
| Rule | `scripts/templates/cursor/i18n-collaboratory.mdc` | `.cursor/rules/i18n-collaboratory.mdc` (`alwaysApply: true`) |
| Skill | `scripts/templates/cursor/i18n-collaboratory/SKILL.md` | `.cursor/skills/i18n-collaboratory/SKILL.md` |

`wc -l` on 2026-11-11: the rule file is 30 lines and the skill file is 72 lines, frontmatter included. README “Loading catalogs” points at both files.

### Included

These are the claims a site agent can violate while editing that app:

- This repo is the runtime source of truth; the hub is the review copy. English in the hub UI is read-only for reviewers.
- Interchange is one UTF-8 JSON file per locale in one directory. A different on-disk layout (ORP’s `{lng}/ui.json` + `content.json`) is packed and unpacked at the boundary. Shared ingest is not taught that layout. Non-copy files such as `structure.json` stay out of `LOCALES_DIR`.
- Leaf rule from [Catalog shape](Catalog-Shape): bare string, or `{text, note}` only when `rich_text` is on; nested objects are walked; 0-based arrays use decimal segments including `"0"`; 1-based numbered objects (`"1"`, `"2"`, …) stay objects on export; keys starting with `_` are skipped. Ingest skips `*.notes.json` and `manifest.json`.
- Sticky approval from [Sticky approvals](Sticky-Approvals): `en_fp` is SHA-256 hex of the English UTF-8 text. Unchanged English keeps the stamp. Changed English is `stale` / `en_source_changed`. Saving a translation clears that key’s approval. Keys removed from English are dropped. A missing `en_fp` is backfilled from current English and kept approved.
- `initialApproval` (`approved` or `unapproved`, default `unapproved`) applies only while `head_version_hash` is null. The same `versionHash` twice is a no-op.
- Push-to-repo writes **one** Git commit (author/committer `i18n-collaboratory`) with review-locale `{code}.json` files that differ from the branch tip; it does **not** rewrite the source locale. For `rich_text` off it may also write `{code}.notes.json`. `manifest.json` is included only when locale files change. Export includes unapproved and stale text. `manifest.unapproved` counts keys that are missing, unapproved, or stale.
- Action contract from [Ingest and credentials](Ingest-And-Credentials): secrets `I18N_INGEST_URL` and `I18N_PUSH_SECRET`, variable `I18N_PROJECT_SLUG`, template `scripts/templates/push-catalogs.yml` + `push-catalogs.mjs`.
- `placeholder_style` is `i18next`, `icu`, `single-brace`, or `auto` (check constraint on `projects`). `{{name}}` stays literal text under `auto`. There is no `mustache` enum value.
- `rich_text` only for HTML leaves. Reviewers edit words; English tags and link targets are reapplied on save ([Markup preservation](Markup-Preservation)). Markdown catalogs stay `rich_text` off.
- Per-key focus lives in the hub and does not block ingest or push-to-repo. Stale takeover is 45 seconds ([Translation focus](Translation-Focus)). The retired locale-wide lease is not part of the site contract.
- Push secret and the hub GitHub token stay out of the site repo.

### Left in the hub wiki

Site agents do not need, and the templates omit: Supabase project ref, anon key, `CREDENTIALS_ENCRYPTION_KEY`, keep-alive PAT scope, RLS and `app` schema grants, Edge Function source, `markup.js` segment separator, Render, and measured leaf counts for the e-learning catalog or the ORP workbench.

## Rejected alternatives

- Skill only: string edits during feature work would not load it.
- Always-on rule only: the first-connect and pack/unpack procedure does not fit a short rule, and repeating it on every turn crowds out the site’s own instructions.
- Generating the rule inside each site with no template here: the contract would drift from ingest and from [ORP site adaptation](ORP-Site-Adaptation).

## Revisit triggers

- Ingest accepts multi-file locale trees, so the pack/unpack section can shrink.
- `placeholder_style` gains a value, or placeholder checking starts rejecting mismatched tokens.
- Push-to-repo starts omitting unapproved strings. The manifest guidance would be wrong.
- Push-to-repo starts rewriting the source locale again (currently skipped so the site repo owns English).
- A second consumer needs a behavior the rule forbids (HTML plus a non-flat runtime layout is already allowed: `rich_text` on, plus pack/unpack).

## See also

- [Ingest and credentials](Ingest-And-Credentials)
- [Catalog shape](Catalog-Shape)
- [Sticky approvals](Sticky-Approvals)
- [Markup preservation](Markup-Preservation)
- [ORP site adaptation](ORP-Site-Adaptation)
- [Translation focus](Translation-Focus)
