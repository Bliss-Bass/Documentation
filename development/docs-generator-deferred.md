# Deferred: docs site generator (Retype vs MkDocs Material)

**Status:** deferred (2026-12-14). Stay on Retype for now.

## Why we looked

CI on Retype **4.5.3** hit the Free **100-page** cap after adding
[Codec2 and media overrides](../setup_and_configuration/codec2-media-overrides.md).
Mitigation today: `exclude` in `retype.yml` (deep-dev pages stay in git, not
published). Retype **4.6+** removes the free page limit, but **4.6.0** races
and crashes on our GitHub Pages deploy action, so CI stays pinned to 4.5.3.

## Preferred next step (when we revisit)

**MkDocs Material** is the easiest switch among unlimited backends:

- Same Markdown tree; replace `retype.yml` + Retype Actions with `mkdocs.yml` +
  Material theme; keep GitHub Pages.
- Expect a **theme/chrome change**, not content loss. Nav becomes explicit in
  `mkdocs.yml` (Retype `label` / `icon` frontmatter does not map 1:1). Budget a
  small palette/CSS pass so the site is not generic Material-default.

Alternatives considered: VitePress, Starlight, Docusaurus, mdBook; Retype Pro
key or a fixed post-4.6.0 action if we prefer not to migrate.

## Do not do yet

- Do not migrate the publish workflow until this decision is reopened.
- Do not delete Retype config; keep `exclude` headroom until then.
