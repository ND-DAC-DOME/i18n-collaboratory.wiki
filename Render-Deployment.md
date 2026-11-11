---
type: entity
up: "[[Review-API]]"
partOf: "[[UAOA-Translation-Review]]"
tags: [hosting, render, legacy]
---

# Render deployment

**Legacy / inherited.** Production for this fork is GitHub Pages + Supabase. See [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target) and `docs/DEPLOY.md`.

`render.yaml` is kept as a reference to the upstream service (`uaoa-i18n-review-api`, repo `jhendri4/uaoa-i18n-review`). `api/server.py` still implements filesystem and GitHub Contents storage for local experiments. Do not redeploy Render as the hub backend.

## See also

- [Review API](Review-API)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [UAOA Translation Review](UAOA-Translation-Review)
- [Readme — UAOA Translation Review](Readme-UAOA-Translation-Review)
