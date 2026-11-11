---
type: entity
up: "[[Home_i18n-collaboratory]]"
tags: [product, i18n, review]
---

# UAOA Translation Review

Multi-project translation review hub for a family of sites, starting from the UAOA course catalog. English (or the project `source_locale`) is read-only on the left; one target locale is on the right.

This checkout is `ND-DAC-DOME/i18n-collaboratory`. Production is GitHub Pages + Supabase Auth/RLS (branch `feature/supabase-pages-hub`). Live project ref, secret names, and the keep-alive token scope are on [Hub bootstrap](Hub-Bootstrap). Reviewers sign in with GitHub or magic link; roles are per project (`admin` / `reviewer`). The legacy typed-name gate and Render API remain only as historical/local paths.

## What a reviewer can do

- Pick a locale (`es`, `cs`, `sl`, `sv`, `fr`) from the header or `?locale=`.
- Browse strings grouped by module, then by widget, and filter by key or text.
- **Start Review** claims an exclusive [locale lease](Locale-Lease). Everyone else stays read-only.
- **Approve** stamps a string (`by`, `at`, English fingerprint). **Unapprove** deletes that stamp. **Edit** then **Save** writes the translation and clears that key’s approval until it is approved again.
- Cancel an edit without saving restores the previous stamp.

The static client is [Review UI](Review-UI). Shared writes go through [Review API](Review-API). String files are [catalogs](Catalog-Shape). Approval validity is [sticky approvals](Sticky-Approvals). HTML in strings is edited as words only via [markup preservation](Markup-Preservation).

## Current host versus this fork’s target

The inherited deployment is a static page plus a Python process on Render that commits JSON back to GitHub. See [Render deployment](Render-Deployment). The direction for this fork is to keep the review concepts and layout, serve the UI on GitHub Pages, and replace that Python/Render process with Supabase. See [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target).

## See also

- [Readme — UAOA Translation Review](Readme-UAOA-Translation-Review)
- [Review UI](Review-UI)
- [Review API](Review-API)
- [Catalog shape](Catalog-Shape)
- [Sticky approvals](Sticky-Approvals)
- [Locale lease](Locale-Lease)
- [Markup preservation](Markup-Preservation)
- [Render deployment](Render-Deployment)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
