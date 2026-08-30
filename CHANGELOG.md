# Changelog

## 2026-08-30 — Consolidated back into a single README.md

- Merged `curriculum/00-overview.md` through `curriculum/05-phase-5-languages-distributed-and-oscp.md`, `curriculum/resources.md`, and `curriculum/tracker.md` back into one `README.md`, per request — one file instead of eight.
- Converted all cross-file relative links (`curriculum/0X-....md#anchor`) into same-file anchor links (`#anchor`); anchors unchanged so no link text was lost.
- Removed the `curriculum/` directory entirely.
- Updated `CONTRIBUTING.md` references from `curriculum/*.md` paths to `README.md` anchors.

## 2026-08-30 — Full curriculum rewrite, synced from RH1.md master

- Replaced the previous Phase 0–4 curriculum (CS50/TCM/Brootware-based) with the current RH1 structure: 5 phases, 20 units (U1–U20), each mapped to a certification milestone (RHCSA → Security+ → eJPT → CySA+ → OSCP).
- Split the curriculum out of a single long README into `curriculum/00-overview.md` through `curriculum/05-phase-5-languages-distributed-and-oscp.md`, plus `curriculum/resources.md` and `curriculum/tracker.md`.
- Converted Obsidian `[[wikilink]]` prerequisite/cert-mapping references into GitHub-relative Markdown links with matching heading anchors.
- Rewrote README.md as a navigation entry point with the philosophy, phase table, verified certification facts, and links into the detailed curriculum files.
- Added LICENSE (MIT), CONTRIBUTING.md, and this CHANGELOG.md.
- Repository prepared for rename from `cybersecurity-and-computer-science-curriculum` to `RH1_STUDY`.

## Earlier history

- Initial commit, first full CS + Cybersecurity curriculum draft, and subsequent curriculum updates — see `git log` for the pre-rewrite history.
