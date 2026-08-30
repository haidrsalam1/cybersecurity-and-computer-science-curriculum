![Last commit](https://img.shields.io/github/last-commit/haidrsalam1/RH1_STUDY) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square) ![Status](https://img.shields.io/badge/status-active-brightgreen?style=flat-square)

# RH1_STUDY

> A structured, self-taught **Computer Science + Cybersecurity** curriculum — studied as two parallel tracks, chained together on purpose, with certifications (**RHCSA → Security+ → eJPT → CySA+ → OSCP**) as milestones rather than the goal.

This repository is the public mirror of **RH1**, a personal curriculum maintained in Obsidian. It merges three sources into one coherent plan:

- **[Teach Yourself CS (TYCS)](https://teachyourselfcs.com/)** — the backbone. Its nine subjects, book choices, and ordering are the default.
- **[OSSU](https://github.com/ossu/computer-science)** — used surgically, only where TYCS is thin (calculus, linear algebra, extra electives).
- **The Cybersecurity Mastery Roadmap** — not a separate program. Every security unit is chained to the CS unit that makes it comprehensible: you don't reverse-engineer a binary before computer architecture, attack a web app before networking, or break crypto before the math unit.

Everything — philosophy, all 20 units, the resource index, and the progress tracker — lives in this one file.

---

## Table of contents

- [Overview](#overview)
- [Philosophy](#philosophy)
- [Curriculum structure](#curriculum-structure)
- [Full unit list](#full-unit-list)
- [CS and Security split by phase](#cs-and-security-split-by-phase)
- [Weekly schedule template](#weekly-schedule-template)
- [Deduplication table](#deduplication-table)
- [Dependency graph](#dependency-graph)
- [Phase 1: Foundations and Linux](#phase-1-foundations-and-linux) (→ RHCSA)
- [Phase 2: Machines and Security Fundamentals](#phase-2-machines-and-security-fundamentals) (→ Security+ SY0-701)
- [Phase 3: Algorithms, Networks and Junior Pentest](#phase-3-algorithms-networks-and-junior-pentest) (→ eJPT)
- [Phase 4: Operating Systems, Databases and Blue Team](#phase-4-operating-systems-databases-and-blue-team) (→ CySA+)
- [Phase 5: Languages, Distributed Systems and Offensive Mastery](#phase-5-languages-distributed-systems-and-offensive-mastery) (→ OSCP)
- [Time investment and milestones](#time-investment-and-milestones)
- [How to use this curriculum](#how-to-use-this-curriculum)
- [Prerequisites](#prerequisites)
- [Study methodology](#study-methodology)
- [Verified certification facts](#verified-certification-facts)
- [Progress tracker](#progress-tracker)
- [Master resource index](#master-resource-index)
- [Obsidian compatibility](#obsidian-compatibility)
- [Contributing](#contributing)
- [License](#license)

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

**Teach Yourself CS (TYCS)** is the backbone: its nine subjects, chosen books, and order are the default. **OSSU** is used surgically — only where TYCS is thin or silent (calculus, linear algebra, extra math). The **Cybersecurity Mastery Roadmap** is not a separate program; every security unit is chained to the CS unit that makes it comprehensible.

## Curriculum structure

| Phase | Focus | CS/Math : Security | Certification target | Jump to |
|---|---|---|---|---|
| 1 | Foundations & Linux | 60 : 40 | RHCSA (EX200) | [Phase 1](#phase-1-foundations-and-linux) |
| 2 | Machines & Security+ | 60 : 40 | Security+ (SY0-701) | [Phase 2](#phase-2-machines-and-security-fundamentals) |
| 3 | Algorithms, Networks & Junior Pentest | 50 : 50 | eJPT | [Phase 3](#phase-3-algorithms-networks-and-junior-pentest) |
| 4 | OS, Databases & Blue Team | 45 : 55 | CySA+ (CS0-003) | [Phase 4](#phase-4-operating-systems-databases-and-blue-team) |
| 5 | Languages, Distributed Systems & Offensive Mastery | 40 : 60 | OSCP | [Phase 5](#phase-5-languages-distributed-systems-and-offensive-mastery) |

<details>
<summary><strong>Full unit list</strong></summary>

<a id="full-unit-list"></a>

| Unit | Track | Phase |
|---|---|---|
| [U1 — Programming (SICP Mastery)](#u1-programming-sicp-mastery) | CS | 1 |
| [U2 — Discrete Mathematics](#u2-discrete-mathematics) | Math | 1 |
| [U3 — Linux Fundamentals and RHCSA](#u3-linux-fundamentals-and-rhcsa) | Security | 1 |
| [U4 — Security First Principles](#u4-security-first-principles) | Security | 1 |
| [U5 — Computer Architecture](#u5-computer-architecture) | CS | 2 |
| [U6 — Calculus and Linear Algebra](#u6-calculus-and-linear-algebra) | Math | 2 |
| [U7 — CompTIA Security+ (SY0-701)](#u7-comptia-security-sy0-701) | Security | 2 |
| [U8 — Applied Cryptography](#u8-applied-cryptography) | Security | 2 |
| [U9 — Algorithms and Data Structures](#u9-algorithms-and-data-structures) | CS | 3 |
| [U10 — Computer Networking](#u10-computer-networking) | CS | 3 |
| [U11 — Web Exploitation](#u11-web-exploitation) | Security | 3 |
| [U12 — Network Pentesting and eJPT](#u12-network-pentesting-and-ejpt) | Security | 3 |
| [U13 — Operating Systems](#u13-operating-systems) | CS | 4 |
| [U14 — Databases](#u14-databases) | CS | 4 |
| [U15 — Malware Analysis and Reverse Engineering](#u15-malware-analysis-and-reverse-engineering) | Security | 4 |
| [U16 — SOC and Blue Team (CySA+)](#u16-soc-and-blue-team-cysa) | Security | 4 |
| [U17 — Languages and Compilers](#u17-languages-and-compilers) | CS | 5 |
| [U18 — Distributed Systems](#u18-distributed-systems) | CS | 5 |
| [U19 — Binary Exploitation](#u19-binary-exploitation) | Security | 5 |
| [U20 — OSCP (PEN-200)](#u20-oscp-pen-200) | Security | 5 |

</details>

## CS and Security split by phase

| Phase | CS + Math | Security | Rationale |
|---|---|---|---|
| 1 Foundations & Linux | 60% | 40% | Build programming + discrete math while Linux/RHCSA leverages your existing terminal skill |
| 2 Machines & Security+ | 60% | 40% | Architecture + math underpin crypto and Security+ |
| 3 Algorithms, Networks & eJPT | 50% | 50% | Networking unlocks web + network exploitation |
| 4 OS, DB & CySA+ | 45% | 55% | OS unlocks malware analysis; shift toward blue team |
| 5 Languages, Distributed & OSCP | 40% | 60% | Architecture+OS+C unlock binary exploitation and OSCP |

## Weekly schedule template

Planning pace is **~20–25 h/week** (~2–3 h weekdays + ~5 h/weekend), split roughly in half between the CS and Security tracks.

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

How overlapping resources across TYCS, OSSU, and the Cybersecurity Mastery Roadmap were resolved to a single primary pick per topic.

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

The hard prerequisite constraints across all 20 units:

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

## Phase 1: Foundations and Linux

**→ RHCSA (EX200)**

### U1: Programming (SICP Mastery)

- **Goal:** Rewire how you think about programs — recursion, higher-order functions, abstraction, and interpreters — by finishing SICP.
- **Track:** [CS]
- **Prerequisites:** none (you've finished CS50 and SICP Ch.1)
- **Primary resource:** *Structure and Interpretation of Computer Programs*, 2nd edition (1996), by Harold Abelson and Gerald Jay Sussman with Julie Sussman — free HTML: https://sarabander.github.io/sicp/html/index.xhtml
- **Video lectures:** Brian Harvey's Berkeley CS 61A SICP lectures — https://archive.org/details/ucberkeley-webcast-PL3E89002AA9B9879E
- **Practice:** Complete exercises for Ch.2–3 (symbolic algebra / generic-operations systems, digital-circuit simulator, stream exercises 3.50–3.82); then ~30 problems on the Exercism Scheme track — https://exercism.org/tracks/scheme
- **Alternatives:**
  1. *Composing Programs* by John DeNero (Python) — https://www.composingprograms.com/ — pick if Scheme fights you and you prefer Python.
  2. *How to Design Programs, 2nd ed.* by Matthias Felleisen, Robert Bruce Findler, Matthew Flatt, Shriram Krishnamurthi — https://htdp.org/ — pick for a more gradual, design-recipe approach.
  3. MIT 6.001 video lectures (Abelson & Sussman) — https://ocw.mit.edu/courses/6-001-structure-and-interpretation-of-computer-programs-spring-2005/ — pick for the original authors' delivery.
- **Estimated:** ~100 hours, ~9 weeks
- **DONE WHEN:** You've completed SICP through Ch.3 with a working metacircular-evaluator-ready mindset, submitted the Ch.2–3 exercise sets, plus 30 Exercism problems merged to your repo.
- **Cert mapping:** none directly (foundational).

### U2: Discrete Mathematics

- **Goal:** Build working fluency in logic, proofs, combinatorics, probability, set theory, graph theory, and number theory.
- **Track:** [MATH]
- **Prerequisites:** none
- **Primary resource:** *Mathematics for Computer Science* (2018 revision) by Eric Lehman, F. Thomson Leighton, and Albert R. Meyer — free PDF: https://courses.csail.mit.edu/6.042/spring18/mcs.pdf
- **Video lectures:** MIT 6.042J *Mathematics for Computer Science*, Fall 2010, Prof. F. Thomson (Tom) Leighton — https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/video_galleries/video-lectures/
- **Practice:** Work the 6.042J problem sets from the OCW course; verify against community solutions — https://github.com/spamegg1/Math-for-CS-solutions
- **Alternatives:**
  1. Discrete-math lecture notes by László Lovász — https://cims.nyu.edu/~regev/teaching/discrete_math_fall_2005/dmbook.pdf — pick for a gentler, more intuitive on-ramp.
  2. *Discrete Mathematics and Its Applications, 8th ed.* by Kenneth H. Rosen — pick for exhaustive worked examples and a standard textbook structure.
- **Estimated:** ~130 hours, ~12 weeks
- **DONE WHEN:** You can write clean induction and pigeonhole proofs and have completed the full 6.042J problem-set sequence.
- **Cert mapping:** underpins [U8: Applied Cryptography](#u8-applied-cryptography) → Security+ and OSCP crypto tasks.

### U3: Linux Fundamentals and RHCSA

- **Goal:** Turn your Arch daily-driver comfort into professional RHEL administration and pass the RHCSA.
- **Track:** [SECURITY]
- **Prerequisites:** none (leverages existing terminal/Git skill)
- **Primary resource:** *Red Hat RHCSA 10 Cert Guide: EX200* by Sander van Vugt, Pearson IT Certification, 2026 (ISBN-13 9780135576663) **[PAID, ~$44]** — https://www.pearsonitcertification.com/store/red-hat-rhcsa-10-cert-guide-ex200-9780135576663
  - **Free alternative:** the official **Red Hat EX200 exam objectives** (free to review) — https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam — paired with *The Linux Command Line, 2nd ed.* by William Shotts (free) — https://linuxcommand.org/tlcl.php
- **Video lectures:** free RHCSA lessons on Sander van Vugt's channel — https://www.youtube.com/playlist?list=PLC5eRS3MXpp-UH8wAJiouMThyhLgGHD3Y ; plus a full free RHCSA course by Paul Browning — https://www.youtube.com/watch?v=Qt7l-TFBMo4 (note: older RHEL version; treat as foundational)
- **Practice:** Build a free lab on your Arch host with QEMU/GNOME Boxes running **AlmaLinux 10** (https://almalinux.org/get-almalinux/) or **Rocky Linux 10** (https://rockylinux.org/download). Drill: LVM/Stratis storage, systemd units, SELinux contexts, firewalld, users/groups/sudo, scheduled tasks, tuning, Flatpak package mgmt, and fixing a broken boot. Also complete OverTheWire **Bandit** (levels 0–34) — https://overthewire.org/wargames/bandit/
- **Alternatives:**
  1. *RHCSA Red Hat Enterprise Linux 9 Certification Study Guide (Exam EX200), 8th ed.* by Michael H. Jang and Alessandro Orsaria, McGraw-Hill **[PAID]** — pick for a second explanatory voice and extra practice exams.
  2. Linux Journey (free) — https://linuxjourney.com/ — pick as a quick zero-to-competent refresher before the cert guide.
- **Estimated:** ~120 hours, ~11 weeks
- **DONE WHEN:** You pass a full timed self-built practice exam (all tasks persist after reboot) and then **pass RHCSA EX200** (210/300).
- **Cert mapping:** **RHCSA EX200** (whole unit). Also grounds Linux privilege-escalation work in [U12: Network Pentesting and eJPT](#u12-network-pentesting-and-ejpt) and [U20: OSCP (PEN-200)](#u20-oscp-pen-200).

### U4: Security First Principles

- **Goal:** Internalize CIA triad, threat modeling, access control, and security governance vocabulary before formal cert study.
- **Track:** [SECURITY]
- **Prerequisites:** none
- **Primary resource:** *Computer Security: Principles and Practice, 4th ed.* by William Stallings and Lawrie Brown **[PAID]** — free alternative: NIST Cybersecurity Framework (https://www.nist.gov/cyberframework) + OSSU's RIT *Cybersecurity Fundamentals* on edX (free to audit) — https://www.edx.org/learn/cybersecurity/rochester-institute-of-technology-cybersecurity-fundamentals
- **Video lectures:** RIT *Cybersecurity Fundamentals* (edX, audit free)
- **Practice:** Write a threat model and a one-page security policy for a fictional org; map a real breach (public post-mortem) to CIA failures.
- **Alternatives:**
  1. *Security Engineering, 3rd ed.* by Ross Anderson — https://www.cl.cam.ac.uk/~rja14/book.html (chapters free) — pick for depth and the definitive treatment.
  2. OWASP Threat Modeling — https://owasp.org/www-community/Threat_Modeling — pick for a practical, hands-on modeling method.
- **Estimated:** ~40 hours, ~4 weeks
- **DONE WHEN:** You produce a written threat model + security policy and can define all CIA/AAA terms from memory.
- **Cert mapping:** feeds directly into [U7: CompTIA Security+ (SY0-701)](#u7-comptia-security-sy0-701).

---

## Phase 2: Machines and Security Fundamentals

**→ Security+ (SY0-701)**

### U5: Computer Architecture

- **Goal:** Build a solid mental model of how a computer works from NAND gates up, then understand systems from a programmer's perspective (memory hierarchy, assembly, linking).
- **Track:** [CS]
- **Prerequisites:** [U1: Programming (SICP Mastery)](#u1-programming-sicp-mastery)
- **Primary resource:** *The Elements of Computing Systems, 2nd ed.* (2021) by Noam Nisan and Shimon Schocken (Nand2Tetris) — free materials: https://www.nand2tetris.org/ — then *Computer Systems: A Programmer's Perspective, 3rd ed.* (2015) by Randal E. Bryant and David R. O'Hallaron, chapters 1–6 — http://csapp.cs.cmu.edu/3e/home.html
- **Video lectures:** Berkeley CS 61C "Great Ideas in Computer Architecture" archived lectures — https://archive.org/details/ucberkeley-webcast-PL-XXv-cvA_iCl2-D-FS5mk0jFF6cYSJs_
- **Practice:** Nand2Tetris projects 1–6 (logic gates → CPU → assembler); then the CS:APP labs (Data Lab, Bomb Lab, Attack Lab) — http://csapp.cs.cmu.edu/3e/labs.html. The Attack Lab is your first real taste of memory corruption.
- **Alternatives:**
  1. *Computer Organization and Design, RISC-V ed.* by David A. Patterson and John L. Hennessy — pick for deeper pipelining and memory-hierarchy coverage that Nand2Tetris omits.
  2. Nand2Tetris on Coursera (Hebrew University) **[PAID for cert; audit free]** — https://www.coursera.org/learn/build-a-computer — pick for auto-graded submissions and video lectures.
- **Estimated:** ~160 hours, ~14 weeks
- **DONE WHEN:** Nand2Tetris projects 1–6 pass their tests AND you complete the CS:APP Bomb Lab and Attack Lab.
- **Cert mapping:** none directly, but a hard prerequisite for [U15: Malware Analysis and Reverse Engineering](#u15-malware-analysis-and-reverse-engineering) and [U19: Binary Exploitation](#u19-binary-exploitation) (OSCP).

### U6: Calculus and Linear Algebra

- **Goal:** Fill the TYCS math gap: single-variable calculus for mathematical maturity, and linear algebra for graphics/ML/crypto foundations.
- **Track:** [MATH]
- **Prerequisites:** [U2: Discrete Mathematics](#u2-discrete-mathematics)
- **Primary resource (calculus):** MITx 18.01 *Calculus 1A: Differentiation* (→ 1B Integration → 1C Series), MIT Open Learning Library (free) — https://openlearninglibrary.mit.edu/courses/course-v1:MITx+18.01.1x+2T2019/about
- **Primary resource (linear algebra):** *Essence of Linear Algebra* by Grant Sanderson (3Blue1Brown) — https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab — then *Introduction to Linear Algebra, 5th ed.* (2016) by Gilbert Strang with MIT 18.06SC — https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/
- **Video lectures:** Gilbert Strang, MIT 18.06SC Linear Algebra — https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/
- **Practice:** MITx 18.01 graded problem sets; Strang 18.06 problem sets from OCW.
- **Alternatives:**
  1. Khan Academy Calculus — https://www.khanacademy.org/math/calculus-1 — pick for bite-size, self-paced remediation.
  2. *Linear Algebra Done Right, 4th ed.* by Sheldon Axler (free) — https://linear.axler.net/ — pick for a rigorous, proof-oriented treatment.
- **Estimated:** ~150 hours, ~13 weeks
- **DONE WHEN:** You complete MITx 18.01 (1A–1C) graded work and the 18.06 problem sets through eigenvalues/SVD.
- **Cert mapping:** underpins [U8: Applied Cryptography](#u8-applied-cryptography).

### U8: Applied Cryptography

- **Goal:** Understand symmetric/asymmetric crypto, hashing, key exchange, and how real systems get broken — the theory behind crypto attacks.
- **Track:** [SECURITY]
- **Prerequisites:** [U2: Discrete Mathematics](#u2-discrete-mathematics), [U6: Calculus and Linear Algebra](#u6-calculus-and-linear-algebra)
- **Primary resource:** *Serious Cryptography, 2nd ed.* (2024) by Jean-Philippe Aumasson, No Starch Press **[PAID]** — free alternative: *Crypto 101* by Laurens Van Houtven — https://www.crypto101.io/
- **Video lectures:** *Cryptography I* by Dan Boneh, Stanford (Coursera, audit free) — https://www.coursera.org/learn/crypto ; free slides/videos — https://crypto.stanford.edu/~dabo/courses/OnlineCrypto/
- **Practice:** The **Cryptopals Crypto Challenges**, sets 1–4 — https://cryptopals.com/ ; then CryptoHack — https://cryptohack.org/
- **Alternatives:**
  1. *A Graduate Course in Applied Cryptography* by Dan Boneh and Victor Shoup (free) — https://toc.cryptobook.us/ — pick for rigorous security proofs.
  2. *Cryptography Engineering* by Niels Ferguson, Bruce Schneier, and Tadayoshi Kohno **[PAID]** — pick for practical protocol/design guidance.
- **Estimated:** ~110 hours, ~10 weeks
- **DONE WHEN:** You complete Boneh's Cryptography I graded quizzes and Cryptopals sets 1–3 with working code.
- **Cert mapping:** Security+ cryptography domain; crypto attacks in eJPT/OSCP.

### U7: CompTIA Security+ (SY0-701)

- **Goal:** Certify baseline security knowledge across all domains — the industry entry credential.
- **Track:** [SECURITY]
- **Prerequisites:** [U4: Security First Principles](#u4-security-first-principles), [U8: Applied Cryptography](#u8-applied-cryptography)
- **Primary resource:** *CompTIA Security+ Get Certified Get Ahead: SY0-701 Study Guide* by Darril Gibson and Joe Shelley **[PAID]** — free alternative: the official CompTIA SY0-701 exam objectives PDF (free) — https://www.comptia.org/en-us/certifications/security/
- **Video lectures:** **Professor Messer's SY0-701 Security+ Training Course** (free, 121 videos, ~15 h total) — https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/
- **Practice:** Professor Messer's free pop-quizzes + monthly study groups; a hands-on labs pass via TryHackMe's Security+ prep rooms (free tier where available).
- **Alternatives:**
  1. Jason Dion SY0-701 practice exams (Udemy) **[PAID, ~$15–30]** — pick for the most exam-realistic practice questions.
  2. OSSU core-security edX courses (audit free) — pick for a university-style treatment of secure coding.
- **Estimated:** ~90 hours, ~8 weeks
- **DONE WHEN:** You consistently score ≥85% on full practice exams, then **pass Security+ SY0-701** (max 90 questions / 90 min / 750 of 900). Note: CompTIA estimates SY0-701 retirement around 2026 — verify it is still current when you book.
- **Cert mapping:** **CompTIA Security+ SY0-701** (whole unit).

---

## Phase 3: Algorithms, Networks and Junior Pentest

**→ eJPT**

### U9: Algorithms and Data Structures

- **Goal:** Master ubiquitous data structures and algorithmic problem-solving.
- **Track:** [CS]
- **Prerequisites:** [U1: Programming (SICP Mastery)](#u1-programming-sicp-mastery), [U2: Discrete Mathematics](#u2-discrete-mathematics)
- **Primary resource:** *The Algorithm Design Manual, 3rd ed.* (2020) by Steven S. Skiena — https://www.algorist.com/
- **Video lectures:** Steven Skiena's Stony Brook CSE 373 Analysis of Algorithms lectures — https://www3.cs.stonybrook.edu/~skiena/373/videos/
- **Practice:** ~100 curated LeetCode problems across arrays, trees, graphs, DP — https://leetcode.com/ ; plus the ADM "war stories" and exercises. Keep *How to Solve It* by George Pólya beside you.
- **Alternatives:**
  1. *Algorithms Illuminated* by Tim Roughgarden (free videos) — https://www.algorithmsilluminated.org/ — pick for cleaner lecture pacing and divide-and-conquer emphasis.
  2. *Introduction to Algorithms, 4th ed.* by Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, Clifford Stein (CLRS) — pick for rigorous proofs and reference completeness.
- **Estimated:** ~140 hours, ~12 weeks
- **DONE WHEN:** You've read ADM Part I and solved 100 LeetCode problems (tracked in Obsidian by category).
- **Cert mapping:** none directly; prereq for [U17: Languages and Compilers](#u17-languages-and-compilers).

### U10: Computer Networking

- **Goal:** Understand the Internet top-down: application → transport → network → link, and be able to read protocol specs.
- **Track:** [CS]
- **Prerequisites:** [U1: Programming (SICP Mastery)](#u1-programming-sicp-mastery)
- **Primary resource:** *Computer Networking: A Top-Down Approach, 8th ed.* (2020) by James F. Kurose and Keith W. Ross — https://gaia.cs.umass.edu/kurose_ross/index.php
- **Video lectures:** Stanford CS144 *Introduction to Computer Networking* (Philip Levis & Nick McKeown) — https://cs144.github.io/
- **Practice:** The Kurose/Ross **Wireshark labs** — https://gaia.cs.umass.edu/kurose_ross/wireshark.php ; then the CS144 lab series (build a TCP stack in C++) — https://cs144.github.io/
- **Alternatives:**
  1. *TCP/IP Illustrated, Volume 1, 2nd ed.* by Kevin R. Fall and W. Richard Stevens — pick for deep protocol-level detail.
  2. *Computer Networks: A Systems Approach* by Larry L. Peterson and Bruce S. Davie (free) — https://book.systemsapproach.org/ — pick for a systems-design framing.
- **Estimated:** ~130 hours, ~12 weeks
- **DONE WHEN:** You complete the Wireshark lab set and build a working TCP sender/receiver in the CS144 labs.
- **Cert mapping:** hard prerequisite for [U11: Web Exploitation](#u11-web-exploitation) and [U12: Network Pentesting and eJPT](#u12-network-pentesting-and-ejpt).

### U11: Web Exploitation

- **Goal:** Find and exploit the OWASP Top 10 — injection, XSS, auth flaws, SSRF, access control — hands-on.
- **Track:** [SECURITY]
- **Prerequisites:** [U10: Computer Networking](#u10-computer-networking)
- **Primary resource:** **PortSwigger Web Security Academy** (free) — https://portswigger.net/web-security — paired with *The Web Application Hacker's Handbook, 2nd ed.* by Dafydd Stuttard and Marcus Pinto **[PAID]**
- **Video lectures:** PortSwigger Academy's per-topic learning paths (free, interactive labs)
- **Practice:** Work all PortSwigger apprentice + practitioner labs for each vuln class; then exploit **OWASP Juice Shop** end-to-end — https://owasp.org/www-project-juice-shop/ and DVWA — https://github.com/digininja/DVWA
- **Alternatives:**
  1. *Real-World Bug Hunting* by Peter Yaworski — pick for a bug-bounty, report-writing perspective.
  2. OWASP Web Security Testing Guide — https://owasp.org/www-project-web-security-testing-guide/ — pick for methodical assessment coverage.
- **Estimated:** ~110 hours, ~10 weeks
- **DONE WHEN:** You complete all PortSwigger apprentice-level labs plus ≥15 practitioner labs, and solve Juice Shop through 4-star challenges.
- **Cert mapping:** eJPT web app domain; CySA+ vulnerability management context.

### U12: Network Pentesting and eJPT

- **Goal:** Enumerate, exploit, and pivot through a network under time pressure — the junior pentester skill set.
- **Track:** [SECURITY]
- **Prerequisites:** [U3: Linux Fundamentals and RHCSA](#u3-linux-fundamentals-and-rhcsa), [U10: Computer Networking](#u10-computer-networking), [U7: CompTIA Security+ (SY0-701)](#u7-comptia-security-sy0-701)
- **Primary resource:** INE **Penetration Testing Student (PTS)** learning path (bundled with eJPT) **[PAID, INE subscription ~$299/yr or $249 voucher]** — https://security.ine.com/ — free alternative: **TryHackMe Jr Penetration Tester path** (free tier + ~$10.50/mo premium) — https://tryhackme.com/path/outline/jrpenetrationtester
- **Video lectures:** INE PTS videos (paid) or TryHackMe path walkthroughs
- **Practice:** Build enumeration muscle on **Metasploitable** (https://sourceforge.net/projects/metasploitable/) and free Hack The Box / TryHackMe machines; drill Nmap → service exploitation → pivoting → basic post-exploitation.
- **Alternatives:**
  1. *Penetration Testing: A Hands-On Introduction to Hacking* by Georgia Weidman — pick for a rigorous, book-length methodology grounding.
  2. TryHackMe "Complete Beginner" + "Offensive Pentesting" paths — pick for the most affordable guided ramp.
- **Estimated:** ~120 hours, ~11 weeks
- **DONE WHEN:** You compromise a multi-host lab network end-to-end with a written report, then **pass the eJPT** (48-hour hands-on, 35 questions, 70%). Note: the eJPT credential is valid 3 years from issue.
- **Cert mapping:** **eJPT** (whole unit); foundation for [U20: OSCP (PEN-200)](#u20-oscp-pen-200).

---

## Phase 4: Operating Systems, Databases and Blue Team

**→ CySA+ (CS0-003)**

### U13: Operating Systems

- **Goal:** Understand virtualization, concurrency, and persistence — processes, threads, scheduling, memory, file systems.
- **Track:** [CS]
- **Prerequisites:** [U5: Computer Architecture](#u5-computer-architecture)
- **Primary resource:** *Operating Systems: Three Easy Pieces* by Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau (free) — https://pages.cs.wisc.edu/~remzi/OSTEP/
- **Video lectures:** MIT 6.1810 *Operating System Engineering* (Fall 2024) — https://pdos.csail.mit.edu/6.1810/2024/
- **Practice:** OSTEP homeworks/projects; then extend the **xv6** kernel via the MIT 6.1810 labs — https://pdos.csail.mit.edu/6.1810/2024/ (system calls, page tables, threads, file system).
- **Alternatives:**
  1. *Modern Operating Systems, 4th ed.* by Andrew S. Tanenbaum and Herbert Bos — pick for broad conceptual coverage.
  2. *Operating System Concepts, 10th ed.* by Abraham Silberschatz, Peter B. Galvin, Greg Gagne — pick for the classic, exhaustive reference.
- **Estimated:** ~150 hours, ~13 weeks
- **DONE WHEN:** You complete OSTEP's core projects and ≥4 xv6 labs (including page tables and a syscall lab).
- **Cert mapping:** hard prerequisite for [U15: Malware Analysis and Reverse Engineering](#u15-malware-analysis-and-reverse-engineering) and [U19: Binary Exploitation](#u19-binary-exploitation).

### U14: Databases

- **Goal:** Understand how RDBMS actually work — storage, indexing, query execution, transactions, recovery.
- **Track:** [CS]
- **Prerequisites:** [U5: Computer Architecture](#u5-computer-architecture)
- **Primary resource:** *Readings in Database Systems, 5th ed.* ("Red Book") edited by Peter Bailis, Joseph M. Hellerstein, and Michael Stonebraker (free) — http://www.redbook.io/ — start with the paper "Architecture of a Database System" by Joseph M. Hellerstein, Michael Stonebraker, and James Hamilton — http://db.cs.berkeley.edu/papers/fntdb07-architecture.pdf
- **Video lectures:** Berkeley CS186 (Joseph M. Hellerstein) recordings — https://www.youtube.com/user/CS186Berkeley/videos
- **Practice:** Build a small query engine or B-tree index; do CS186 projects; run EXPLAIN plans on a real PostgreSQL instance and reason about them.
- **Alternatives:**
  1. *Database Management Systems, 3rd ed.* by Raghu Ramakrishnan and Johannes Gehrke — pick if you want a conventional intro textbook first.
  2. CMU 15-445 *Database Systems* by Andy Pavlo (free) — https://15445.courses.cs.cmu.edu/ — pick for outstanding modern lectures and C++ storage-engine projects.
- **Estimated:** ~110 hours, ~10 weeks
- **DONE WHEN:** You complete the CS186 project sequence (or CMU 15-445 projects) and can explain ACID + query planning from memory.
- **Cert mapping:** SQL injection context for web security; data-security concepts for CySA+.

### U15: Malware Analysis and Reverse Engineering

- **Goal:** Statically and dynamically analyze malicious binaries safely; read x86 disassembly.
- **Track:** [SECURITY]
- **Prerequisites:** [U5: Computer Architecture](#u5-computer-architecture), [U13: Operating Systems](#u13-operating-systems)
- **Primary resource:** *Practical Malware Analysis* (2012) by Michael Sikorski and Andrew Honig, No Starch Press **[PAID]** — free alternative: **pwn.college** reverse-engineering modules (ASU) — https://pwn.college/
- **Video lectures:** pwn.college lecture videos (free); OALabs walkthroughs — https://www.youtube.com/c/OALabs
- **Practice:** Analyze the *Practical Malware Analysis* lab binaries in an isolated VM using **Ghidra** (https://ghidra-sre.org/), x64dbg, and REMnux (https://remnux.org/). Build a sandboxed analysis VM — never on your host.
- **Alternatives:**
  1. *Practical Reverse Engineering* by Bruce Dang, Alexandre Gazet, Elias Bachaalany — pick for deeper Windows internals + ARM coverage.
  2. begin.re by Ophir Harpaz (free) — https://beginners.re/ — pick for a from-zero RE on-ramp.
- **Estimated:** ~120 hours, ~11 weeks
- **DONE WHEN:** You produce written analysis reports for ≥6 *Practical Malware Analysis* lab samples (static + dynamic).
- **Cert mapping:** CySA+ threat detection; feeds [U20: OSCP (PEN-200)](#u20-oscp-pen-200) tooling fluency.

### U16: SOC and Blue Team (CySA+)

- **Goal:** Detect, triage, and respond — SIEM, log analysis, threat intel, incident response — and certify as an analyst.
- **Track:** [SECURITY]
- **Prerequisites:** [U3: Linux Fundamentals and RHCSA](#u3-linux-fundamentals-and-rhcsa), [U11: Web Exploitation](#u11-web-exploitation), [U12: Network Pentesting and eJPT](#u12-network-pentesting-and-ejpt)
- **Primary resource:** official CompTIA **CySA+ CS0-003** exam objectives (free) — https://www.comptia.org/en-us/certifications/cybersecurity-analyst/ — paired with *Blue Team Handbook: SOC, SIEM, and Threat Hunting* by Don Murdoch **[PAID]**
- **Video lectures:** **TryHackMe SOC Level 1 path** — https://tryhackme.com/path/outline/soclevel1 (free tier + premium)
- **Practice:** Stand up a Splunk or ELK stack; write detection rules; map activity to **MITRE ATT&CK** (https://attack.mitre.org/); complete Blue Team Labs Online / LetsDefend SOC scenarios.
- **Alternatives:**
  1. *The Practice of Network Security Monitoring* by Richard Bejtlich — pick for the definitive NSM methodology.
  2. OSSU *Digital Forensics Concepts* (Coursera, audit free) — pick to add a forensics dimension.
- **Estimated:** ~120 hours, ~11 weeks
- **DONE WHEN:** You complete the TryHackMe SOC Level 1 path, build working SIEM detections, and **pass CySA+ CS0-003** (max 85 questions / 165 min / 750 of 900).
- **Cert mapping:** **CompTIA CySA+ CS0-003** (whole unit).

---

## Phase 5: Languages, Distributed Systems and Offensive Mastery

**→ OSCP**

### U17: Languages and Compilers

- **Goal:** Understand how languages and compilers work by building an interpreter, so you learn new languages faster and write better code.
- **Track:** [CS]
- **Prerequisites:** [U1: Programming (SICP Mastery)](#u1-programming-sicp-mastery), [U9: Algorithms and Data Structures](#u9-algorithms-and-data-structures)
- **Primary resource:** *Crafting Interpreters* (2021) by Robert Nystrom (free) — https://craftinginterpreters.com/contents.html
- **Video lectures:** *Compilers* by Alex Aiken, Stanford (edX, audit free) — https://www.edx.org/learn/computer-science/stanford-university-compilers
- **Practice:** Build both interpreters in the book — the tree-walking `jlox` and the bytecode VM `clox` — completing the "challenges."
- **Alternatives:**
  1. *Compilers: Principles, Techniques & Tools, 2nd ed.* ("Dragon Book") by Alfred V. Aho, Monica S. Lam, Ravi Sethi, Jeffrey D. Ullman — pick as a reference alongside Aiken's course for parsing/optimization depth.
  2. *Writing an Interpreter in Go* by Thorsten Ball — pick for a shorter, Go-based build.
- **Estimated:** ~120 hours, ~11 weeks
- **DONE WHEN:** Both `jlox` and `clox` are complete and passing the book's test suite.
- **Cert mapping:** none directly (foundational for tooling/exploit-scripting maturity).

### U18: Distributed Systems

- **Goal:** Reason about the trade-offs of systems spread across machines — replication, partitioning, consistency, consensus.
- **Track:** [CS]
- **Prerequisites:** [U10: Computer Networking](#u10-computer-networking), [U13: Operating Systems](#u13-operating-systems)
- **Primary resource:** *Designing Data-Intensive Applications* (2017) by Martin Kleppmann, O'Reilly — https://dataintensive.net/
- **Video lectures:** MIT 6.824 *Distributed Systems* (Robert Morris) — https://pdos.csail.mit.edu/6.824/schedule.html
- **Practice:** The MIT 6.824 labs (build Raft + a fault-tolerant key/value store in Go); read the accompanying papers (GFS, Raft, Spanner).
- **Alternatives:**
  1. *Distributed Systems, 4th ed.* by Maarten van Steen and Andrew S. Tanenbaum (free) — https://www.distributed-systems.net/index.php/books/ds4/ — pick for a free traditional textbook.
  2. "Papers We Love" distributed-systems reading list — https://paperswelove.org/ — pick to go paper-first.
- **Estimated:** ~130 hours, ~12 weeks
- **DONE WHEN:** You finish DDIA and complete the 6.824 Raft lab (2A–2C passing).
- **Cert mapping:** none directly.

### U19: Binary Exploitation

- **Goal:** Exploit memory-corruption bugs — stack overflows, ret2libc, ROP, format strings — the hardest OSCP-adjacent skill.
- **Track:** [SECURITY]
- **Prerequisites:** [U5: Computer Architecture](#u5-computer-architecture), [U13: Operating Systems](#u13-operating-systems) (and C from CS:APP)
- **Primary resource:** **pwn.college** (ASU — Yan Shoshitaishvili "Zardus" & Connor Nelson "Kanak") — free — https://pwn.college/ (Program Misuse → Shellcode → Memory Errors → Return-Oriented Programming)
- **Video lectures:** pwn.college lecture videos (free)
- **Practice:** pwn.college challenges per module; then **Nightmare** by GuyInATuxedo — https://guyinatuxedo.github.io/ ; drill with GDB+pwndbg and pwntools; pwnable.kr — http://pwnable.kr/
- **Alternatives:**
  1. RPISEC *Modern Binary Exploitation* (free) — https://github.com/RPISEC/MBE — pick for a full university course with lab VMs.
  2. *Hacking: The Art of Exploitation, 2nd ed.* by Jon Erickson — pick for a from-first-principles book treatment.
- **Estimated:** ~150 hours, ~14 weeks
- **DONE WHEN:** You complete pwn.college through the ROP module and solve the corresponding Nightmare challenge sets.
- **Cert mapping:** OSCP exploitation skills (buffer overflow / privilege-escalation depth).

### U20: OSCP (PEN-200)

- **Goal:** Pass the gold-standard offensive cert: full-scope penetration test with Active Directory compromise, under exam conditions.
- **Track:** [SECURITY]
- **Prerequisites:** [U12: Network Pentesting and eJPT](#u12-network-pentesting-and-ejpt), [U15: Malware Analysis and Reverse Engineering](#u15-malware-analysis-and-reverse-engineering), [U16: SOC and Blue Team (CySA+)](#u16-soc-and-blue-team-cysa), [U19: Binary Exploitation](#u19-binary-exploitation)
- **Primary resource:** OffSec **PEN-200** course + OSCP exam **[PAID: $1,749 bundle w/ 90-day labs + 1 attempt, or Learn One $2,749/yr]** — https://www.offsec.com/courses/pen-200/
  - **Free alternative for preparation:** the TJ Null OSCP-like practice list on Hack The Box + Proving Grounds; TryHackMe "Offensive Pentesting" path; plus your prior units. (The exam itself must be purchased — there is no free exam.)
- **Video lectures:** OffSec PEN-200 course videos (paid); IppSec HTB walkthroughs (free) — https://www.youtube.com/c/ippsec
- **Practice:** Grind TJ Null's recommended HTB/PG boxes; build an AD lab (assumed-compromise → full domain compromise); write a professional report for every box.
- **Alternatives:**
  1. Hack The Box **CPTS** (Certified Penetration Testing Specialist) via HTB Academy **[PAID, lower cost]** — pick for a cheaper, technically comparable path if OSCP's price is prohibitive.
  2. *The Hacker Playbook 3* by Peter Kim — pick as a methodology supplement.
- **Estimated:** ~250 hours, ~20 weeks
- **DONE WHEN:** You root ≥30 TJ-Null-list boxes with reports, then **pass the OSCP** (23h45m exam, 70/100 incl. the AD set). Passing awards both OSCP (lifetime) and OSCP+ (3-year, renewable).
- **Cert mapping:** **OSCP / OSCP+** (whole unit) — the capstone.

---

## Time investment and milestones

Total workload across all 20 units ≈ **2,200–2,600 hours**. At ~22 h/week of effective study, that's ~100–120 weeks of pure study; with cert cram periods, review, and normal life gaps, budget **~3 years (roughly 150 calendar weeks)** end to end.

| Milestone | Rough timeline |
|---|---|
| RHCSA | ~month 4–5 |
| Security+ | ~month 12 |
| eJPT | ~month 18–20 |
| CySA+ | ~month 26 |
| OSCP | end of year 3 |

## How to use this curriculum

1. Start with the [Overview](#overview), [Philosophy](#philosophy), and [Dependency graph](#dependency-graph) above.
2. Work Phase 1 → 5 in order; within a phase, the CS/Math and Security units run in parallel, not sequentially.
3. Each unit's **Prerequisites** line links to the units it depends on — follow those links before starting a unit out of order.
4. Hit the **DONE WHEN** bar before moving on. It exists so you've actually learned the material, not just watched it.
5. Track progress in the [Progress tracker](#progress-tracker), which also holds the staged rollout plan and the thresholds that should make you slow down or switch strategy (e.g. cert practice scores stalling below 75% for three weeks).
6. Use the [Master resource index](#master-resource-index) as the shopping list — every book, course, and platform referenced anywhere in the curriculum, grouped by subject.

## Prerequisites

- Basic programming experience in any language.
- A machine that can run a VM (8 GB+ RAM recommended) for the Linux/RHCSA and security lab work.
- CS50 and SICP Ch. 1 already completed (Unit 1 picks up from there).

## Study methodology

- **Two tracks, every week.** CS/Math and Security run in parallel, not back-to-back — this is what makes the security work land instead of becoming tool-syntax memorization.
- **Primary resource first.** Only reach for an alternative if the primary genuinely isn't working for you.
- **DONE WHEN, not "watched it."** Every unit's completion bar is a concrete artifact or score, not a checkbox for consuming content.
- **Certs are proof, not the goal.** Book a cert once your self-assessed readiness bar (stated per unit) is met — not on a calendar deadline.
- **Re-verify cert logistics before booking.** Exam codes, durations, and prices drift; see the [Caveats](#caveats) section below.

## Verified certification facts

> Confirm all of these at booking time — they were last verified in August 2026, and some figures vary by source.

- **RHCSA (EX200)** — now based on RHEL 10; ~$500; pass 210/300 (70%); valid 3 years. Duration reported inconsistently across 2026 sources (150 vs 180 minutes) — verify on your scheduling page.
- **CompTIA Security+ (SY0-701)** — $425; max 90 questions / 90 minutes; pass 750/900; valid 3 years. CompTIA estimates retirement around 2026 — verify SY0-701 is still current before booking.
- **eJPT (INE Security)** — $249 standalone voucher; 48-hour hands-on; 35 questions; 70% pass; one free retake; valid 3 years from issue (not lifetime).
- **CompTIA CySA+ (CS0-003)** — $425; max 85 questions / 165 minutes; pass 750/900.
- **OSCP / PEN-200 (OffSec)** — bundle $1,749 (90-day labs + 1 attempt), or Learn One $2,749/yr; exam 23h45m; 70/100 to pass. Passing awards both OSCP (lifetime) and OSCP+ (3-year, renewable).
- **Free lab platforms:** PortSwigger Web Security Academy, OverTheWire, picoCTF/picoGym, and pwn.college are all free. TryHackMe's free tier plus ~$10.50–16.99/mo premium; Hack The Box Academy ~$8/mo student.

## Progress tracker

### Progress table

| Phase | Units | Target cert | Status | Start | Finish |
|---|---|---|---|---|---|
| 1 Foundations & Linux | U1–U4 | RHCSA EX200 | ☐ |  |  |
| 2 Machines & Security+ | U5–U8 | Security+ SY0-701 | ☐ |  |  |
| 3 Algorithms, Networks & eJPT | U9–U12 | eJPT | ☐ |  |  |
| 4 OS, DB & Blue Team | U13–U16 | CySA+ CS0-003 | ☐ |  |  |
| 5 Languages, Distributed & OSCP | U17–U20 | OSCP | ☐ |  |  |

### Phase 1 — Foundations & Linux

- [ ] U1 Programming — SICP Mastery — start: ____ finish: ____
- [ ] U2 Discrete Mathematics — start: ____ finish: ____
- [ ] U3 Linux Fundamentals & RHCSA — start: ____ finish: ____
- [ ] U4 Security First Principles — start: ____ finish: ____
- [ ] ★ Pass RHCSA EX200 — date: ____

### Phase 2 — Machines & Security+

- [ ] U5 Computer Architecture — start: ____ finish: ____
- [ ] U6 Calculus & Linear Algebra — start: ____ finish: ____
- [ ] U8 Applied Cryptography — start: ____ finish: ____
- [ ] U7 CompTIA Security+ — start: ____ finish: ____
- [ ] ★ Pass Security+ SY0-701 — date: ____

### Phase 3 — Algorithms, Networks & eJPT

- [ ] U9 Algorithms & Data Structures — start: ____ finish: ____
- [ ] U10 Computer Networking — start: ____ finish: ____
- [ ] U11 Web Exploitation — start: ____ finish: ____
- [ ] U12 Network Pentesting & eJPT — start: ____ finish: ____
- [ ] ★ Pass eJPT — date: ____

### Phase 4 — OS, Databases & Blue Team

- [ ] U13 Operating Systems — start: ____ finish: ____
- [ ] U14 Databases — start: ____ finish: ____
- [ ] U15 Malware Analysis & Reverse Engineering — start: ____ finish: ____
- [ ] U16 SOC / Blue Team & CySA+ — start: ____ finish: ____
- [ ] ★ Pass CySA+ CS0-003 — date: ____

### Phase 5 — Languages, Distributed Systems & OSCP

- [ ] U17 Languages & Compilers — start: ____ finish: ____
- [ ] U18 Distributed Systems — start: ____ finish: ____
- [ ] U19 Binary Exploitation — start: ____ finish: ____
- [ ] U20 OSCP / PEN-200 — start: ____ finish: ____
- [ ] ★ Pass OSCP — date: ____

### Recommendations (staged, with change-thresholds)

1. **Now → ~month 5:** Run U1 + U2 (CS/math) alongside U3 (RHCSA). Sit RHCSA once your self-built AlmaLinux/Rocky 10 practice exam is clean and all configs persist after reboot. **Advance when:** RHCSA passed AND SICP through Ch.3 done.
2. **~Month 5 → 12:** U5 + U6 with U8 then U7. **Advance when:** Nand2Tetris 1–6 + CS:APP Attack Lab done; ≥85% on Security+ practice → book Security+ (verify SY0-701 still current, given CompTIA's ~2026 retirement estimate).
3. **~Month 12 → 20:** U9 + U10 with U11 + U12. **Advance when:** CS144 TCP labs done and a multi-host lab rooted with a report → book eJPT.
4. **~Month 20 → 26:** U13 + U14 with U15 + U16. **Advance when:** ≥4 xv6 labs + TryHackMe SOC Level 1 path done → book CySA+.
5. **~Month 26 → 36:** U17 + U18 with U19 + U20. **Advance when:** pwn.college through ROP + ~30 TJ-Null boxes rooted → buy the PEN-200 bundle and book OSCP within the 90-day lab window.

**Cost-staging tip:** front-load the free/near-free spend (RHCSA ~$500, Security+ $425, eJPT $249) and delay the big OSCP outlay ($1,749) until Phase 5 so your labs are still fresh when the 90-day clock starts.

**Thresholds that change the plan:**

- If any cert practice score stalls **<75% for 3 weeks**, pause the parallel CS unit and single-track the cert.
- If OSCP's **$1,749** is not feasible, substitute **HTB CPTS** (via HTB Academy, materially cheaper and technically comparable) as the capstone.
- If a certification objectives version changes before you sit it (e.g., a Security+ successor to SY0-701, or RHCSA moving past RHEL 10), re-download the official objectives page for that unit before your final cram — the exam codes and RHEL version are the parts most likely to drift.

### Caveats

- **Verify all cert logistics at booking.** RHCSA duration is reported inconsistently for 2026 (150 min per rhcsatest.com vs 180 min per other training sites); Security+ retirement is a CompTIA *estimate* (~2026); eJPT is valid 3 years (some third-party pages wrongly say "lifetime"). Prices are US list prices as of Aug 2026 and shift by region and promotion.
- **RHEL version:** Red Hat's official EX200 page (last published July 2026) states the exam is based on **RHEL 10**, and the objectives now include Flatpak while dropping the RHEL 9-era Podman/containers domain. Use AlmaLinux/Rocky **10** for lab alignment; older van Vugt (RHEL 9) and Paul Browning (older) materials are still useful but not perfectly current.
- **Paid vs free:** every paid item ([PAID]) has a free alternative listed. The genuinely unavoidable paid items are the **exam fees themselves** (RHCSA, Security+, eJPT, CySA+, OSCP) — there is no free path to the credentials, only to the knowledge.
- **Time estimates are effort hours, not calendar certainty.** They assume the ~22 h/week pace holds; illness, work crunch, and exam retakes will extend the ~3-year calendar. The hour figures are planning approximations, not measured data.
- **Editions/URLs drift.** Book editions (e.g., van Vugt's cert guide, Aumasson's *Serious Cryptography*) update roughly every 1–3 years; TYCS advises that older editions of stable textbooks are usually fine and cheaper. Course pages (MIT 6.1810, CS144, CS186) refresh yearly — the linked years are the latest verified as of Aug 2026; browse the parent path if a year rolls over.
- **Sequencing is a default, not a straitjacket.** TYCS itself notes the subjects overlap and refer to each other cyclically; the hard dependencies are the ones drawn in the [dependency graph](#dependency-graph) (architecture before OS/binary exploitation; networking before web/network exploitation; math before crypto; OS before malware analysis). Within those constraints, reorder freely.

## Master resource index

Every book, video course, and lab platform referenced across all five phases, grouped by subject area, each flagged free or paid.

### Programming & Languages

- *Structure and Interpretation of Computer Programs, 2nd ed.* — Harold Abelson, Gerald Jay Sussman, Julie Sussman — https://sarabander.github.io/sicp/html/index.xhtml (free)
- Brian Harvey CS 61A SICP lectures — https://archive.org/details/ucberkeley-webcast-PL3E89002AA9B9879E (free)
- *Composing Programs* — John DeNero — https://www.composingprograms.com/ (free)
- *How to Design Programs, 2nd ed.* — Felleisen, Findler, Flatt, Krishnamurthi — https://htdp.org/ (free)
- *Crafting Interpreters* — Robert Nystrom — https://craftinginterpreters.com/contents.html (free)
- *Compilers* — Alex Aiken (Stanford, edX) — https://www.edx.org/learn/computer-science/stanford-university-compilers (audit free)
- Exercism Scheme track — https://exercism.org/tracks/scheme (free)

### Mathematics

- *Mathematics for Computer Science* — Eric Lehman, F. Thomson Leighton, Albert R. Meyer — https://courses.csail.mit.edu/6.042/spring18/mcs.pdf (free)
- MIT 6.042J video lectures (Tom Leighton) — https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/video_galleries/video-lectures/ (free)
- MITx 18.01 Calculus 1A/1B/1C — https://openlearninglibrary.mit.edu/courses/course-v1:MITx+18.01.1x+2T2019/about (free)
- *Essence of Linear Algebra* — Grant Sanderson (3Blue1Brown) — https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab (free)
- *Introduction to Linear Algebra, 5th ed.* — Gilbert Strang + MIT 18.06SC — https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/ (lectures free)
- *Linear Algebra Done Right, 4th ed.* — Sheldon Axler — https://linear.axler.net/ (free)

### Computer Architecture

- *The Elements of Computing Systems, 2nd ed.* — Noam Nisan, Shimon Schocken — https://www.nand2tetris.org/ (free)
- *Computer Systems: A Programmer's Perspective, 3rd ed.* — Randal E. Bryant, David R. O'Hallaron — http://csapp.cs.cmu.edu/3e/home.html [PAID; labs free]
- Berkeley CS 61C archived lectures — https://archive.org/details/ucberkeley-webcast-PL-XXv-cvA_iCl2-D-FS5mk0jFF6cYSJs_ (free)
- *Computer Organization and Design, RISC-V ed.* — David A. Patterson, John L. Hennessy [PAID]

### Algorithms

- *The Algorithm Design Manual, 3rd ed.* — Steven S. Skiena — https://www.algorist.com/ [PAID]
- Skiena CSE 373 lectures — https://www3.cs.stonybrook.edu/~skiena/373/videos/ (free)
- *Algorithms Illuminated* — Tim Roughgarden — https://www.algorithmsilluminated.org/ (videos free)
- *Introduction to Algorithms, 4th ed.* — Cormen, Leiserson, Rivest, Stein [PAID]
- *How to Solve It* — George Pólya [PAID]
- LeetCode — https://leetcode.com/ (free tier)

### Operating Systems

- *Operating Systems: Three Easy Pieces* — Remzi H. Arpaci-Dusseau, Andrea C. Arpaci-Dusseau — https://pages.cs.wisc.edu/~remzi/OSTEP/ (free)
- MIT 6.1810 (xv6 labs) — https://pdos.csail.mit.edu/6.1810/2024/ (free)
- *Modern Operating Systems, 4th ed.* — Andrew S. Tanenbaum, Herbert Bos [PAID]
- *Operating System Concepts, 10th ed.* — Silberschatz, Galvin, Gagne [PAID]

### Networking

- *Computer Networking: A Top-Down Approach, 8th ed.* — James F. Kurose, Keith W. Ross — https://gaia.cs.umass.edu/kurose_ross/index.php [PAID; Wireshark labs free]
- Stanford CS144 — https://cs144.github.io/ (free)
- *Computer Networks: A Systems Approach* — Larry L. Peterson, Bruce S. Davie — https://book.systemsapproach.org/ (free)
- *TCP/IP Illustrated, Vol. 1, 2nd ed.* — Kevin R. Fall, W. Richard Stevens [PAID]

### Databases

- *Readings in Database Systems* ("Red Book") — Peter Bailis, Joseph M. Hellerstein, Michael Stonebraker — http://www.redbook.io/ (free)
- "Architecture of a Database System" — Joseph M. Hellerstein, Michael Stonebraker, James Hamilton — http://db.cs.berkeley.edu/papers/fntdb07-architecture.pdf (free)
- Berkeley CS186 lectures (Joseph M. Hellerstein) — https://www.youtube.com/user/CS186Berkeley/videos (free)
- CMU 15-445 (Andy Pavlo) — https://15445.courses.cs.cmu.edu/ (free)
- *Database Management Systems, 3rd ed.* — Raghu Ramakrishnan, Johannes Gehrke [PAID]

### Distributed Systems

- *Designing Data-Intensive Applications* — Martin Kleppmann — https://dataintensive.net/ [PAID]
- MIT 6.824 — https://pdos.csail.mit.edu/6.824/schedule.html (free)
- *Distributed Systems, 4th ed.* — Maarten van Steen, Andrew S. Tanenbaum — https://www.distributed-systems.net/index.php/books/ds4/ (free)

### CS Tooling

- MIT *The Missing Semester of Your CS Education* — https://missing.csail.mit.edu/ (free)

### Linux & RHCSA

- Red Hat EX200 objectives — https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam (free)
- *Red Hat RHCSA 10 Cert Guide: EX200* — Sander van Vugt — https://www.pearsonitcertification.com/store/red-hat-rhcsa-10-cert-guide-ex200-9780135576663 [PAID]
- *RHCSA Red Hat Enterprise Linux 9 Certification Study Guide, 8th ed.* — Michael H. Jang, Alessandro Orsaria [PAID]
- *The Linux Command Line, 2nd ed.* — William Shotts — https://linuxcommand.org/tlcl.php (free)
- Linux Journey — https://linuxjourney.com/ (free)
- AlmaLinux 10 — https://almalinux.org/get-almalinux/ (free) · Rocky Linux 10 — https://rockylinux.org/download (free)
- OverTheWire Bandit — https://overthewire.org/wargames/bandit/ (free)

### Cryptography

- *Cryptography I* — Dan Boneh (Coursera / free slides) — https://crypto.stanford.edu/~dabo/courses/OnlineCrypto/ (audit free)
- *Serious Cryptography, 2nd ed.* — Jean-Philippe Aumasson [PAID]
- *Crypto 101* — Laurens Van Houtven — https://www.crypto101.io/ (free)
- *A Graduate Course in Applied Cryptography* — Dan Boneh, Victor Shoup — https://toc.cryptobook.us/ (free)
- Cryptopals — https://cryptopals.com/ (free) · CryptoHack — https://cryptohack.org/ (free)

### Security Fundamentals & Certs

- Professor Messer SY0-701 Security+ — https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/ (free)
- CompTIA Security+ SY0-701 objectives — https://www.comptia.org/en-us/certifications/security/ (free) [Exam: $425]
- *CompTIA Security+ Get Certified Get Ahead: SY0-701* — Darril Gibson, Joe Shelley [PAID]
- CompTIA CySA+ CS0-003 objectives — https://www.comptia.org/en-us/certifications/cybersecurity-analyst/ (free) [Exam: $425]
- *Blue Team Handbook* — Don Murdoch [PAID]
- *Computer Security: Principles and Practice, 4th ed.* — William Stallings, Lawrie Brown [PAID]
- *Security Engineering, 3rd ed.* — Ross Anderson — https://www.cl.cam.ac.uk/~rja14/book.html (free chapters)

### Offensive Security & Labs

- PortSwigger Web Security Academy — https://portswigger.net/web-security (free)
- *The Web Application Hacker's Handbook, 2nd ed.* — Dafydd Stuttard, Marcus Pinto [PAID]
- OWASP Juice Shop — https://owasp.org/www-project-juice-shop/ (free) · DVWA — https://github.com/digininja/DVWA (free)
- INE Penetration Testing Student / eJPT — https://security.ine.com/ [PAID: ~$249–299; eJPT exam $249]
- TryHackMe — https://tryhackme.com/ (free tier; premium ~$10.50–16.99/mo)
- Hack The Box + HTB Academy — https://www.hackthebox.com/ (free tier; Academy ~$8/mo student)
- *Penetration Testing: A Hands-On Introduction to Hacking* — Georgia Weidman [PAID]
- pwn.college (ASU) — https://pwn.college/ (free)
- Nightmare — GuyInATuxedo — https://guyinatuxedo.github.io/ (free)
- RPISEC Modern Binary Exploitation — https://github.com/RPISEC/MBE (free)
- *Practical Malware Analysis* — Michael Sikorski, Andrew Honig [PAID] · Ghidra — https://ghidra-sre.org/ (free) · REMnux — https://remnux.org/ (free)
- picoCTF / picoGym — https://picoctf.org/ (free)
- MITRE ATT&CK — https://attack.mitre.org/ (free)
- OffSec PEN-200 / OSCP — https://www.offsec.com/courses/pen-200/ [PAID: $1,749+]
- IppSec HTB walkthroughs — https://www.youtube.com/c/ippsec (free)

## Obsidian compatibility

RH1 originates from an Obsidian vault. This file uses standard GitHub-flavored Markdown so it renders correctly on GitHub; cross-unit references are plain Markdown anchor links (`#u5-computer-architecture`) rather than Obsidian's `[[wikilink]]` syntax, since GitHub doesn't resolve those. If you open this repo in an Obsidian vault, Obsidian will still render these as clickable links — you just won't get Obsidian's backlink graph unless you convert them back to `[[wikilinks]]` locally.

## Contributing

This is a personal, self-directed curriculum, not a community-maintained "awesome list" — curriculum decisions (what's the primary resource vs. an alternative, sequencing, cert targets) are made against the private master notes in Obsidian and reflected here afterward. That said:

- **Dead links, factual errors, or outdated cert logistics:** open an issue or PR — genuinely useful.
- **"Add resource X" suggestions:** open an issue with the case for it; it may end up as a listed alternative rather than the primary resource.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

The curriculum text in this repository is licensed under the [MIT License](LICENSE). The linked third-party books, courses, and platforms remain under their own respective licenses/terms.

---

_Curriculum sources: [Teach Yourself CS](https://teachyourselfcs.com/) · [OSSU / computer-science](https://github.com/ossu/computer-science) · the Cybersecurity Mastery Roadmap_
