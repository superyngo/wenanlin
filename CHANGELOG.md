# Changelog

All notable changes to this project are documented here.

## [Unreleased]

### 2026-12-31

- feat: list only shared tags in the productions filter
  - A tag on a single production no longer gets a filter button; the cards still show every tag
  - Record in the backlog why the `taganize-design` model is not adopted, and when to look again
- docs: update the path tag on the wenmarks page
  - Write it as `/dev/web`, the form wenmarks 0.4.0 uses

### 2026-12-30

- feat: refresh productions and fetch release versions at build
  - Add production pages for tagy, wenmarks and wensdev
  - Update the wenget, confy, wappman, agm, wedi and wenv pages to their latest releases
  - Fix install commands that failed: the gist scripts are `gpinstaller.*`, and sshi and wenv install from Git, not crates.io
  - Fetch the latest release tag at build; the frontmatter version is now the fallback
  - Feature confy, tagy and wenmarks on the home page; mention web apps on the About page
- docs: update to repo-guides 5.13.0 (instructions v10: the pins name the pace the owner may set, `conduct.pace`; no new MUST; new SHOULD `docs.working-preferences`, `conduct.pace`)

### 2026-12-29

- docs: update to repo-guides 5.11.0 (version stamps only; no new MUST, no template hunk applies; new SHOULD `conduct.route-work`)

### 2026-12-26

- docs: update to repo-guides 5.7.1 (version stamps only; `docs.rewrite-compare` and `docs.adapted-source` apply to later changes)
- docs: update to repo-guides 5.6.1 (instructions v9): facts about the host or another repo are found through the host index

### 2026-12-25

- docs: re-pin to repo-guides 5.4.0 (instructions v8): the `conduct.approve-change` pin exempts the in-repo records `conduct.record-now` requires; no new MUST, no hunk skipped
- docs: say in the README why the Web Analytics script must stay

### 2026-12-17

- docs: re-pin to repo-guides 5.2.0 (5.1.2 nest-only, 5.1.3 work-only, 5.2.0 new SHOULDs conduct.sync-on-touch/conduct.backup-ledger — none apply here): no new MUST, no template change, instructions stays v7

### 2026-12-16

- docs: re-pin to repo-guides 5.1.1 (5.1.0 new SHOULDs docs.backlog-archive/docs.changelog-window/docs.summary-line; 5.1.1 a procedure wording fix): no new MUST, instructions stays v7; no BACKLOG.md; no releases, so days before 2026-09-17 moved verbatim to docs/reference/changelog/2026.md

### 2026-12-11

- docs: re-pin to repo-guides 5.0.0 (instructions v7; 5.0.0 changes only the work profile): CONTEXT gains `VCS: git`. Skipped instructions v7 hunks: H1 (work MUST rules in the precedence line), H2/H3 (`VCS: none` readings)

### 2026-12-10

- docs: adopt repo-guides 4.0.0, replacing the frozen repo-docs: `Guide:` line in `CONTEXT.md`; new `AGENTS.md` (instructions template v6) pins every MUST conduct rule of the dev profile; ADR 0001's language exception becomes `Overrides: docs.language` (`docs/spec/2026-06-03-studio-website.md` stays in Chinese as written); `CLAUDE.md` is the single line `@AGENTS.md`

### 2026-11-20 — Adopt repo-docs layout

- Add `CONTEXT.md` (`Profile: dev`), `docs/reference/glossary.md`, folder README indexes, `docs/plan/BACKLOG.md`, and ADR 0001 (Chinese spec kept as written).
- Move `docs/superpowers/specs/2026-06-03-studio-website-design.md` → `docs/spec/2026-06-03-studio-website.md` and `docs/superpowers/plans/2026-06-03-studio-website.md` → `docs/plan/2026-06-03-studio-website.md`; add `Status: Shipped (2026-06-04)` to both.
- Rename the `## Unreleased` heading to `## [Unreleased]`; replace the stale README post-setup checklist with a Configuration section; gitignore `docs/tmp/*-scratch/`.

Older days (before 2026-09-17): [docs/reference/changelog/2026.md](docs/reference/changelog/2026.md).
