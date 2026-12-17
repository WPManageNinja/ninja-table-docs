# Ninja Tables Plugin: Per-Release Doc-Sync Log

Append-only log, **newest at top**. One H2 per release or sync run.
Read the newest entries first: they say what was already done, what was deferred, and which plugin sha
the docs currently describe.

---

## v5.5.4 sync (December 17, 2026)
- **Source:** installed free + Pro 5.5.4 on Local site **fcrmv3** (`http://localhost:10053`); free code read from `origin/develop` @ `8c0d04cd` (its `app/` matches the installed plugin). The "cart" site is still on 5.5.0.
- **Scope:** only what the 5.5.4 changelog touches, plus 5.5.1-5.5.3 facts found wrong on the same pages. Not a full audit, so CATALOG audit dates were not bumped.
- **New pages:** `styling-design/totals-row.md`, `styling-design/row-grouping.md` (nodes `totals`, `grouping` in `trees/appearance.json`).
- **Rewritten:** row details (popup + detail pages), responsive/stackable (Stack and Flip), default design (Styling / Features / Colors tabs). **Updated:** pagination, export & print, custom filters, search, rows & borders, Custom SQL (visual builder), embed (Elementor widget), import pages, Free vs Pro, glossary, settings overview, calculation page.
- **Facts corrected:** the engine is locked for every table (no "switch later"); WP Posts and WooCommerce drawers have an engine choice; tiles for missing plugins are hidden, except Fluent Forms and FluentCart.
- **Tooling:** runner takes `--site=` / `NT_SITE`; `seed.sh --features` seeds Store Sales, Support Team, Laptop Comparison, Used Cars.
- **Open:** no dedicated pages yet for Ninja Forms, Gravity Forms and WPForms entries tables (Pro, since 5.5.3); they are only listed in the overviews.

## Docs overhaul: every page checked against the plugin (October 30, 2026)
- **Source:** free `ninja-tables-dev` `redesign` @ `48b8aec9` (5.2.18; one styling-only commit past the baseline), Pro 5.2.18, Ninja Charts on the local site.
- **Skill:** `ninja-tables-docs-overhaul` (new). Working files in `.claude/docs-overhaul/` (FEATURE-MAP, LEDGER, JOURNEY, QUESTIONS, PHASE-C-BRIEF, `features/`, `reports/`).
- **Feature map:** 1,001 user-visible features/options mapped from code + headless checks on `http://localhost:10013` (721 covered / 101 partial / 179 missing before), plus a Free-mode run (`features/G-free-mode.md`, Pro deactivated briefly and reactivated).
- **Structure:** sidebar regrouped into a 14-group user journey (`JOURNEY.md`, approved). No slug renames, no folder moves. 4 new pages. 5 pages retitled (featured cards regenerated).
- **Pages:** all 113 non-pointer pages rewritten/verified by 12 Sonnet batches, reviewed by the main session. 7 pointer stubs kept hidden. Changelog untouched (redesign entry deferred).
- **Screenshots:** every image reference removed (356 → 0); 293 `<!-- TODO(screenshot): <slug>-<n> … -->` placeholders added for the coming screenshot skill. The 401 files in `public/images/` are kept (now orphans) for that skill to replace or remove.
- **Videos:** 8 YouTube embeds removed (old UI), 5 kept unverified (QUESTIONS.md §4).
- **Deferred:** live re-checks listed in QUESTIONS.md §3; plugin bugs to report in §1.

## Baseline: plugin memory initialised (October 29, 2026)
- **Source:** free `ninja-tables-dev` branch `redesign` @ `f0b7813e` (header 5.2.18, latest tag `v5.2.18`); Pro folder 5.2.18.
- **Docs state:** commit `200bce7` "Rewrite docs for the redesigned Ninja Tables admin UI" (branch `ninjatable-new-ui`). Every page was rewritten for the new admin UI by 6 writers following `.claude/redesign-audit/WRITING-BRIEF.md`; audit notes are in `.claude/redesign-audit/`.
- **Tooling added:** plugin memory (this folder), `scripts/plugin/*`, the screenshot runner `scripts/screenshots/` (ported from FluentCart, `npm run shots`), the `ninja-tables-screenshotter` subagent (Sonnet), `scripts/qa/diff-build.mjs`, and the skills `ninja-tables-code-to-docs`, `ninja-tables-doc-writer`, the four page-type specialists, `ninja-tables-doc-screenshots`, `ninja-tables-featured-images`, `ninja-tables-deployment`.
- **Demo data:** `scripts/demo-data/seed.sh` seeded 9 tables (~2,700 rows) + 5 pages on cart.local (meta `_nt_demo_seed`). DB backup before seeding: `~/Local Sites/cart/backups/before-demo-seed-20261029-1837.sql`.
- **Screenshot plans:** `table-rendering-settings.json`, `tools-and-settings.json` (both verified as previews only; nothing written to `public/images/` yet).
- **Open questions carried forward:**
  - Most screenshots still show the pre-redesign UI (the rewrite kept old image lines "to be retaken"). The retake queue is `.claude/SCREENSHOT-TODO.md`.
  - The Charts admin, licensing and a few Pro-only screens have not yet been checked against the docs page by page. The `ninja-charts/` pages were not rewritten in the redesign pass (old voice, `> [!Tip]` callouts).
  - Undocumented (from CATALOG `## Gaps`): first-run setup wizard + Getting started checklist (`components/onboarding/OnboardingWizard.vue`, `GettingStarted.vue`); the "What moved" modal and welcome banner; which engines support front-end editing and manual row sort (Pro adds DataTables support); no changelog entry yet for the redesign (HEAD is `v5.2.18-147-gf0b7813e`).
  - Product issues to keep out of the docs until fixed (from the audits): Remote CSV/JSON tile cannot read JSON; no "Chart option on every table"; WP Posts create hint points to a Columns tab that no longer exists; `{current_user_role}` blanks the whole string for logged-out visitors.
