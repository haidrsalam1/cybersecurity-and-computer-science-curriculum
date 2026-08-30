# Curriculum Overview

## Philosophy of the merge

This curriculum treats **Teach Yourself CS (TYCS)** as the backbone: its nine subjects, chosen books, and order are the default. **OSSU** is used surgically — only where TYCS is thin or silent (calculus, linear algebra, extra math). The **Cybersecurity Mastery Roadmap** is not a separate program; every security unit is chained to the CS unit that makes it comprehensible. You never reverse-engineer a binary before you understand computer architecture and C; you never attack a web app before you understand networking; you never break crypto before the math unit.

The point is not to collect certs — it is to build the Type-1-engineer foundations TYCS describes, and let the certs (RHCSA → Security+ → eJPT → CySA+ → OSCP) fall out as milestones that prove the underlying knowledge.

## CS / Security split by phase

| Phase | CS + Math | Security | Rationale |
|---|---|---|---|
| 1 Foundations & Linux | 60% | 40% | Build programming + discrete math while Linux/RHCSA leverages your existing terminal skill |
| 2 Machines & Security+ | 60% | 40% | Architecture + math underpin crypto and Security+ |
| 3 Algorithms, Networks & eJPT | 50% | 50% | Networking unlocks web + network exploitation |
| 4 OS, DB & CySA+ | 45% | 55% | OS unlocks malware analysis; shift toward blue team |
| 5 Languages, Distributed & OSCP | 40% | 60% | Architecture+OS+C unlock binary exploitation and OSCP |

## Phase list

1. **Phase 1 — Foundations & Linux (→ RHCSA)** — [details](01-phase-1-foundations-and-linux.md)
2. **Phase 2 — Machines & Security+ (→ Security+ SY0-701)** — [details](02-phase-2-machines-and-security-plus.md)
3. **Phase 3 — Algorithms, Networks & Junior Pentest (→ eJPT)** — [details](03-phase-3-algorithms-networks-and-ejpt.md)
4. **Phase 4 — Operating Systems, Databases & Blue Team (→ CySA+)** — [details](04-phase-4-os-databases-and-cysa.md)
5. **Phase 5 — Languages, Distributed Systems & Offensive Mastery (→ OSCP)** — [details](05-phase-5-languages-distributed-and-oscp.md)

## Realistic total-time estimate

Your pace: ~2–3 h weekdays + ~5 h/weekend ≈ **20–25 h/week** (plan ~22 h/week average; ~11 h/week per track when two tracks run in parallel).

Total workload across all 20 units ≈ **2,200–2,600 hours**. At ~22 h/week of effective study, that is ~100–120 weeks of pure study; with cert cram periods, review, and normal life gaps, budget **~3 years (roughly 150 calendar weeks)** end to end. RHCSA is reachable in ~4–5 months; Security+ by ~month 12; eJPT ~month 18–20; CySA+ ~month 26; OSCP toward the end of year 3.

## Weekly schedule template

| Day | Hours | Block A (CS/Math) | Block B (Security) |
|---|---|---|---|
| Mon | 2–3 | Primary CS reading + exercises | — |
| Tue | 2–3 | — | Security unit lab |
| Wed | 2–3 | CS video lecture + notes | — |
| Thu | 2–3 | — | Security reading / cert videos |
| Fri | 2–3 | Catch-up / spaced review (Anki) | — |
| Sat | ~5 | 2.5 h CS project work | 2.5 h security lab / CTF |
| Sun | ~5 | 2.5 h CS project work | 2.5 h security lab / write-ups |

Rule of thumb: alternate tracks day-to-day so you always have one "reading" day and one "hands-on" day per track per week. One Obsidian note per unit, backlinked to prerequisites.

## Deduplication table

| Topic | Winning resource | Source it came from | What was dropped and why |
|---|---|---|---|
| Programming | *Structure and Interpretation of Computer Programs* (Abelson & Sussman) | TYCS | OSSU's *Systematic Program Design* (Racket) dropped — SICP is the TYCS spine and you've already started it |
| Discrete math | *Mathematics for Computer Science* / MIT 6.042J | TYCS + OSSU (same pick) | Lovász lecture notes kept as alternative only |
| Calculus | MITx 18.01 Calculus 1A–1C | OSSU | TYCS omits calculus; no conflict |
| Linear algebra | 3Blue1Brown *Essence of Linear Algebra* → Strang 18.06 | TYCS + OSSU (same) | Duplicate OSSU/TYCS listings merged into one unit |
| Computer architecture | Nand2Tetris → *Computer Systems: A Programmer's Perspective* (Bryant & O'Hallaron) | TYCS (+ cyber roadmap lists CS:APP) | Cyber roadmap's Tanenbaum/Silberschatz dropped here (they belong to OS); OSSU Nand2Tetris folded in |
| Algorithms | *The Algorithm Design Manual* (Skiena) | TYCS | OSSU's Roughgarden kept as alternative, not duplicated |
| Networking | *Computer Networking: A Top-Down Approach* (Kurose & Ross) + Stanford CS144 | All three sources | Cyber roadmap's Practical Networking / Cisco Packet Tracer folded in as optional labs |
| Operating systems | *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau) | TYCS + OSSU + cyber (all cite OSTEP) | Tanenbaum *Modern OS* and Silberschatz *Dinosaur* dropped to alternatives; MIT 6.1810/xv6 folded in as the lab |
| Databases | Berkeley CS186 + *Readings in Database Systems* ("Red Book") | TYCS | OSSU's Stanford mini-courses dropped to alternatives (TYCS path is more cohesive) |
| Languages & compilers | *Crafting Interpreters* (Nystrom) | TYCS | OSSU/Stanford Aiken compilers course kept as alternative |
| Distributed systems | *Designing Data-Intensive Applications* (Kleppmann) + MIT 6.824 | TYCS | No dupes |
| CS tooling (shell/git/vim) | MIT *The Missing Semester of Your CS Education* | OSSU | Cyber roadmap's scattered Linux CLI tutorials folded in |
| Linux administration | RHCSA path (van Vugt / Red Hat objectives) | Cyber roadmap (feeds RHCSA) | Generic "Linux Fundamentals" Udemy links dropped — not academically serious |
| Cryptography | Dan Boneh *Cryptography I* + *Serious Cryptography* (Aumasson) | Cyber roadmap | Khan Academy / "Crypto for Dummies" dropped; Cryptopals kept as practice |
| Security fundamentals | Professor Messer Security+ (maps to cert) | Cyber roadmap + OSSU core security | OSSU's RIT Cybersecurity Fundamentals kept as alternative |
| Web security | PortSwigger Web Security Academy + *The Web Application Hacker's Handbook* | Cyber roadmap | Bootcamp/listicle links dropped |
| Malware analysis | *Practical Malware Analysis* (Sikorski & Honig) | Cyber roadmap | "Malware Analysis Tutorials" blog dropped — not rigorous |
| Binary exploitation | pwn.college (ASU) | Cyber roadmap | YouTube one-offs dropped to alternatives |

## Dependency graph

```mermaid
graph TD
  U1[U1 Programming/SICP - CS] --> U9[U9 Algorithms - CS]
  U2[U2 Discrete Math - MATH] --> U9
  U2 --> U8[U8 Applied Cryptography - SEC]
  U6[U6 Calculus & Linear Algebra - MATH] --> U8
  U3[U3 Linux & RHCSA - SEC] --> U12[U12 Network Pentest/eJPT - SEC]
  U3 --> U16[U16 SOC/CySA+ - SEC]
  U4[U4 Security First Principles - SEC] --> U7[U7 Security+ - SEC]
  U5[U5 Computer Architecture - CS] --> U13[U13 Operating Systems - CS]
  U5 --> U14[U14 Databases - CS]
  U5 --> U19[U19 Binary Exploitation - SEC]
  U5 --> U15[U15 Malware/RE - SEC]
  U8 --> U7
  U7 --> U12
  U10[U10 Networking - CS] --> U11[U11 Web Exploitation - SEC]
  U10 --> U12
  U10 --> U18[U18 Distributed Systems - CS]
  U13 --> U15
  U13 --> U18
  U13 --> U19
  U9 --> U17[U17 Languages & Compilers - CS]
  U11 --> U16
  U12 --> U16
  U15 --> U20[U20 OSCP - SEC]
  U19 --> U20
  U16 --> U20
```

---

[← Back to README](../README.md) · [Phase 1 →](01-phase-1-foundations-and-linux.md) · [Resources](resources.md) · [Progress Tracker](tracker.md)
