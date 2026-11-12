---
type: index
up: "[[Home_i18n-collaboratory]]"
---

# Index — i18n-collaboratory

Catalog of all wiki pages, organized by category.

## Overview
- [Home](Home_i18n-collaboratory) — Project summary and navigation

## Wiki conventions
- [Schema](SCHEMA_i18n-collaboratory) — Page conventions and maintenance workflows
- [Edge Types](Edge-Types) — Typed relationship vocabulary
- [Log](log_i18n-collaboratory) — Wiki activity

## Product
- [UAOA Translation Review](UAOA-Translation-Review) — What this fork is: public course-translation review hub
- [Review UI](Review-UI) — Static Pages client (Auth, project switcher, review)
- [Review API](Review-API) — Supabase PostgREST / RPCs / Edge Functions (Python API legacy)

## Review behavior
- [Catalog shape](Catalog-Shape) — Nested locale JSON / leaf rules
- [Sticky approvals](Sticky-Approvals) — `enFp` SHA-256 stamps
- [Locale lease](Locale-Lease) — Retired exclusive locale checkout
- [Translation focus](Translation-Focus) — One live editor per translation key
- [Markup preservation](Markup-Preservation) — Segment editor for rich_text projects

## Hosting
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target) — Decision and implementation status
- [Supabase hub schema](Supabase-Hub-Schema) — Tables, RLS, RPCs
- [Ingest and credentials](Ingest-And-Credentials) — Edge Functions and first-push flag
- [Keep-alive workflow](Keep-Alive-Workflow) — Daily restore / activity ping
- [Hub bootstrap](Hub-Bootstrap) — Live project ref, secret names, least-privilege PAT
- [Render deployment](Render-Deployment) — Legacy upstream host

## Site integration
- [ORP site adaptation](ORP-Site-Adaptation) — Pack/unpack plan for `ORP_Website` locales into hub interchange
- [Site agent steering](Site-Agent-Steering) — Rule and skill copied into each site repo that uses this hub

## Sources
- [Readme — UAOA Translation Review](Readme-UAOA-Translation-Review) — Claims recorded from the original README
