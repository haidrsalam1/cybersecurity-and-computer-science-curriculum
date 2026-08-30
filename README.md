![Last commit](https://img.shields.io/github/last-commit/haidrsalam1/RH1_STUDY) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square) ![Status](https://img.shields.io/badge/status-active-brightgreen?style=flat-square)

# RH1_STUDY

> A structured, self-taught **Computer Science + Cybersecurity** curriculum — studied as two parallel tracks, chained together on purpose, with certifications (**RHCSA → Security+ → eJPT → CySA+ → OSCP**) as milestones rather than the goal.

This repository is the public mirror of **RH1**, a personal curriculum maintained in Obsidian. It merges three sources into one coherent plan:

- **[Teach Yourself CS (TYCS)](https://teachyourselfcs.com/)** — the backbone. Its nine subjects, book choices, and ordering are the default.
- **[OSSU](https://github.com/ossu/computer-science)** — used surgically, only where TYCS is thin (calculus, linear algebra, extra electives).
- **The Cybersecurity Mastery Roadmap** — not a separate program. Every security unit is chained to the CS unit that makes it comprehensible: you don't reverse-engineer a binary before computer architecture, attack a web app before networking, or break crypto before the math unit.

---

## Overview

The goal is not to collect certificates. It's to build the "Type-1 engineer" foundations TYCS describes, and let the certs fall out as milestones that prove the knowledge is real — not the other way around.

| | |
|---|---|
| **Tracks** | Computer Science + Math, and Cybersecurity, run in parallel every week |
| **Phases** | 5, each ending in a certification target |
| **Units** | 20 (U1–U20), each with a primary resource, alternatives, and a done-when bar |
| **Total workload** | ~2,200–2,600 hours (~3 years at ~22 h/week) |
| **Certification path** | RHCSA → Security+ → eJPT → CySA+ → OSCP |

## Philosophy

CS theory without hands-on security work stays abstract. Security work without CS foundations turns into memorizing tool syntax. This curriculum forces both:

- You never reverse-engineer a binary before understanding computer architecture and C.
- You never attack a web app before understanding networking.
- You never break cryptography before the math unit.

Each unit lists a **primary resource** (the one you actually work through), **alternatives** (pick one if the primary doesn't click), and a **DONE WHEN** bar — a concrete, checkable definition of completion, not "watched the videos."

## Curriculum structure

| Phase | Focus | CS/Math : Security | Certification target | Details |
|---|---|---|---|---|
| 1 | Foundations & Linux | 60 : 40 | RHCSA (EX200) | [curriculum/01-phase-1-foundations-and-linux.md](curriculum/01-phase-1-foundations-and-linux.md) |
| 2 | Machines & Security+ | 60 : 40 | Security+ (SY0-701) | [curriculum/02-phase-2-machines-and-security-plus.md](curriculum/02-phase-2-machines-and-security-plus.md) |
| 3 | Algorithms, Networks & Junior Pentest | 50 : 50 | eJPT | [curriculum/03-phase-3-algorithms-networks-and-ejpt.md](curriculum/03-phase-3-algorithms-networks-and-ejpt.md) |
| 4 | OS, Databases & Blue Team | 45 : 55 | CySA+ (CS0-003) | [curriculum/04-phase-4-os-databases-and-cysa.md](curriculum/04-phase-4-os-databases-and-cysa.md) |
| 5 | Languages, Distributed Systems & Offensive Mastery | 40 : 60 | OSCP | [curriculum/05-phase-5-languages-distributed-and-oscp.md](curriculum/05-phase-5-languages-distributed-and-oscp.md) |

Full philosophy, the CS/Security time split, the deduplication table (which resource won when TYCS/OSSU/the security roadmap overlapped, and why), and the unit dependency graph live in **[curriculum/00-overview.md](curriculum/00-overview.md)**.

<details>
<summary><strong>Full 20-unit list</strong></summary>

| Unit | Track | Phase |
|---|---|---|
| U1 — Programming (SICP Mastery) | CS | 1 |
| U2 — Discrete Mathematics | Math | 1 |
| U3 — Linux Fundamentals and RHCSA | Security | 1 |
| U4 — Security First Principles | Security | 1 |
| U5 — Computer Architecture | CS | 2 |
| U6 — Calculus and Linear Algebra | Math | 2 |
| U7 — CompTIA Security+ (SY0-701) | Security | 2 |
| U8 — Applied Cryptography | Security | 2 |
| U9 — Algorithms and Data Structures | CS | 3 |
| U10 — Computer Networking | CS | 3 |
| U11 — Web Exploitation | Security | 3 |
| U12 — Network Pentesting and eJPT | Security | 3 |
| U13 — Operating Systems | CS | 4 |
| U14 — Databases | CS | 4 |
| U15 — Malware Analysis and Reverse Engineering | Security | 4 |
| U16 — SOC and Blue Team (CySA+) | Security | 4 |
| U17 — Languages and Compilers | CS | 5 |
| U18 — Distributed Systems | CS | 5 |
| U19 — Binary Exploitation | Security | 5 |
| U20 — OSCP (PEN-200) | Security | 5 |

</details>

## Time investment

Planning pace is **~20–25 h/week** (~2–3 h weekdays + ~5 h/weekend), split roughly in half between the CS and Security tracks. See the [weekly schedule template](curriculum/00-overview.md#weekly-schedule-template) for the day-by-day breakdown.

| Milestone | Rough timeline |
|---|---|
| RHCSA | ~month 4–5 |
| Security+ | ~month 12 |
| eJPT | ~month 18–20 |
| CySA+ | ~month 26 |
| OSCP | end of year 3 |

## How to use this curriculum

1. Start at **[curriculum/00-overview.md](curriculum/00-overview.md)** for the philosophy, phase split, and dependency graph.
2. Work Phase 1 → 5 in order; within a phase, the CS/Math and Security units run in parallel, not sequentially.
3. Each unit's **Prerequisites** line links to the units it depends on — follow those links before starting a unit out of order.
4. Hit the **DONE WHEN** bar before moving on. It exists so you've actually learned the material, not just watched it.
5. Track progress in **[curriculum/tracker.md](curriculum/tracker.md)**, which also holds the staged rollout plan and the thresholds that should make you slow down or switch strategy (e.g. cert practice scores stalling below 75% for three weeks).
6. Use **[curriculum/resources.md](curriculum/resources.md)** as the master shopping list — every book, course, and platform referenced anywhere in the curriculum, grouped by subject.

## Prerequisites

- Basic programming experience in any language.
- A machine that can run a VM (8 GB+ RAM recommended) for the Linux/RHCSA and security lab work.
- CS50 and SICP Ch. 1 already completed (Unit 1 picks up from there).

## Study methodology

- **Two tracks, every week.** CS/Math and Security run in parallel, not back-to-back — this is what makes the security work land instead of becoming tool-syntax memorization.
- **Primary resource first.** Only reach for an alternative if the primary genuinely isn't working for you.
- **DONE WHEN, not "watched it."** Every unit's completion bar is a concrete artifact or score, not a checkbox for consuming content.
- **Certs are proof, not the goal.** Book a cert once your self-assessed readiness bar (stated per unit) is met — not on a calendar deadline.
- **Re-verify cert logistics before booking.** Exam codes, durations, and prices drift; see the [Caveats](curriculum/tracker.md#caveats) section in the tracker.

### Verified certification facts

> Confirm all of these at booking time — they were last verified in August 2026, and some figures vary by source.

- **RHCSA (EX200)** — now based on RHEL 10; ~$500; pass 210/300 (70%); valid 3 years. Duration reported inconsistently across 2026 sources (150 vs 180 minutes) — verify on your scheduling page.
- **CompTIA Security+ (SY0-701)** — $425; max 90 questions / 90 minutes; pass 750/900; valid 3 years. CompTIA estimates retirement around 2026 — verify SY0-701 is still current before booking.
- **eJPT (INE Security)** — $249 standalone voucher; 48-hour hands-on; 35 questions; 70% pass; one free retake; valid 3 years from issue (not lifetime).
- **CompTIA CySA+ (CS0-003)** — $425; max 85 questions / 165 minutes; pass 750/900.
- **OSCP / PEN-200 (OffSec)** — bundle $1,749 (90-day labs + 1 attempt), or Learn One $2,749/yr; exam 23h45m; 70/100 to pass. Passing awards both OSCP (lifetime) and OSCP+ (3-year, renewable).
- **Free lab platforms:** PortSwigger Web Security Academy, OverTheWire, picoCTF/picoGym, and pwn.college are all free. TryHackMe's free tier plus ~$10.50–16.99/mo premium; Hack The Box Academy ~$8/mo student.

## Progress tracking

[curriculum/tracker.md](curriculum/tracker.md) holds the phase-by-phase checklist, the staged rollout plan with advance-when criteria, cost-staging guidance, and the caveats that could change the plan (cert version drift, RHEL version changes, etc.).

## Resources

[curriculum/resources.md](curriculum/resources.md) is the master resource index — every book, video course, and lab platform referenced across all five phases, grouped by subject area, each flagged free or paid.

## Obsidian compatibility

RH1 originates from an Obsidian vault. The `curriculum/` files use standard GitHub-flavored Markdown so they render correctly on GitHub; cross-unit references are plain relative Markdown links rather than Obsidian's `[[wikilink]]` syntax, since GitHub doesn't resolve those. If you clone this repo into an Obsidian vault, Obsidian will still render the Markdown links as clickable links — you just won't get Obsidian's backlink graph unless you convert them back to `[[wikilinks]]` locally.

## Contributing

This is a personal, self-directed curriculum, not a community-maintained "awesome list" — curriculum decisions (what's the primary resource vs. an alternative, sequencing, cert targets) are made against the private master notes in Obsidian and reflected here afterward. That said:

- **Dead links, factual errors, or outdated cert logistics:** open an issue or PR — genuinely useful.
- **"Add resource X" suggestions:** open an issue with the case for it; it may end up as a listed alternative rather than the primary resource.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

The curriculum text in this repository is licensed under the [MIT License](LICENSE). The linked third-party books, courses, and platforms remain under their own respective licenses/terms.

---

_Curriculum sources: [Teach Yourself CS](https://teachyourselfcs.com/) · [OSSU / computer-science](https://github.com/ossu/computer-science) · the Cybersecurity Mastery Roadmap_
