---
type: concept
up: "[[UAOA-Translation-Review]]"
partOf: "[[UAOA-Translation-Review]]"
tags: [data, i18n]
---

# Catalog shape

Learner-facing strings live in `data/{locale}.json`. Locales in this repo: `en`, `es`, `cs`, `sl`, `sv`, `fr`. English is the source language. Review locales are the other five. `_meta` on `en.json` says version 1, “UAOA elearning — learner-facing string catalog”, keys use `module.widget.path`, values are plain strings or `{text, note}`, and HTML is allowed where noted.

## Leaf rule

A leaf is an object whose keys are only `text` (string) and optional `note`. Nested objects that contain `text` plus other fields (for example scenario groups with `text`, `ok`, and `bad`) are walked, not treated as one string. Keys starting with `_` are skipped. A bare string that is not named `note` is also a leaf. Dotted paths index arrays by decimal index (`links.act.items.0.text`).

`approval_util.flatten_catalog` and the same walk in Edge `flattenCatalog` / site validators implement this. `set_by_path` in `api/server.py` writes a translation back: an existing string stays a string; an existing `{text,…}` object keeps its other keys (including `note`) and replaces `text`.

## Nest / export shape (objects vs arrays)

Flatten stores every path as dotted string keys. On Admin zip download (`hub.js` `nestFlat`) and push-to-repo (`catalog.ts` `nestStrings`), the tree is rebuilt:

| Sibling keys under a node | Exported JSON shape |
|---|---|
| All decimal **and** includes `"0"` | JSON **array** (true 0-based list from ingest) |
| All decimal but **no** `"0"` (e.g. `"1"`,`"2"`,…) | JSON **object** with those string keys |
| Any non-decimal sibling | JSON **object** |

Sites such as ORP use 1-based numbered objects so list items deep-merge with `structure.json` and fall back per key. Before this rule, nest treated any numeric next segment as an array, so `{ "1": A, "2": B }` became `[null, A, B]`. Fixed 2026-11-11; cover with `npm run test:nest`. Edge Function `push` on `oonwmasekprdsepfyupq` is version 4 with this rule. Admin zip download follows `hub.js` after Pages serves `?v=48`.

Top-level modules in `data/en.json`: `common`, `survey`, `m1`, `m2`, `m3`, `m4`, `m5`, `summary`, `embeds`, `player`, `welcome`, `course`.

## Measured size in this checkout

`flatten_catalog` on each `data/*.json` file, 2026-11-11:

| Locale | Leaves | Leaves containing `<` | File bytes |
|---|---:|---:|---:|
| en | 1020 | 241 | 227004 |
| es | 1020 | 241 | 236098 |
| cs | 1020 | 241 | 232126 |
| sl | 1020 | 241 | 224824 |
| sv | 1020 | 241 | 226107 |
| fr | 1020 | 241 | 242624 |

Same leaf count per locale means the trees match at the flattened-key level in this commit. It does not prove every translation is filled or approved. See [sticky approvals](Sticky-Approvals) for approval counts.

## Sync script path

`scripts/sync_catalogs.py` copies `source/i18n/{locale}.json` from `Path(__file__).resolve().parents[3] / 'source' / 'i18n'` into `data/`, then reconciles `state/approvals/{locale}.json`. That `parents[3]` comment says `uaoa-elearning`: the script was written to live at `tools/i18n-review/scripts/` inside the monorepo. In this standalone repo the script is at `scripts/sync_catalogs.py`, so `parents[3]` is two directories **above** the repo and will not find catalogs here. Re-home that path before using the script in this fork. Reviewed `data/<locale>.json` is what the README says to copy back into `source/i18n/` in the monorepo.

## See also

- [UAOA Translation Review](UAOA-Translation-Review)
- [Sticky approvals](Sticky-Approvals)
- [Markup preservation](Markup-Preservation)
- [Review API](Review-API)
- [Readme — UAOA Translation Review](Readme-UAOA-Translation-Review)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [ORP site adaptation](ORP-Site-Adaptation)
- [Site agent steering](Site-Agent-Steering)
