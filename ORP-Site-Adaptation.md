---
type: decision
up: "[[Ingest-And-Credentials]]"
related: "[[Catalog-Shape]]"
decided_at: 2026-11-11
tags: [orp, ingest, site-integration]
---

# ORP site adaptation

Plan for wiring the UAOA Organisational Readiness Platform (`ORP_Website`) into this collaboratory without changing ORP’s runtime locale layout.

## Question

How should `ORP_Website` adopt the collaboratory for translation review while keeping its static build and two-file-per-locale catalogs?

## Options considered

1. **Rewrite ORP to flat `{lng}.json` only** — Hub-native; breaks existing build/`i18n:check`/docs; large app change.
2. **Teach hub ingest to accept `{lng}/ui.json` + `content.json` trees** — Convenient for ORP alone; special-cases one site in shared Edge Functions.
3. **Pack/unpack interchange (chosen)** — ORP stays source of truth; thin scripts merge to flat files for Admin/Action ingest and split on the way back.

## Decision

Keep ORP’s `frontend/locales/{lng}/{ui,content}.json` as source of truth. Add pack/unpack scripts and optional GitHub Action ingest. Hub project: slug `orp`, `rich_text` off, mustache/`{{name}}` placeholders; ingest only packed `ui`+`content` (never `structure.json`).

Live `projects.locales_path` for slug `orp` is `frontend/locales` (flat `{code}.json` files, not `{lng}/ui.json`). Push reads that column. The Admin form was reloading the sign-in copy of the row, so a saved `frontend/locales` snapped back to `locales`; saving again from that form writes `locales`, and the next push follows it.

A workbench package was built 2026-11-11 from the ORP checkout at `/Users/creinkin/Projects/ORP_Website/frontend/locales`: gitignored `_workbench/orp-upload/` in the app repo. Measured by `_workbench/orp-upload/validate.mjs` on that package: **1280** flattened source keys; locales **`en`**, **`cs`**; zip + convert/validate/split/upload scripts. Full checklist: `_workbench/orp-upload/ADAPTATION-PLAN.md`.

## Rejected alternatives

- Flat-only ORP catalogs: unnecessary runtime churn for a format difference the hub does not require at rest in the site repo.
- Hub multi-file ingest: couples shared Edge Functions to one site’s folder layout; other sites already use one file per locale.

## Revisit triggers

- A second site needs multi-namespace folders the same way (generalize pack into the hub templates).
- ORP adopts HTML leaves and needs `rich_text` / `markup.js` (revisit marker preservation vs markdown).
- Hub push-to-repo gains first-class multi-file locale trees (then unpack may shrink).

## Key facts from the sample package

| Fact | Value (workbench validate 2026-11-11) |
|---|---|
| Flattened source keys | 1280 (`ui.*` + `content.*`) |
| Locales present in source checkout | `en`, `cs` |
| Planned in ORP `i18n.config.json` | also `sv`, `es`, `sl`, `fr` |
| Empty intentional English leaf | `content.educationSteps.3.formsIntro` |
| Markup | ORP markdown markers / links — not HTML `markup.js` |
| Round-trip | `split-back.mjs` restores `ui.json` / `content.json` (diff-checked) |

## Hub UI note (2026-11-11)

First Admin upload of the workbench zip succeeded (`head_version_hash` matched content SHA; **1280** `source_strings` / translations, prefixes `ui` + `content`). The review UI still showed “Common UI · 0 strings” because `MODULE_ORDER` only listed elearning prefixes and never rendered `ui` / `content` module buttons. Fixed in `app.js` to list every top-level key segment present in the catalog (cache-bust `?v=46`). Not a role/RLS issue — project admins already see all locales.

## Numbered-object export (2026-11-11)

ORP lists such as `ui.edu.labels`, `content.educationSteps`, `content.assessment.sections`, and `content.homePage.why.bullets` are **1-based objects** (`"1"`, `"2"`, …), not arrays. Hub export incorrectly rebuilt them as `[null, …]` until `nestFlat` / `nestStrings` required a `"0"` sibling before choosing an array (see [Catalog shape](Catalog-Shape)). After hub Pages + `push` deploy, ORP’s `i18n:normalize` repair for leading-null arrays should be unnecessary for new downloads.

## ORP work remaining

1. Copy pack/unpack from the workbench into ORP `scripts/` (`i18n:pack` / `i18n:unpack`).
2. Add collaboratory `push-catalogs` Action with `LOCALES_DIR` pointing at packed flat JSON; secrets `I18N_INGEST_URL`, `I18N_PUSH_SECRET`; `PROJECT_SLUG=orp`.
3. Create hub project `orp`, first Admin upload of `orp-locales.zip` (or `--push` via `upload-example.mjs`). *(done for UAOA ORP on prod)*
4. Round-trip: hub download or push-to-repo → unpack → `npm run i18n:check` → build. Hub push-to-repo does **not** rewrite `en.json` (source locale owned by ORP); prefer keeping `en.json` from git when normalizing a zip too (ORP `docs/i18n.md`).
5. Keep English wording changes on the ORP legal/parity path; re-ingest so sticky `en_fp` marks stale translations.
6. Deploy/push the `app.js` module-discovery fix so Pages serves `?v=46`.

## See also

- [Ingest and credentials](Ingest-And-Credentials)
- [Catalog shape](Catalog-Shape)
- [Hub bootstrap](Hub-Bootstrap)
- [Markup preservation](Markup-Preservation)
- [Site agent steering](Site-Agent-Steering)
