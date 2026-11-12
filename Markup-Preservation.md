---
type: concept
up: "[[Review-UI]]"
partOf: "[[Review-UI]]"
tags: [html, translation]
---

# Markup preservation

`markup.js` exposes `window.UAOAMarkup` (and `module.exports` under Node). It splits catalog HTML into translatable segments and a markup template, then joins them back so reviewers edit words while English tags are reapplied on save. The file says this mirrors `scripts/uaoa_i18n.py` (`split_html_for_csv` / `join_html_from_csv`) in the e-learning repo; that Python file is not in this fork.

## Split and join

Segment separator is the string ` ¦ ` (space, broken bar U+00A6, space). Tags match `/<\/?[a-zA-Z][^>]*\/?>/`. A string with no tags returns empty `markup` and one segment. Multiple segments join with that separator for the editable text; the template uses `{0}`, `{1}`, …

On join, leftover `{\d+}` placeholders are stripped. Empty `<em>`, `<strong>`, `<b>`, `<i>`, `<u>`, and empty `<span>` wrappers are removed, as are trailing `<br>` tags. A `<span>` whose only child is `<br>` collapses to the break.

If the locale segment count does not match English, `alignLocaleSegments` puts the locale plain text into one preferred slot (colored span, then strong/b/em/i, then p, then span) and marks `collapsed: true`. The editor then says the translation is not split like the English and that saving reapplies English styling.

## What reviewers see

Preview allow-list: `P`, `SPAN`, `STRONG`, `B`, `EM`, `I`, `U`, `BR`, `UL`, `OL`, `LI`, `DIV`. Anchors are not rendered as links; their text is kept and the English `<a href>` is restored from the template on save. Hints label segments Bold, Emphasis, List item, Colored, or Text. Allowed inline styles on preview: `color` (hex, `rgb`/`rgba`, or `var(--…)`), `font-size` with px/em/rem/%, `text-align`, and `list-style` on `ul`/`ol` (disc, circle, square, decimal).

## Round-trip check

`markup.test.js` (Node `assert`, no test runner) round-trips every tagged English leaf. It reads `../../source/i18n/en.json`, which is the monorepo path and is **not** present in this standalone repo, so the catalog half of the test does not run here until that path exists or the test is pointed at `data/en.json`.

The fixture half does run against the local module: a `<strong>` sentence round-trips, a colored span round-trips, and an anchor’s `href` stays in the markup while hints are `Text`, `Bold`, `Text` (no “Link” hint). The catalog assertion, when the monorepo file is available, allows exactly one known mismatch: `welcome.about.aboutTheCourse.body`, and expects more than 200 tagged strings.

In this checkout, `flatten_catalog` on `data/en.json` yields 1020 leaves, of which 241 contain `<`. That count is leaves with a `<` character, not the test’s “tagged” count (the test only counts strings `splitHtml` turns into a markup template).

## See also

- [Review UI](Review-UI)
- [Catalog shape](Catalog-Shape)
- [UAOA Translation Review](UAOA-Translation-Review)
- [GitHub Pages and Supabase target](GitHub-Pages-Supabase-Target)
- [Site agent steering](Site-Agent-Steering)
