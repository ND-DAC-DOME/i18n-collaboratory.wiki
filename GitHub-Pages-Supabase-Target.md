---
type: decision
up: "[[UAOA-Translation-Review]]"
decided_at: 2026-11-11
dependsOn: "[[Review-UI]]"
tags: [architecture, supabase, github-pages]
---

# GitHub Pages and Supabase target

## Question

How should this fork host UAOA Translation Review after leaving the upstream Render service?

## Options considered

**Keep the static UI and the Python API on Render, with GitHub Contents as the database.** Matches the inherited code. Shared state is a git commit per save and per heartbeat. Free-tier sleep needs a wake banner.

**GitHub Pages for the static client and Supabase for shared state.** The UI is already a static site. Pages can host that tree from this **private** Team-plan repo (site remains public). Supabase replaces Contents API commits with rows, RLS, Auth, and Edge Functions.

## Decision

Implemented on branch `feature/supabase-pages-hub` (2026-11-11):

- Pages + Supabase Auth (GitHub + magic link), multi-project membership, sticky approvals with English diff, locale leases, browser zip download, admin push-to-repo, ingest with `initialApproval`, daily keep-alive workflow.
- Schema: [Supabase hub schema](Supabase-Hub-Schema). Functions: [Ingest and credentials](Ingest-And-Credentials). Ops: [Keep-alive workflow](Keep-Alive-Workflow), `docs/DEPLOY.md`.
- Live project `oonwmasekprdsepfyupq` (`i18n_collab`, EU), Pages, Edge Function secret, and Action secrets: [Hub bootstrap](Hub-Bootstrap). Operator reported those dashboard steps complete on 2026-11-11.

## Rejected alternatives

Continuing Render plus GitHub Contents as this fork’s shared backend.

## Revisit triggers

- A requirement that every translation save remain a git commit on the catalog files.
- Paid Supabase plan if free-tier pause or 500 MB database becomes insufficient.
- Private Pages site (needs Enterprise Cloud).

## See also

- [UAOA Translation Review](UAOA-Translation-Review)
- [Review UI](Review-UI)
- [Review API](Review-API)
- [Supabase hub schema](Supabase-Hub-Schema)
- [Ingest and credentials](Ingest-And-Credentials)
- [Keep-alive workflow](Keep-Alive-Workflow)
- [Hub bootstrap](Hub-Bootstrap)
- [Render deployment](Render-Deployment)
- [Sticky approvals](Sticky-Approvals)
- [Locale lease](Locale-Lease)
- [Catalog shape](Catalog-Shape)
