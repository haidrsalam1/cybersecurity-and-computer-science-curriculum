# Changelog

## 2026-08-30 — Full curriculum re-architecture: 5 phases / 20 units → 17 stages (S0–S16)

Synced from a new master `RH1.md`, which independently re-audited and rebuilt the curriculum from scratch (merging **Teach Yourself CS** with the **Cybersecurity Mastery Roadmap**) rather than incrementally editing the prior structure. This is a structural rewrite, not a content patch.

**Structural changes:**
- Replaced the 5-phase, 20-unit (U1–U20) structure, explicitly organized around the 5-cert chain, with a 17-stage (S0–S16) structure organized around a dependency graph and a target career (Security Engineer), with certs mapped onto stages rather than defining the phases.
- **Dropped OSSU** as a curriculum source — the new master curriculum draws only on TYCS and the Cybersecurity Mastery Roadmap; OSSU is no longer referenced anywhere.
- **Merged units that were previously split:** old U1 (Programming) + U9 (Algorithms) → new S1; old U3 (Linux/RHCSA) + U13 (Operating Systems) → new S4; old U4 (Security First Principles) + part of U7 (Security+) → new S10 (Cybersecurity Core).
- **Added three stages with no prior equivalent:** S9 (Software Engineering + Secure Development — CI/CD, SAST/DAST, supply-chain security), S14 (Cloud + Containers — CloudGoat, Kubernetes Goat, IAM), and S16 (Specialization — 11 named career tracks with required-stage mappings).
- **Demoted Distributed Systems (old U18, DDIA) and Languages/Compilers (old U17, Crafting Interpreters) to electives** — not numbered stages, slotted in only if career direction pulls that way. This was an explicit, documented curriculum decision in the new master file, not an omission.
- Reduced sustainable pace assumption from ~20–25 h/week to ~12–15 h/week (evening-learner budget) and total workload guidance from ~2,200–2,600h to ~2,900h (Normal track), with new Fast (~1,900h) and Deep (~4,500h) track variants.
- Added a full career-mapping table (13 roles, each with required/optional stages and expected portfolio proof) and a specialization-track table, both new.
- Added a gap-analysis section listing topics neither source curriculum covered well (threat modeling, detection engineering, DevSecOps/supply-chain, container security, systems-level Linux security) and where each was added.

**Resource/fact corrections found during this sync's research pass (see Verified certification facts):**
- **CompTIA CySA+ CS0-003 retired June 23, 2026 and was replaced by CS0-004** (v4) — every CySA+ reference in the repo updated to the current exam code; format (85Q/165min, 750/900 pass) unchanged.
- CompTIA raised the Security+ (SY0-701) exam price from $425 to $439, effective June 1, 2026.
- *Computer Networking: A Top-Down Approach* updated 8th ed. (2020) → 9th ed. (2025).
- *Designing Data-Intensive Applications* updated 1st ed. → 2nd ed. (Kleppmann & Riccomini, 2026).
- MIT 6.1810 xv6-lab link updated from the 2024 offering to the current 2025 offering.
- Noted (not yet independently re-confirmed): MIT 6.858 renumbered to 6.5660; LetsDefend acquired by Hack The Box (Sept 2025); HTB retired its old VIP tier for VIP+ (Oct 2025); Ross Anderson's *Security Engineering* 3e is fully free (no embargo remaining).

**Preserved:** README structure conventions (badges, TOC, mermaid dependency graph, `<details>` collapsibles, progress tracker, Obsidian-compatibility note), LICENSE, and the overall personal-curriculum tone of CONTRIBUTING.md (updated only to replace "phase/unit" language with "stage").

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
