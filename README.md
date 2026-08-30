![Last commit](https://img.shields.io/github/last-commit/haidrsalam1/RH1_STUDY) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square) ![Status](https://img.shields.io/badge/status-active-brightgreen?style=flat-square)

# RH1_STUDY

> A structured, self-taught **Computer Science + Cybersecurity** curriculum for a Linux systems + security career track — 17 stages (S0–S16), each ending in hands-on proof, with certifications (**RHCSA → Security+ → eJPT → CySA+ → OSCP**) falling out as milestones rather than driving the sequence.

This repository is the public mirror of **RH1**, a personal curriculum maintained in Obsidian. It merges two sources into one coherent, prerequisite-anchored program:

- **[Teach Yourself CS (TYCS)](https://teachyourselfcs.com/)** — the CS backbone. Its nine subjects, book choices, and depth are the default for every foundational stage.
- **[Cybersecurity Mastery Roadmap](https://github.com/Hamed233/Cybersecurity-Mastery-Roadmap)** — not a separate program. It is a strong *resource directory* whose own "Foundation Phase" (OS, networking, programming, Linux) is a shallower re-teach of what TYCS already covers deeply, so that phase is dropped as a learning source and used only for tool/platform discovery. Every security stage is chained to the CS stage that makes it comprehensible.

Everything — philosophy, all 17 stages, the resource index, and the progress tracker — lives in this one file.

---

## Table of contents

- [Overview](#overview)
- [Design philosophy](#design-philosophy)
- [Curriculum structure](#curriculum-structure)
- [Full stage list](#full-stage-list)
- [Topic overlap and deduplication](#topic-overlap-and-deduplication)
- [Dependency graph](#dependency-graph)
- [Stage 0: Prerequisites and Toolchain](#stage-0-prerequisites-and-toolchain)
- [Stage 1: Programming and Algorithms](#stage-1-programming-and-algorithms)
- [Stage 2: Mathematics for CS and Security](#stage-2-mathematics-for-cs-and-security)
- [Stage 3: Computer Architecture](#stage-3-computer-architecture)
- [Stage 4: Operating Systems and Linux](#stage-4-operating-systems-and-linux)
- [Stage 5: Networking](#stage-5-networking)
- [Stage 6: Databases](#stage-6-databases)
- [Stage 7: Web and Application Security](#stage-7-web-and-application-security)
- [Stage 8: Cryptography](#stage-8-cryptography)
- [Stage 9: Software Engineering and Secure Development](#stage-9-software-engineering-and-secure-development)
- [Stage 10: Cybersecurity Core](#stage-10-cybersecurity-core)
- [Stage 11: Defensive Security (Blue Team)](#stage-11-defensive-security-blue-team)
- [Stage 12: Offensive Security (Red Team)](#stage-12-offensive-security-red-team)
- [Stage 13: Reverse Engineering and Malware Analysis](#stage-13-reverse-engineering-and-malware-analysis)
- [Stage 14: Cloud and Containers](#stage-14-cloud-and-containers)
- [Stage 15: Advanced Security](#stage-15-advanced-security)
- [Stage 16: Specialization](#stage-16-specialization)
- [Electives](#electives)
- [Time investment and pace](#time-investment-and-pace)
- [How to use this curriculum](#how-to-use-this-curriculum)
- [Prerequisites](#prerequisites)
- [Study methodology](#study-methodology)
- [Verified certification facts](#verified-certification-facts)
- [Career mapping](#career-mapping)
- [Progress tracker](#progress-tracker)
- [Master resource index](#master-resource-index)
- [Practice platforms](#practice-platforms)
- [Home lab](#home-lab)
- [Gap analysis](#gap-analysis)
- [Obsidian compatibility](#obsidian-compatibility)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The goal is not to collect certificates. It's to build genuine systems understanding — how a computer, OS, network, and language actually work — and let security competence follow as an *application* of that understanding, not a separate memorization exercise.

| | |
|---|---|
| **Tracks** | Computer Science + Math, and Cybersecurity, taught once each and chained together |
| **Stages** | 17 (S0–S16), each with a primary resource, alternatives, labs, projects, and a done-when bar |
| **Total workload** | ~2,900 hours at recommended depth (~1,900h fast track / ~4,500h deep track) |
| **Sustainable pace** | ~12–15 h/week (2–4 h weekdays + more on weekends) |
| **Certification path** | RHCSA → Security+ → eJPT → CySA+ → OSCP, aligned to stages, not driving them |
| **Target role** | Security Engineer (Linux/ops-rooted), with Pentest or Blue Team as a second competency |

## Design philosophy

1. **Foundation before adversary.** You cannot exploit or defend a memory-corruption bug without understanding virtual memory, the stack, and calling conventions. Stages 1–8 (CS + math) are hard prerequisites for the security stages that depend on them, not a parallel track to race alongside them.
2. **Teach each topic once.** Where the CS backbone and the security roadmap both cover a topic, the CS source wins for *fundamentals* and the security stage contributes only the *adversarial extension*. See [Topic overlap and deduplication](#topic-overlap-and-deduplication).
3. **Every stage ends in hands-on proof.** No stage is complete because you read the book. Each has labs, a project, and exit criteria — see [DONE WHEN criteria](#stage-0-prerequisites-and-toolchain) throughout.
4. **Depth over breadth.** One primary (⭐) resource per topic; alternatives exist only for a genuine reason (different teaching style, more rigorous, more practical) — not to inflate the list.
5. **Realistic for an evening learner.** Time budgets assume ~12–15 h/week sustainable, not a full-time bootcamp pace.
6. **Certs are milestones, not the map.** RHCSA/Security+/eJPT/CySA+/OSCP are noted where they align to a finished stage, but the curriculum optimizes for understanding first.

## Curriculum structure

| Stage | Focus | Cert alignment | Jump to |
|---|---|---|---|
| S0 | Prerequisites & Toolchain | — | [S0](#stage-0-prerequisites-and-toolchain) |
| S1 | Programming + Algorithms & Data Structures | — | [S1](#stage-1-programming-and-algorithms) |
| S2 | Mathematics for CS + Security | — | [S2](#stage-2-mathematics-for-cs-and-security) |
| S3 | Computer Architecture | — | [S3](#stage-3-computer-architecture) |
| S4 | Operating Systems + Linux | **RHCSA (EX200)** | [S4](#stage-4-operating-systems-and-linux) |
| S5 | Networking | — | [S5](#stage-5-networking) |
| S6 | Databases | — | [S6](#stage-6-databases) |
| S7 | Web + Application Foundations | — | [S7](#stage-7-web-and-application-security) |
| S8 | Cryptography | — | [S8](#stage-8-cryptography) |
| S9 | Software Engineering + Secure Development | — | [S9](#stage-9-software-engineering-and-secure-development) |
| S10 | Cybersecurity Core | **Security+ (SY0-701)** | [S10](#stage-10-cybersecurity-core) |
| S11 | Defensive Security (Blue Team) | **CySA+ (CS0-004)** | [S11](#stage-11-defensive-security-blue-team) |
| S12 | Offensive Security (Red Team) | **eJPT** (basics) → **OSCP** (capstone) | [S12](#stage-12-offensive-security-red-team) |
| S13 | Reverse Engineering + Malware Analysis | — | [S13](#stage-13-reverse-engineering-and-malware-analysis) |
| S14 | Cloud + Containers | — | [S14](#stage-14-cloud-and-containers) |
| S15 | Advanced Security | — | [S15](#stage-15-advanced-security) |
| S16 | Specialization (pick 1–2 tracks) | — | [S16](#stage-16-specialization) |

<details>
<summary><strong>Full stage list</strong></summary>

<a id="full-stage-list"></a>

| Stage | Track | Depends on |
|---|---|---|
| [S0 — Prerequisites & Toolchain](#stage-0-prerequisites-and-toolchain) | CS | none |
| [S1 — Programming + Algorithms](#stage-1-programming-and-algorithms) | CS | S0 |
| [S2 — Mathematics for CS + Security](#stage-2-mathematics-for-cs-and-security) | Math | S1 |
| [S3 — Computer Architecture](#stage-3-computer-architecture) | CS | S1 |
| [S4 — Operating Systems + Linux](#stage-4-operating-systems-and-linux) | CS | S3 |
| [S5 — Networking](#stage-5-networking) | CS | S4, S1 |
| [S6 — Databases](#stage-6-databases) | CS | S1, S4 |
| [S7 — Web + Application Foundations](#stage-7-web-and-application-security) | CS/Security | S5, S6 |
| [S8 — Cryptography](#stage-8-cryptography) | Math/Security | S2 |
| [S9 — Software Engineering + Secure Development](#stage-9-software-engineering-and-secure-development) | CS/Security | S1, S6, S7 |
| [S10 — Cybersecurity Core](#stage-10-cybersecurity-core) | Security | S4, S5, S7, S8 |
| [S11 — Defensive Security (Blue Team)](#stage-11-defensive-security-blue-team) | Security | S4, S5, S10 |
| [S12 — Offensive Security (Red Team)](#stage-12-offensive-security-red-team) | Security | S4, S5, S7, S10 |
| [S13 — Reverse Engineering + Malware Analysis](#stage-13-reverse-engineering-and-malware-analysis) | Security | S3, S4, S1 |
| [S14 — Cloud + Containers](#stage-14-cloud-and-containers) | Security | S4, S5, S9 |
| [S15 — Advanced Security](#stage-15-advanced-security) | Security | S12, S13 |
| [S16 — Specialization](#stage-16-specialization) | Security | pick per track |

</details>

## Topic overlap and deduplication

How overlap between TYCS and the Cybersecurity Mastery Roadmap was resolved — **learn once, apply later**, not learn the same thing twice.

| Topic | In CS source | In security source | Overlap | Resolution |
|---|---|---|---|---|
| Programming (Python/C) | ✅ SICP, deep | ✅ shallow intro | High | **Foundation→Sec.** Keep CS (S1); add a secure-coding extension in S9. |
| Data structures / algorithms | ✅ deep | ⚠️ "solve LeetCode" only | Low | **CS-only** (S1). Security needs it only as a prerequisite. |
| Discrete math / number theory | ✅ | ⚠️ folded into "crypto basics" | Medium | **Merge** (S2): CS math, with the crypto-relevant subset called out explicitly. |
| Computer architecture / assembly | ✅ CS:APP | ⚠️ implied in exploitation content | Medium | **Foundation→Sec.** CS:APP (S3) taught once, reused in S13 and S15. |
| Operating systems | ✅ OSTEP + xv6 | ✅ shallow re-teach | High | **Foundation→Sec.** OSTEP once (S4) → privesc, isolation, hardening later. |
| Linux administration | ⚠️ via OS labs | ✅ Linux Journey-style tutorials | High | **Merge/expand.** Consolidated into S4, RHCSA-aligned; generic CLI tutorials dropped as not rigorous enough. |
| Networking / TCP-IP / DNS / HTTP | ✅ Kurose + CS144 | ✅ re-teach | High | **Foundation→Sec.** CS networking once (S5) → attacks/monitoring later. |
| Cryptography | ⚠️ math only | ✅ dedicated content | Medium | **Merge** (S8): math prerequisite from S2 feeds a dedicated crypto stage. |
| Databases / SQL | ✅ | ⚠️ SQLi only | Medium | **Foundation→Sec.** CS DB stage (S6) once → SQLi/DB security context later. |
| Web technologies | ⚠️ thin | ✅ OWASP/PortSwigger | Medium | **Security-led** (S7) with the HTTP prerequisite from S5. |
| Git / CLI / shell | ⚠️ assumed | ✅ scattered tutorials | Medium | **Merge into S0.** Scattered Linux-CLI tutorials folded into one toolchain stage. |
| Threat modeling / IR / forensics / SOC | ❌ | ✅ | None | **Security-only** (S10–S11); CS gap-filled with Anderson and CS161. |
| Distributed systems | ✅ DDIA | ❌ | None | **Elective**, not a numbered stage — deprioritized for this career target. |
| Compilers / languages | ✅ | ❌ | None | **Elective**, not a numbered stage — useful later for RE, optional. |
| Virtualization / cloud / containers | ❌ | ✅ | None | **Security-only** (S14) — genuinely new, neither source treats it well. |

## Dependency graph

The hard prerequisite constraints across all 17 stages:

```mermaid
graph TD
  S0[S0 Prereqs and Toolchain] --> S1[S1 Programming and Algorithms]
  S1 --> S2[S2 Math for CS and Security]
  S1 --> S3[S3 Computer Architecture]
  S2 --> S8[S8 Cryptography]
  S3 --> S4[S4 OS and Linux]
  S3 --> S13[S13 RE and Malware Analysis]
  S4 --> S5[S5 Networking]
  S4 --> S6[S6 Databases]
  S1 --> S6
  S4 --> S13
  S4 --> S15[S15 Advanced Security]
  S5 --> S6
  S5 --> S7[S7 Web and App Foundations]
  S6 --> S7
  S1 --> S9[S9 Secure Dev and DevSecOps]
  S6 --> S9
  S7 --> S9
  S4 --> S10[S10 Cybersecurity Core]
  S5 --> S10
  S7 --> S10
  S8 --> S10
  S10 --> S11[S11 Defensive - Blue Team]
  S10 --> S12[S12 Offensive - Red Team]
  S10 --> S14[S14 Cloud and Containers]
  S9 --> S14
  S13 --> S15
  S12 --> S15
  S11 --> S16[S16 Specialization]
  S12 --> S16
  S14 --> S16
  S15 --> S16
```

Security branches this enables: Programming → Architecture → OS → Binary Exploitation; Networking → Network Security → IDS/IPS; Web → HTTP → Web Apps → Web Security; Linux → Internals → Linux Security → Privilege Escalation.

---

## Stage 0: Prerequisites and Toolchain

- **Goal:** Confirm baseline fluency — one language, Git, shell, editor, a virtualization workflow — before the heavy material starts.
- **Track:** [CS]
- **Prerequisites:** none
- **Primary resource:** MIT *The Missing Semester of Your CS Education* (free) — https://missing.csail.mit.edu/
- **Alternatives:**
  1. *Automate the Boring Stuff with Python* (free) — https://automatetheboringstuff.com/ — pick if Python is rusty.
  2. *The Linux Command Line, 2nd ed.* by William Shotts (free) — https://linuxcommand.org/tlcl.php — pick for a CLI-first refresher.
- **Labs:** Set up a VirtualBox/QEMU lab with a snapshot workflow; complete **OverTheWire: Bandit** levels 0–20+ — https://overthewire.org/wargames/bandit/
- **Practice:** Exercism (Python or C track) — https://exercism.org/
- **Projects:** A dotfiles repo; a Bash backup/log-rotate script.
- **Estimated:** ~20 hours (10–40h range)
- **DONE WHEN:** Bandit finished through level 20+, you can clone/branch/rebase/resolve a merge conflict from memory, and you can spin up and snapshot a VM unaided.
- **Cert mapping:** none (foundational).

## Stage 1: Programming and Algorithms

- **Goal:** Deep programming intuition — recursion, abstraction, interpreters — fused with the data structures and algorithmic problem-solving every engineer and CTF player needs.
- **Track:** [CS]
- **Prerequisites:** [S0](#stage-0-prerequisites-and-toolchain)
- **Primary resource:** *Structure and Interpretation of Computer Programs*, 2nd ed. (1996) by Harold Abelson, Gerald Jay Sussman, with Julie Sussman, Ch. 1–3 (free) — https://sarabander.github.io/sicp/html/index.xhtml — followed by *The Algorithm Design Manual, 3rd ed.* (2020) by Steven S. Skiena — https://www.algorist.com/
- **Video lectures:** Berkeley CS 61A (Brian Harvey's SICP lectures) — https://archive.org/details/ucberkeley-webcast-PL3E89002AA9B9879E ; Skiena's Stony Brook CSE 373 lectures — https://www3.cs.stonybrook.edu/~skiena/373/videos/
- **Alternatives:**
  1. *Composing Programs* by John DeNero (free, Python) — https://www.composingprograms.com/ — pick if Scheme fights you.
  2. *How to Design Programs, 2nd ed.* (free) — https://htdp.org/ — pick for a gentler, design-recipe approach.
  3. *Algorithms Illuminated* by Tim Roughgarden (free videos) — https://www.algorithmsilluminated.org/ — pick for cleaner pacing on divide-and-conquer.
  4. *Introduction to Algorithms, 4th ed.* (CLRS) — pick for rigorous proofs and reference completeness.
- **Practice:** Exercism → ~100 LeetCode problems across arrays/trees/graphs/DP (https://leetcode.com/) → CSES Problem Set (free, https://cses.fi/) if you want more algorithmic depth.
- **Projects:** A small Scheme interpreter (SICP Ch.4 metacircular evaluator, small version); a CLI tool using a graph algorithm (e.g. shortest-path maze solver).
- **Estimated:** ~180 hours (120–260h range)
- **DONE WHEN:** You implement a dynamic array, linked list, hash map, BST, and BFS/DFS from memory; solve ~100 LeetCode problems across easy/medium; explain and implement one DP problem end-to-end.
- **Cert mapping:** none directly; hard prerequisite for [S3](#stage-3-computer-architecture), [S6](#stage-6-databases), [S9](#stage-9-software-engineering-and-secure-development).

## Stage 2: Mathematics for CS and Security

- **Goal:** Working fluency in logic, proofs, combinatorics, discrete probability, graph theory, and number theory — the crypto-relevant subset called out explicitly so Stage 8 isn't a wall.
- **Track:** [MATH]
- **Prerequisites:** [S1](#stage-1-programming-and-algorithms) (for motivation)
- **Primary resource:** *Mathematics for Computer Science* (2018 revision) by Eric Lehman, F. Thomson Leighton, Albert R. Meyer (free PDF) — https://courses.csail.mit.edu/6.042/spring18/mcs.pdf
- **Video lectures:** MIT 6.042J, Fall 2010 (Prof. Tom Leighton) — https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/video_galleries/video-lectures/
- **Alternatives:**
  1. Discrete-math lecture notes by László Lovász (free) — https://cims.nyu.edu/~regev/teaching/discrete_math_fall_2005/dmbook.pdf — pick for a gentler start.
  2. *Essence of Linear Algebra* (3Blue1Brown, free) — https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab — plus MIT 18.06SC (Strang) — optional unless you move toward ML or want ECC internals in more depth.
- **Practice:** Project Euler (free, https://projecteuler.net/) for number theory + programming crossover; the CSES "Mathematics" section.
- **Projects:** Implement modular exponentiation, the extended Euclidean algorithm, Miller–Rabin primality testing, and a toy RSA key-gen/encrypt/decrypt — feeds directly into Stage 8.
- **Estimated:** ~150 hours (100–220h range)
- **DONE WHEN:** You can write induction and contradiction proofs, compute GCDs/modular inverses/small discrete logs by hand, and your toy RSA implementation round-trips a message.
- **Cert mapping:** none directly; hard prerequisite for [S8](#stage-8-cryptography).

## Stage 3: Computer Architecture

- **Goal:** Without a solid model of memory, the stack, registers, and machine code, exploitation and reverse engineering are impossible and higher-level abstractions stay brittle.
- **Track:** [CS]
- **Prerequisites:** [S1](#stage-1-programming-and-algorithms) (C fluency helps)
- **Primary resource:** *Computer Systems: A Programmer's Perspective, 3rd ed.* (CS:APP) by Randal E. Bryant and David R. O'Hallaron, Ch. 1–6 — http://csapp.cs.cmu.edu/3e/home.html — plus the **Data Lab, Bomb Lab, and Attack Lab** — http://csapp.cs.cmu.edu/3e/labs.html (free). The Attack Lab is 64-bit and is a direct, guided introduction to stack smashing and ROP.
- **Video lectures:** Berkeley CS 61C, "Great Ideas in Computer Architecture" — https://archive.org/details/ucberkeley-webcast-PL-XXv-cvA_iCl2-D-FS5mk0jFF6cYSJs_
- **Alternatives:**
  1. **Nand2Tetris** by Noam Nisan and Shimon Schocken (free) — https://www.nand2tetris.org/ — pick for a build-it-bottom-up, gentler hardware/software view.
  2. *Computer Organization and Design, RISC-V ed.* by Patterson and Hennessy — pick as a reference for deeper pipelining and memory-hierarchy coverage.
- **Practice:** Reverse small crackmes on crackmes.one (free) after the labs.
- **Projects:** A mini-assembler or a small VM/bytecode interpreter; hand-write x86-64 assembly for a few functions.
- **Estimated:** ~180 hours (120–260h range)
- **DONE WHEN:** CS:APP Data, Bomb, and Attack labs complete; you can read/annotate a function's x86-64 disassembly in GDB; you can explain how a stack buffer overflow overwrites a return address.
- **Cert mapping:** none directly; hard prerequisite for [S4](#stage-4-operating-systems-and-linux), [S13](#stage-13-reverse-engineering-and-malware-analysis), [S15](#stage-15-advanced-security).

## Stage 4: Operating Systems and Linux

*This is the career-core stage: the heart of Linux system administration and the substrate for privilege escalation, isolation, and kernel security.*

- **Goal:** Processes, threads, scheduling, virtual memory, concurrency, filesystems, and system calls — then professional Linux administration on top of that model.
- **Track:** [CS]
- **Prerequisites:** [S3](#stage-3-computer-architecture)
- **Primary resource:** *Operating Systems: Three Easy Pieces* (OSTEP) by Remzi H. and Andrea C. Arpaci-Dusseau (free) — https://pages.cs.wisc.edu/~remzi/OSTEP/ — plus **MIT 6.1810 xv6 labs** — https://pdos.csail.mit.edu/6.1810/2025/
- **Sysadmin resource (required for the Linux career track):** *UNIX and Linux System Administration Handbook, 5th ed.* (Nemeth, Snyder, Hein, Whaley, Mackin, 2017) — still the definitive sysadmin desk reference; pair with current distro docs since tooling drifts.
- **RHCSA exam resource:** the official Red Hat **EX200 exam objectives** (free) — https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam — paired with *Red Hat RHCSA 10 Cert Guide: EX200* by Sander van Vugt (Pearson, 2026) **[PAID, ~$44]**.
- **Alternatives:**
  1. *The Linux Programming Interface* by Michael Kerrisk (2010) — the definitive syscall reference (use as REFERENCE, not cover-to-cover).
  2. *How Linux Works* by Brian Ward — pick for a gentler admin-focused introduction.
  3. Berkeley CS162 lectures (free) — pick as an OS-lecture alternative to 6.1810.
- **Labs:** xv6 labs (syscalls, page tables, traps, copy-on-write, threads, file system); build a home-lab server (systemd services, firewall, DNS, users, backups) on **AlmaLinux 10** (https://almalinux.org/get-almalinux/) or **Rocky Linux 10** (https://rockylinux.org/download); after basics, Linux privilege-escalation practice on **pwn.college**'s Program Security/Linux dojos — https://pwn.college/
- **Projects:** (1) Add a system call and a scheduler tweak to xv6. (2) A mini-shell in C (fork/exec/pipes/redirection/job control). (3) Harden a Linux VM to a CIS-style baseline and pass a Lynis audit with a high score.
- **Estimated:** ~260 hours (180–380h range)
- **DONE WHEN:** ≥5 xv6 labs complete; the mini-shell runs pipelines; you can explain Linux permissions, setuid/setgid, capabilities, and namespaces plus one privesc vector from memory; you administer a Linux server (systemd, firewall, storage, users) unaided; then you **pass RHCSA EX200** (210/300).
- **Cert mapping:** **RHCSA EX200** (whole stage). Hard prerequisite for [S5](#stage-5-networking), [S6](#stage-6-databases), [S13](#stage-13-reverse-engineering-and-malware-analysis), [S15](#stage-15-advanced-security).

## Stage 5: Networking

- **Goal:** Understand the Internet top-down — application → transport → network → link — and be able to read protocol specs, since the network is the primary attack surface.
- **Track:** [CS]
- **Prerequisites:** [S4](#stage-4-operating-systems-and-linux) (sockets), [S1](#stage-1-programming-and-algorithms)
- **Primary resource:** *Computer Networking: A Top-Down Approach, 9th ed.* (2025) by James F. Kurose and Keith W. Ross — https://gaia.cs.umass.edu/kurose_ross/index.php — plus the free **Wireshark labs** — https://gaia.cs.umass.edu/kurose_ross/wireshark.php
- **Alternatives:**
  1. **Stanford CS144** (free) — https://cs144.github.io/ — its capstone builds a working TCP stack in C++, an outstanding project.
  2. *TCP/IP Illustrated, Vol. 1, 2nd ed.* by Fall and Stevens — use as REFERENCE for protocol-level detail.
  3. Beej's Guide to Network Programming (free) — pick for sockets specifically.
- **Labs:** Capture and analyze DNS, the TCP handshake, and TLS in Wireshark; build a small network in GNS3 (free).
- **Practice:** Socket-programming exercises; packet-analysis challenges on Malware-Traffic-Analysis.net (free) once you reach Stage 11.
- **Projects:** (1) A TCP client/server chat in C or Python. (2) A DNS resolver from scratch. (3) The CS144 TCP implementation if you take that track. (4) A packet sniffer using raw sockets or scapy.
- **Estimated:** ~190 hours (120–280h range)
- **DONE WHEN:** You can explain TCP connection setup/teardown and congestion control at a high level; trace a full DNS + TLS + HTTP request in Wireshark; your TCP client/server works; you can identify ARP spoofing, a SYN flood, and DNS poisoning in a capture.
- **Cert mapping:** none directly (Network+-level concepts are covered implicitly). Hard prerequisite for [S6](#stage-6-databases), [S7](#stage-7-web-and-application-security), [S10](#stage-10-cybersecurity-core).

## Stage 6: Databases

- **Goal:** Understand how RDBMSes actually work — storage, indexing, query execution, transactions — so SQL injection and DB hardening become intuitive rather than memorized.
- **Track:** [CS]
- **Prerequisites:** [S1](#stage-1-programming-and-algorithms), [S4](#stage-4-operating-systems-and-linux)
- **Primary resource:** **CMU 15-445, "Database Systems"** (Andy Pavlo, free lectures + C++ storage-engine projects) — https://15445.courses.cs.cmu.edu/ — plus the paper "Architecture of a Database System" by Hellerstein, Stonebraker, and Hamilton (free) — http://db.cs.berkeley.edu/papers/fntdb07-architecture.pdf
- **Alternatives:**
  1. Berkeley CS186 lectures (Joseph M. Hellerstein, free) — https://www.youtube.com/user/CS186Berkeley/videos — pick for a lecture-first alternative.
  2. *Database Management Systems, 3rd ed.* by Ramakrishnan and Gehrke — pick for a conventional textbook-first approach.
  3. *Readings in Database Systems* ("Red Book"), 5th ed. (free) — http://www.redbook.io/ — pick to go paper-first once you have the fundamentals.
- **Labs:** SQL exercises at pgexercises.com and sqlzoo.net (free); once you reach S7, SQL-injection labs on **PortSwigger Web Security Academy** (free).
- **Projects:** (1) A mini relational database / SQL query engine subset (the CMU 15-445 project track). (2) Design and query a normalized schema for a real dataset. (3) Reproduce and then fix a SQL injection in a lab app.
- **Estimated:** ~130 hours (80–190h range)
- **DONE WHEN:** You write complex SQL (joins, subqueries, window functions); explain B-tree vs. LSM storage and transaction isolation levels; exploit and remediate a SQL injection in a legal lab.
- **Cert mapping:** none directly; feeds [S7](#stage-7-web-and-application-security) (SQLi context) and [S9](#stage-9-software-engineering-and-secure-development).

## Stage 7: Web and Application Security

- **Goal:** Understand the web platform, then the OWASP attack classes on top of it — web apps are the single highest-volume breach surface.
- **Track:** [CS/Security]
- **Prerequisites:** [S5](#stage-5-networking) (HTTP), [S6](#stage-6-databases)
- **Primary resource:** **PortSwigger Web Security Academy** (free, 250+ hands-on labs from apprentice to expert, run against real vulnerable applications hosted by PortSwigger) — https://portswigger.net/web-security
- **Primary book:** *Web Application Security* by Andrew Hoffman (O'Reilly) as the modern primary text.
- **Alternatives:**
  1. *The Tangled Web* by Michal Zalewski — pick for the browser-security mental model.
  2. *The Web Application Hacker's Handbook, 2nd ed.* (2011) by Stuttard and Pinto — dated tooling but a still-useful bug taxonomy; pair with PortSwigger for current detail.
  3. *Hacking APIs* by Corey Ball (2022) — pick for modern REST/GraphQL API attack surface.
- **Labs:** Work all PortSwigger Apprentice labs plus a broad set of Practitioner labs; **OWASP Juice Shop** (free, https://owasp.org/www-project-juice-shop/) and **WebGoat**/**DVWA** on a local VM. Hacker101 CTF (free) for problem-solving.
- **Projects:** (1) Build a small, deliberately secured web app (authn, sessions, CSRF tokens, parameterized queries). (2) A report exploiting 5 OWASP Top 10 classes in Juice Shop.
- **Estimated:** ~200 hours (120–300h range)
- **DONE WHEN:** All PortSwigger Apprentice labs plus ≥15 Practitioner labs complete; you've exploited XSS, SQLi, CSRF, SSRF, IDOR, and an auth flaw in legal labs; your own app resists the attacks you practiced against it.
- **Cert mapping:** eJPT web-application domain; later, Burp Suite Certified Practitioner if pursued. Feeds [S9](#stage-9-software-engineering-and-secure-development), [S10](#stage-10-cybersecurity-core).

## Stage 8: Cryptography

- **Goal:** Working understanding of symmetric/asymmetric crypto, hashing, key exchange, PKI, and TLS — enough to use primitives correctly and recognize when they're broken, not to roll your own.
- **Track:** [Math/Security]
- **Prerequisites:** [S2](#stage-2-mathematics-for-cs-and-security)
- **Primary resource:** *Serious Cryptography, 2nd ed.* (2024) by Jean-Philippe Aumasson, No Starch Press **[PAID]** — plus the **Cryptopals Crypto Challenges** (free) — https://cryptopals.com/ — as the hands-on spine.
- **Primary course:** **Dan Boneh's "Cryptography I"** (Coursera, free to audit) — https://www.coursera.org/learn/crypto — the definitive introductory course.
- **Alternatives:**
  1. *Crypto 101* by Laurens Van Houtven (free) — https://www.crypto101.io/ — pick for a gentler on-ramp.
  2. *A Graduate Course in Applied Cryptography* by Boneh and Shoup (free) — https://toc.cryptobook.us/ — use as REFERENCE for rigorous security proofs.
  3. *Real-World Cryptography* by David Wong — pick for a protocol-implementation focus.
  4. *Cryptography Engineering* by Ferguson, Schneier, and Kohno — use as REFERENCE for practical design guidance. *(Skip Schneier's older* Applied Cryptography *— superseded for hands-on work.)*
- **Labs:** Cryptopals sets 1–6; **CryptoHack** (free) — https://cryptohack.org/
- **Projects:** Implement AES-CBC + HMAC (encrypt-then-MAC); a Diffie–Hellman key exchange; a padding-oracle attack from Cryptopals — the padding oracle is the exercise that proves real understanding.
- **Estimated:** ~160 hours (100–240h range)
- **DONE WHEN:** Cryptopals sets 1–4 complete; you can explain RSA, DH, ECC, and the TLS 1.3 handshake; you implement authenticated encryption correctly.
- **Cert mapping:** Security+ cryptography domain; crypto attacks in later offensive work. Feeds [S10](#stage-10-cybersecurity-core).

## Stage 9: Software Engineering and Secure Development

- **Goal:** Build and maintain systems that are testable, versioned, and secure by construction — and understand DevSecOps as a sysadmin/security engineer, not just an app developer.
- **Track:** [CS/Security]
- **Prerequisites:** [S1](#stage-1-programming-and-algorithms), [S6](#stage-6-databases), [S7](#stage-7-web-and-application-security)
- **Primary resource:** *The Pragmatic Programmer, 20th Anniversary ed.* by David Thomas and Andrew Hunt, for engineering craft — plus **OWASP** resources (SAMM, Cheat Sheet Series, Dependency-Check) for the security layer, all free/low-cost.
- **Alternatives:**
  1. *Secure Coding in C and C++* by Robert Seacord — recommended given the C/exploitation path elsewhere in this curriculum.
  2. *Building Secure and Reliable Systems* (Google SRE, free PDF) — pick for DevSecOps depth at scale.
- **Labs:** Set up a CI pipeline (GitHub Actions or GitLab CI) that runs tests plus a SAST tool (Semgrep, free) and a dependency scan (Trivy or Dependency-Check, free) on an earlier project.
- **Projects:** Add a full CI/CD + security-scan pipeline and secrets management to the Stage 7 web app; write a STRIDE threat model for it.
- **Estimated:** ~110 hours (70–160h range)
- **DONE WHEN:** You've built a CI/CD pipeline with automated tests, SAST, and dependency scanning; written a STRIDE threat model; and you manage secrets correctly (no secrets in git; a vault, age, or sops in use).
- **Cert mapping:** none directly; feeds [S14](#stage-14-cloud-and-containers) (DevSecOps foundation).

## Stage 10: Cybersecurity Core

- **Goal:** The conceptual spine — principles, threat modeling, risk, and security architecture — that organizes every offensive and defensive stage that follows.
- **Track:** [Security]
- **Prerequisites:** [S4](#stage-4-operating-systems-and-linux), [S5](#stage-5-networking), [S7](#stage-7-web-and-application-security), [S8](#stage-8-cryptography)
- **Primary resource:** *Security Engineering, 3rd ed.* (2020) by Ross Anderson — free full PDF from the author — https://www.cl.cam.ac.uk/~rja14/book.html — arguably the single best big-picture security book available.
- **Course:** **UC Berkeley CS161, "Computer Security"** (free, actively maintained textbook + notes, CC-licensed) — https://textbook.cs161.org/ — covers memory safety, crypto, web, and network security cohesively. Deeper option: **MIT 6.5660** ("Computer Systems Security," the renumbered successor to 6.858) — https://css.csail.mit.edu/6.5660/ (current notes/labs) or the full free Fall 2014 OCW video set under its old number.
- **Alternatives:**
  1. *Computer Security: Principles and Practice, 4th ed.* by Stallings and Brown — pick for a more structured textbook treatment.
  2. *Threat Modeling: Designing for Security* by Adam Shostack — treat as required, not optional, for the threat-modeling skill itself.
  3. **MITRE ATT&CK** (free) — https://attack.mitre.org/ — the working taxonomy referenced throughout Stages 11–13.
- **Labs:** Map a past public breach to ATT&CK; produce a risk assessment and security policy for a fictional organization.
- **Projects:** A written security architecture and threat model for a realistic small system (e.g. your home lab), including data-flow diagrams and control selection.
- **Estimated:** ~140 hours (90–210h range)
- **DONE WHEN:** You've read Anderson's core chapters plus your specialty chapters; produced a threat model and risk assessment for a real system; and can navigate MITRE ATT&CK fluently.
- **Cert mapping:** **CompTIA Security+ (SY0-701)** maps almost 1:1 to this stage — sit it here if you want the credential, with minimal extra cram. Organizing framework for [S11](#stage-11-defensive-security-blue-team) through [S14](#stage-14-cloud-and-containers).

## Stage 11: Defensive Security (Blue Team)

- **Goal:** Detect, triage, and respond — logging, SIEM, detection engineering, incident response, digital forensics — the most employable near-term path from an ops background.
- **Track:** [Security]
- **Prerequisites:** [S4](#stage-4-operating-systems-and-linux), [S5](#stage-5-networking), [S10](#stage-10-cybersecurity-core)
- **Primary resource:** **CyberDefenders "BlueYard"** (80+ free DFIR labs) — https://cyberdefenders.org/ — plus the official CompTIA **CySA+ CS0-004** exam objectives (free) — https://www.comptia.org/en-us/certifications/cybersecurity-analyst/
- **Alternatives:**
  1. **LetsDefend "SOC Analyst" path** (realistic alert-triage simulation; free tier + paid; acquired by Hack The Box in September 2025) — https://letsdefend.io/
  2. *The Practice of Network Security Monitoring* by Richard Bejtlich — pick for the definitive NSM methodology.
  3. *Blue Team Handbook: SOC, SIEM, and Threat Hunting* by Don Murdoch **[PAID]**, or *Applied Incident Response* by Steve Anson / *Intelligence-Driven Incident Response* by Roberts and Brown.
- **Labs:** Build a SIEM (Security Onion or ELK/Wazuh, free) on VMs; ingest logs and write Sigma detection rules; **TryHackMe SOC Level 1 path** — https://tryhackme.com/path/outline/soclevel1 ; Malware-Traffic-Analysis.net (free) pcap investigations; Blue Team Labs Online (freemium).
- **Projects:** (1) Stand up a home SOC (Wazuh + Security Onion), generate attacks from a Kali VM, and detect them. (2) A log analyzer / mini-SIEM that parses auth logs and alerts on brute force. (3) A full incident-response write-up of a CyberDefenders case.
- **Estimated:** ~200 hours (130–300h range)
- **DONE WHEN:** Your SIEM detects simulated attacks; you've written Sigma rules and triaged alerts; you've completed ≥5 CyberDefenders/LetsDefend investigations with written reports; then you **pass CySA+ CS0-004** (750/900).
- **Cert mapping:** **CompTIA CySA+ (CS0-004)** (whole stage). Feeds [S16](#stage-16-specialization) (SOC/DFIR/Detection Engineering tracks).

## Stage 12: Offensive Security (Red Team)

*All practice is in legal lab/CTF environments only.*

- **Goal:** Recon, enumerate, exploit, and pivot through a network under time pressure — Active Directory attacks, privilege escalation, post-exploitation, and the professional pentest methodology.
- **Track:** [Security]
- **Prerequisites:** [S4](#stage-4-operating-systems-and-linux), [S5](#stage-5-networking), [S7](#stage-7-web-and-application-security), [S10](#stage-10-cybersecurity-core)
- **Primary resource:** **TryHackMe** beginner-to-intermediate paths (free tier; premium ~$10.50/mo on the annual plan) → **Hack The Box + HTB Academy** for depth — https://academy.hackthebox.com/
- **Primary course:** **TCM Security "Practical Ethical Hacking"** (academy.tcm-sec.com, ~$30/mo or one-time; includes Active Directory) — the best-value structured pentest course.
- **Books:** *Penetration Testing: A Hands-On Introduction to Hacking* by Georgia Weidman — dated tooling but still the recommended intro book; *The Hacker Playbook 3* by Peter Kim as a methodology supplement.
- **eJPT track (basics milestone):** INE **Penetration Testing Student (PTS)** path (bundled with eJPT) **[PAID, INE subscription]** — https://security.ine.com/ — free alternative: **TryHackMe Jr Penetration Tester** path.
- **OSCP track (capstone milestone):** OffSec **PEN-200** course + OSCP exam **[PAID: $1,749 bundle w/ 90-day labs + 1 attempt, or Learn One $2,749/yr]** — https://www.offsec.com/courses/pen-200/ — free preparation: the TJ Null OSCP-like practice list on HTB + Proving Grounds.
- **Labs (progression):** OverTheWire + TryHackMe (beginner) → Hack The Box + PentesterLab (intermediate) → HTB Pro Labs + VulnHub + Active Directory labs (advanced). PicoCTF (free) for fundamentals.
- **Projects:** (1) A full pentest of an HTB/VulnHub box with a professional report. (2) Build and attack an Active Directory lab (GOAD, free). (3) A custom recon/enumeration tool in Python.
- **Estimated:** ~260 hours to the eJPT-basics milestone (160–400h range); the OSCP capstone milestone adds substantially more — see [S15](#stage-15-advanced-security) for the exploitation depth it requires.
- **DONE WHEN (eJPT basics):** ≥10 HTB/TryHackMe boxes rooted across Linux and Windows, an Active Directory lab compromised end-to-end, a professional pentest report written — then **pass the eJPT** (48-hour hands-on, 35 questions, 70%).
- **DONE WHEN (OSCP capstone):** ≥30 TJ-Null-list boxes rooted with reports — then **pass the OSCP** (23h45m exam, 70/100 including the AD set).
- **Cert mapping:** **eJPT** (basics) and **OSCP/OSCP+** (capstone, whole-stage). Requires [S13](#stage-13-reverse-engineering-and-malware-analysis) and [S15](#stage-15-advanced-security) exploitation depth for the OSCP milestone specifically.

## Stage 13: Reverse Engineering and Malware Analysis

- **Goal:** Statically and dynamically analyze malicious binaries safely, and read x86-64 disassembly fluently — a direct extension of Stage 3.
- **Track:** [Security]
- **Prerequisites:** [S3](#stage-3-computer-architecture), [S4](#stage-4-operating-systems-and-linux), [S1](#stage-1-programming-and-algorithms) (C)
- **Primary resource:** **OpenSecurityTraining2** (100% free — Arch1001 x86-64 Assembly, RE1001/1011, malware-analysis tracks) — https://ost2.fyi/ — the deepest free RE training available.
- **Books:** *Practical Malware Analysis* by Sikorski and Honig **[PAID]** — dated tooling but the methodology holds up as the standard intro; *The Ghidra Book* by Eagle and Nance, or *Ghidra Software Reverse-Engineering for Beginners, 2nd ed.* (2024), for the modern free toolchain; *Practical Reverse Engineering* by Dang, Gazet, and Bachaalany as an advanced REFERENCE.
- **Labs:** Ghidra (free, https://ghidra-sre.org/) and gdb/pwndbg on crackmes.one; *Practical Malware Analysis* lab binaries in an isolated VM (FLARE-VM/REMnux, free); **Nightmare** by GuyInATuxedo (free) for pwn fundamentals; **pwn.college**'s RE dojos (free).
- **Projects:** (1) Reverse a crackme and document the algorithm. (2) Analyze a known-safe malware sample in an isolated lab and write an analysis report with IOCs + a YARA rule. (3) Write a simple ELF parser.
- **Estimated:** ~220 hours (140–340h range)
- **DONE WHEN:** ≥5 crackmes reversed with Ghidra; a malware sample analyzed in an isolated lab with a written report and YARA rule; x86-64 disassembly read fluently.
- **Cert mapping:** none directly; feeds [S15](#stage-15-advanced-security) and the OSCP milestone in [S12](#stage-12-offensive-security-red-team).

## Stage 14: Cloud and Containers

- **Goal:** Modern infrastructure is cloud + containers, and misconfigurations dominate real-world breaches — directly relevant to a Linux/security-engineering career.
- **Track:** [Security]
- **Prerequisites:** [S4](#stage-4-operating-systems-and-linux), [S5](#stage-5-networking), [S9](#stage-9-software-engineering-and-secure-development)
- **Primary resource:** *Container Security* by Liz Rice (O'Reilly) — plus hands-on labs: **CloudGoat** (deliberately-vulnerable AWS, free) — https://github.com/RhinoSecurityLabs/cloudgoat — and **Kubernetes Goat** (free) — https://madhuakula.com/kubernetes-goat/
- **Alternatives:**
  1. *Practical Cloud Security* by Chris Dotson — pick for a broader cloud-security survey.
  2. AWS Skill Builder security-fundamentals courses (free tier) plus **kube-bench**, **Trivy**, and **Falco** (all free) for scanning and runtime security.
- **Labs:** Containerize the Stage 7 app and scan the image with Trivy; harden a Kubernetes cluster and pass a kube-bench baseline; exploit and fix CloudGoat scenarios.
- **Projects:** (1) A container-security project: build, scan, sign, and runtime-monitor an image. (2) IaC (Terraform) provisioning a segmented, least-privilege cloud environment. (3) Exploit an IAM misconfiguration in CloudGoat and write the remediation.
- **Estimated:** ~140 hours (90–210h range)
- **DONE WHEN:** An app is containerized, scanned, and runtime-monitored; ≥3 CloudGoat scenarios completed; secure IaC written with least-privilege IAM.
- **Cert mapping:** none directly (AWS Security Specialty / CCSP are aspirational, not required). Feeds [S16](#stage-16-specialization) (Cloud Security track).

## Stage 15: Advanced Security

- **Goal:** Professional depth in a chosen edge — modern binary exploitation, advanced web/network/crypto attacks, fuzzing, and vulnerability research.
- **Track:** [Security]
- **Prerequisites:** [S12](#stage-12-offensive-security-red-team), [S13](#stage-13-reverse-engineering-and-malware-analysis)
- **Primary resource:** **pwn.college** (ASU, free — the definitive free binary-exploitation curriculum with lectures and graded challenges) — https://pwn.college/ — plus **PortSwigger's Expert-level labs**.
- **Books (REFERENCE-level, read selectively):** *The Shellcoder's Handbook*; *A Guide to Kernel Exploitation* by Enrico Perla; *The Art of Software Security Assessment* by Dowd, McDonald, and Schuh — the vulnerability-research bible.
- **Labs:** pwn.college through its yellow/green belts; **ROP Emporium** (free); **pwnable.kr / pwnable.tw** (free); fuzz a target with AFL++.
- **Projects:** (1) A working exploit chain: stack → ROP → heap. (2) Fuzz an open-source parser and triage a real crash. (3) A CVE reproduction and write-up.
- **Estimated:** ~280 hours (160–450h+ range)
- **DONE WHEN:** pwn.college complete through the intermediate belt; a working ROP exploit developed against a mitigated binary; a target fuzzed and a real crash triaged.
- **Cert mapping:** builds the exploitation depth the OSCP milestone in [S12](#stage-12-offensive-security-red-team) assumes. Feeds [S16](#stage-16-specialization).

## Stage 16: Specialization

Pick 1–2 tracks. Each lists its required stages.

| Track | Required stages | Adds | Portfolio proof |
|---|---|---|---|
| **Security Engineering** *(recommended default for this career target)* | S4, S5, S9, S10, S14 | IaC, hardening, DevSecOps | Hardened, monitored, IaC-provisioned lab |
| Penetration Testing | S4, S5, S7, S10, S12 | Active Directory, reporting | Rooted boxes + professional reports; PNPT/OSCP |
| Red Team | S12, S13, S15 | Evasion, C2, OPSEC | Full engagement simulation |
| Blue Team / SOC | S4, S5, S10, S11 | SIEM, triage | Home SOC + investigations |
| Detection Engineering | S5, S11, S13 | Sigma/YARA, ATT&CK | Rule repo + coverage map |
| Digital Forensics (DFIR) | S4, S11, S13 | Disk/memory forensics | CyberDefenders cases |
| Malware Analysis | S3, S13, S15 | Unpacking, C2 analysis | Sample reports + YARA |
| Reverse Engineering | S3, S13, S15 | Ghidra/IDA depth | Crackme + firmware RE |
| Application Security | S6, S7, S9 | Code review, SAST | Secure SDLC + findings |
| Cloud Security | S9, S14 | IAM, K8s security | CloudGoat + hardened cluster |
| Vulnerability Research | S3, S13, S15 | Fuzzing, exploit dev | CVE + exploit write-up |

For a Linux-sysadmin-rooted security career, the natural landing zone is **Security Engineering**, with **Pentest** or **Blue Team** as a second competency.

## Electives

Not numbered stages — genuinely valuable, but deprioritized for this career target. Slot in wherever they fit if curiosity or a job requirement pulls you toward them.

- **Distributed Systems** — *Designing Data-Intensive Applications, 2nd ed.* (2026) by Martin Kleppmann and Chris Riccomini — https://dataintensive.net/ — plus MIT 6.824 (free) — https://pdos.csail.mit.edu/6.824/schedule.html. Slot in after Stage 6 if you move toward backend/cloud engineering.
- **Languages and Compilers** — *Crafting Interpreters* by Robert Nystrom (free) — https://craftinginterpreters.com/contents.html. Slot in before Stage 13 if you want reverse engineering to feel more natural.

---

## Time investment and pace

Sustainable pace is **~12–15 h/week** (2–4 h weekdays, more on weekends) — an evening-learner budget, not a bootcamp pace.

| Stage | Min (h) | Recommended (h) | Deep (h) |
|---|---|---|---|
| S0 Prerequisites & Toolchain | 10 | 20 | 40 |
| S1 Programming + Algorithms | 120 | 180 | 260 |
| S2 Mathematics | 100 | 150 | 220 |
| S3 Computer Architecture | 120 | 180 | 260 |
| S4 OS + Linux | 180 | 260 | 380 |
| S5 Networking | 120 | 190 | 280 |
| S6 Databases | 80 | 130 | 190 |
| S7 Web + Application | 120 | 200 | 300 |
| S8 Cryptography | 100 | 160 | 240 |
| S9 Secure Development | 70 | 110 | 160 |
| S10 Cybersecurity Core | 90 | 140 | 210 |
| S11 Defensive (Blue) | 130 | 200 | 300 |
| S12 Offensive (Red) | 160 | 260 | 400 |
| S13 RE + Malware | 140 | 220 | 340 |
| S14 Cloud + Containers | 90 | 140 | 210 |
| S15 Advanced Security | 160 | 280 | 450 |
| S16 Specialization | 100 | 180 | 300 |
| **Total** | **~1,890** | **~2,900** | **~4,540** |

- **Fast track** (~1,300h, ~2 years at pace): skip S13/S15 depth, defer S14, treat the electives as skipped, lean on ⭐ primary resources only.
- **Normal track** (~2,900h, ~4 years at pace): the full program at recommended depth — the default.
- **Deep track** (~4,500h+, ~6+ years at pace): everything, with extended labs and independent research.

You become job-competitive for a security-focused Linux/SOC role after Stages 4–5 and 10–11 — roughly a year in at a consistent pace, well before the full program is finished. Front-loading S0–S5 (the CS foundation) pays off directly here.

## How to use this curriculum

1. Start with [Overview](#overview), [Design philosophy](#design-philosophy), and the [Dependency graph](#dependency-graph) above.
2. Work S0 → S16 in dependency order — the graph, not the numbering alone, is authoritative when stages could run in parallel (e.g. S2 Math and S3 Architecture both only need S1).
3. Each stage's **Prerequisites** line links to the stages it depends on — follow those links before starting a stage out of order.
4. Hit the **DONE WHEN** bar before moving on. It exists so you've actually learned the material, not just consumed it.
5. Track progress in the [Progress tracker](#progress-tracker).
6. Use the [Master resource index](#master-resource-index) and [Practice platforms](#practice-platforms) as the shopping list — every book, course, and platform referenced anywhere in the curriculum, grouped for lookup.

## Prerequisites

- Basic programming experience in any language.
- A machine that can run a VM (8 GB+ RAM recommended) for the Linux/RHCSA and security lab work.
- CS50 and SICP Ch. 1 already completed (Stage 1 picks up from there).

## Study methodology

- **Foundation before adversary, always.** CS stages are hard prerequisites for the security stages that depend on them — not a parallel race.
- **Primary resource first.** Reach for an alternative only if the primary genuinely isn't working for you.
- **DONE WHEN, not "watched it."** Every stage's completion bar is a concrete artifact or score, not a checkbox for consuming content.
- **Certs are proof, not the goal.** Book a cert once the stage's DONE WHEN bar is met — not on a calendar deadline.
- **Re-verify cert logistics before booking.** Exam codes, durations, and prices drift; see [Verified certification facts](#verified-certification-facts).
- **Don't study a topic twice.** If a later stage seems to re-teach an earlier one, check the [deduplication table](#topic-overlap-and-deduplication) — it should only be *applying* the earlier stage, not re-teaching it.

## Verified certification facts

> Confirm all of these at booking time — last verified August 2026, and some figures vary by source.

- **RHCSA (EX200)** — now based on RHEL 10; ~$500; pass 210/300 (70%); valid 3 years. Duration reported inconsistently across 2026 sources (150 vs. 180 minutes) — verify on your scheduling page.
- **CompTIA Security+ (SY0-701)** — $439 (CompTIA raised the price from $425 on June 1, 2026); max 90 questions / 90 minutes; pass 750/900; valid 3 years. Still the current exam code as of this writing — the ~2026 retirement was only ever a CompTIA estimate, so verify before booking.
- **eJPT (INE Security)** — $249 standalone voucher; 48-hour hands-on; 35 questions; 70% pass; one free retake; valid 3 years from issue (not lifetime, despite some third-party pages claiming otherwise).
- **CompTIA CySA+ (CS0-004)** — **CS0-003 retired June 23, 2026 and was replaced same-day by CS0-004** (rebalanced domains; added AI, cloud, and zero-trust content; Security Operations is now the largest domain). Same format as its predecessor: $425; max 85 questions / 165 minutes; pass 750/900.
- **OSCP / PEN-200 (OffSec)** — bundle $1,749 (90-day labs + 1 attempt), or Learn One $2,749/yr; exam 23h45m; 70/100 to pass. Since the November 2024 split, passing awards both **OSCP** (lifetime) and **OSCP+** (3-year, renewable).
- **Platform/business changes worth knowing:** MIT's "Computer Systems Security" course was renumbered from 6.858 to **6.5660** (current notes/labs live at css.csail.mit.edu/6.5660; the full free video set remains under the Fall 2014 OCW listing). **LetsDefend was acquired by Hack The Box** (announced September 16, 2025). Hack The Box discontinued its old VIP tier in favor of **VIP+** around October 2025.
- **Free lab platforms:** PortSwigger Web Security Academy, OverTheWire, picoCTF/picoGym, and pwn.college are all free. TryHackMe's free tier plus ~$10.50/mo premium (annual plan); Hack The Box Academy/Labs run roughly $20–40+/mo combined.

## Career mapping

| Career | Required stages | Optional | Portfolio proof | Employers expect |
|---|---|---|---|---|
| Software Engineer | S1, S3, S4, S5, S6, S9 | S8, S14 | Web app, mini-DB, CI/CD | DS/algorithms, systems, testing |
| **Security Engineer** *(default target)* | S4, S5, S9, S10, S14 | S11, S12 | Home-lab range, IaC hardening, SIEM | Linux, networking, automation, defense-in-depth |
| SOC Analyst | S4, S5, S10, S11 | S12 | SIEM + investigations | Log analysis, triage, ATT&CK; Security+/CySA+ |
| Security Analyst | S5, S10, S11 | S7 | Risk assessment, detections | Broad security fundamentals |
| Penetration Tester | S4, S5, S7, S10, S12 | S13, S15 | Rooted boxes + reports, AD lab | Methodology, web/AD, reporting; eJPT/PNPT/OSCP |
| Red Teamer | S12, S13, S15 | S14 | Engagement simulation, C2 | Evasion, OPSEC, exploit dev |
| AppSec Engineer | S6, S7, S9 | S8, S15 | Secure SDLC, code-review findings | SAST/DAST, secure coding, web depth |
| Cloud Security Engineer | S9, S14 | S11, S12 | CloudGoat, hardened cluster, IaC | IAM, K8s, DevSecOps |
| Detection Engineer | S5, S11, S13 | S15 | Sigma/YARA repo, coverage map | Log pipelines, ATT&CK, scripting |
| DFIR | S4, S11, S13 | S15 | CyberDefenders cases, memory forensics | Forensics tooling, IR process; GCFA |
| Malware Analyst | S3, S13, S15 | — | Sample reports + YARA | RE, assembly, unpacking; GREM |
| Reverse Engineer | S3, S13, S15 | — | Crackmes, firmware RE | Ghidra/IDA, assembly depth |
| Vulnerability Researcher | S3, S13, S15 | S8 | CVE + exploit write-up | Fuzzing, exploit dev, deep systems |

## Progress tracker

### Progress table

| Stage | Focus | Cert milestone | Status | Start | Finish |
|---|---|---|---|---|---|
| S0 | Prerequisites & Toolchain | — | ☐ | | |
| S1 | Programming + Algorithms | — | ☐ | | |
| S2 | Mathematics | — | ☐ | | |
| S3 | Computer Architecture | — | ☐ | | |
| S4 | OS + Linux | RHCSA EX200 | ☐ | | |
| S5 | Networking | — | ☐ | | |
| S6 | Databases | — | ☐ | | |
| S7 | Web + Application | — | ☐ | | |
| S8 | Cryptography | — | ☐ | | |
| S9 | Secure Development | — | ☐ | | |
| S10 | Cybersecurity Core | Security+ SY0-701 | ☐ | | |
| S11 | Defensive (Blue) | CySA+ CS0-004 | ☐ | | |
| S12 | Offensive (Red) | eJPT → OSCP | ☐ | | |
| S13 | RE + Malware | — | ☐ | | |
| S14 | Cloud + Containers | — | ☐ | | |
| S15 | Advanced Security | — | ☐ | | |
| S16 | Specialization | — | ☐ | | |

### Detailed checklist

- [ ] S0 Prerequisites & Toolchain — start: ____ finish: ____
- [ ] S1 Programming + Algorithms — start: ____ finish: ____
- [ ] S2 Mathematics — start: ____ finish: ____
- [ ] S3 Computer Architecture — start: ____ finish: ____
- [ ] S4 OS + Linux — start: ____ finish: ____
- [ ] ★ Pass RHCSA EX200 — date: ____
- [ ] S5 Networking — start: ____ finish: ____
- [ ] S6 Databases — start: ____ finish: ____
- [ ] S7 Web + Application — start: ____ finish: ____
- [ ] S8 Cryptography — start: ____ finish: ____
- [ ] S9 Secure Development — start: ____ finish: ____
- [ ] S10 Cybersecurity Core — start: ____ finish: ____
- [ ] ★ Pass Security+ SY0-701 — date: ____
- [ ] S11 Defensive (Blue Team) — start: ____ finish: ____
- [ ] ★ Pass CySA+ CS0-004 — date: ____
- [ ] S12 Offensive (Red Team) — start: ____ finish: ____
- [ ] ★ Pass eJPT — date: ____
- [ ] S13 RE + Malware Analysis — start: ____ finish: ____
- [ ] S14 Cloud + Containers — start: ____ finish: ____
- [ ] S15 Advanced Security — start: ____ finish: ____
- [ ] ★ Pass OSCP — date: ____
- [ ] S16 Specialization — start: ____ finish: ____

### Thresholds that should change the plan

- If any cert practice score stalls **<75% for 3 weeks**, pause the parallel stage and single-track the cert.
- If OSCP's **$1,749** isn't feasible, substitute **HTB CPTS** (via HTB Academy, materially cheaper and technically comparable) as the S12 capstone.
- If a certification's objectives change before you sit it (a Security+ successor to SY0-701, or RHCSA moving past RHEL 10), re-download the official objectives page before your final cram — exam codes and the target OS version are what drift fastest.

### Caveats

- **Verify all cert logistics at booking.** RHCSA duration is reported inconsistently for 2026 (150 min vs. 180 min across training sites); Security+ retirement is a CompTIA *estimate* (~2026); eJPT is valid 3 years (some third-party pages wrongly say "lifetime"). Prices are US list prices as of August 2026 and shift by region and promotion.
- **RHEL version:** Red Hat's official EX200 page (last published July 2026) states the exam is based on **RHEL 10**, with Flatpak now in scope and the RHEL 9-era Podman/containers domain dropped. Use AlmaLinux/Rocky **10** for lab alignment.
- **Paid vs. free:** every paid item ([PAID]) has a free alternative listed. The unavoidable paid items are the **exam fees themselves** — there is no free path to a credential, only to the underlying knowledge.
- **Time estimates are effort hours, not calendar certainty.** They assume the ~12–15 h/week pace holds; illness, work crunch, and exam retakes will extend the calendar.
- **Editions/URLs drift.** Course pages (MIT 6.1810, CS144, CS186, CMU 15-445) refresh roughly yearly — the linked years are the latest verified as of August 2026; browse the parent path if a year has rolled over.

## Master resource index

Every book, video course, and lab platform referenced across all 17 stages, grouped by subject, each flagged free or paid.

<details>
<summary><strong>Programming & Algorithms</strong></summary>

- *Structure and Interpretation of Computer Programs, 2nd ed.* — Abelson, Sussman, Sussman — https://sarabander.github.io/sicp/html/index.xhtml (free)
- Berkeley CS 61A SICP lectures (Brian Harvey) — https://archive.org/details/ucberkeley-webcast-PL3E89002AA9B9879E (free)
- *Composing Programs* — John DeNero — https://www.composingprograms.com/ (free)
- *How to Design Programs, 2nd ed.* — Felleisen, Findler, Flatt, Krishnamurthi — https://htdp.org/ (free)
- *The Algorithm Design Manual, 3rd ed.* — Steven S. Skiena — https://www.algorist.com/ [PAID]
- Skiena's Stony Brook CSE 373 lectures — https://www3.cs.stonybrook.edu/~skiena/373/videos/ (free)
- *Algorithms Illuminated* — Tim Roughgarden — https://www.algorithmsilluminated.org/ (videos free)
- *Introduction to Algorithms, 4th ed.* (CLRS) — Cormen, Leiserson, Rivest, Stein [PAID]
- Exercism — https://exercism.org/ (free) · LeetCode — https://leetcode.com/ (free tier) · CSES Problem Set — https://cses.fi/ (free) · Project Euler — https://projecteuler.net/ (free)

</details>

<details>
<summary><strong>Mathematics</strong></summary>

- *Mathematics for Computer Science* — Lehman, Leighton, Meyer — https://courses.csail.mit.edu/6.042/spring18/mcs.pdf (free)
- MIT 6.042J video lectures (Tom Leighton) — https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/video_galleries/video-lectures/ (free)
- Lovász discrete-math lecture notes — https://cims.nyu.edu/~regev/teaching/discrete_math_fall_2005/dmbook.pdf (free)
- *Essence of Linear Algebra* — 3Blue1Brown — https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab (free)

</details>

<details>
<summary><strong>Computer Architecture</strong></summary>

- *Computer Systems: A Programmer's Perspective, 3rd ed.* — Bryant, O'Hallaron — http://csapp.cs.cmu.edu/3e/home.html [PAID; labs free]
- Berkeley CS 61C archived lectures — https://archive.org/details/ucberkeley-webcast-PL-XXv-cvA_iCl2-D-FS5mk0jFF6cYSJs_ (free)
- *The Elements of Computing Systems* (Nand2Tetris) — Nisan, Schocken — https://www.nand2tetris.org/ (free)
- *Computer Organization and Design, RISC-V ed.* — Patterson, Hennessy [PAID]

</details>

<details>
<summary><strong>Operating Systems & Linux</strong></summary>

- *Operating Systems: Three Easy Pieces* — Arpaci-Dusseau — https://pages.cs.wisc.edu/~remzi/OSTEP/ (free)
- MIT 6.1810 (xv6 labs) — https://pdos.csail.mit.edu/6.1810/2025/ (free)
- *UNIX and Linux System Administration Handbook, 5th ed.* — Nemeth, Snyder, Hein, Whaley, Mackin [PAID]
- *The Linux Programming Interface* — Michael Kerrisk [PAID; reference]
- *How Linux Works* — Brian Ward [PAID]
- Red Hat EX200 objectives — https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam (free)
- *Red Hat RHCSA 10 Cert Guide: EX200* — Sander van Vugt — https://www.pearsonitcertification.com/store/red-hat-rhcsa-10-cert-guide-ex200-9780135576663 [PAID]
- AlmaLinux 10 — https://almalinux.org/get-almalinux/ (free) · Rocky Linux 10 — https://rockylinux.org/download (free)
- OverTheWire Bandit — https://overthewire.org/wargames/bandit/ (free)

</details>

<details>
<summary><strong>Networking</strong></summary>

- *Computer Networking: A Top-Down Approach, 9th ed.* — Kurose, Ross — https://gaia.cs.umass.edu/kurose_ross/index.php [PAID; Wireshark labs free]
- Stanford CS144 — https://cs144.github.io/ (free)
- *TCP/IP Illustrated, Vol. 1, 2nd ed.* — Fall, Stevens [PAID; reference]
- Beej's Guide to Network Programming (free)

</details>

<details>
<summary><strong>Databases</strong></summary>

- CMU 15-445 (Andy Pavlo) — https://15445.courses.cs.cmu.edu/ (free)
- "Architecture of a Database System" — Hellerstein, Stonebraker, Hamilton — http://db.cs.berkeley.edu/papers/fntdb07-architecture.pdf (free)
- Berkeley CS186 lectures — https://www.youtube.com/user/CS186Berkeley/videos (free)
- *Database Management Systems, 3rd ed.* — Ramakrishnan, Gehrke [PAID]
- *Readings in Database Systems* ("Red Book") — Bailis, Hellerstein, Stonebraker — http://www.redbook.io/ (free)

</details>

<details>
<summary><strong>Web & Application Security</strong></summary>

- PortSwigger Web Security Academy — https://portswigger.net/web-security (free)
- *Web Application Security* — Andrew Hoffman [PAID]
- *The Tangled Web* — Michal Zalewski [PAID]
- *The Web Application Hacker's Handbook, 2nd ed.* — Stuttard, Pinto [PAID]
- *Hacking APIs* — Corey Ball [PAID]
- OWASP Juice Shop — https://owasp.org/www-project-juice-shop/ (free) · WebGoat / DVWA (free)
- Hacker101 CTF (free)

</details>

<details>
<summary><strong>Cryptography</strong></summary>

- *Serious Cryptography, 2nd ed.* — Jean-Philippe Aumasson [PAID]
- Dan Boneh's *Cryptography I* (Coursera) — https://www.coursera.org/learn/crypto (audit free)
- *Crypto 101* — Laurens Van Houtven — https://www.crypto101.io/ (free)
- *A Graduate Course in Applied Cryptography* — Boneh, Shoup — https://toc.cryptobook.us/ (free)
- *Real-World Cryptography* — David Wong [PAID]
- *Cryptography Engineering* — Ferguson, Schneier, Kohno [PAID; reference]
- Cryptopals — https://cryptopals.com/ (free) · CryptoHack — https://cryptohack.org/ (free)

</details>

<details>
<summary><strong>Software Engineering & Secure Development</strong></summary>

- *The Pragmatic Programmer, 20th Anniversary ed.* — David Thomas, Andrew Hunt [PAID]
- *Secure Coding in C and C++* — Robert Seacord [PAID]
- *Building Secure and Reliable Systems* — Google SRE (free PDF)
- OWASP SAMM / Cheat Sheet Series / Dependency-Check (free)
- Semgrep (free) · Trivy (free)

</details>

<details>
<summary><strong>Security Fundamentals & Governance</strong></summary>

- *Security Engineering, 3rd ed.* — Ross Anderson — https://www.cl.cam.ac.uk/~rja14/book.html (free)
- Berkeley CS161 — https://textbook.cs161.org/ (free)
- MIT 6.5660 (formerly 6.858) — https://css.csail.mit.edu/6.5660/ (free)
- *Computer Security: Principles and Practice, 4th ed.* — Stallings, Brown [PAID]
- *Threat Modeling: Designing for Security* — Adam Shostack [PAID]
- MITRE ATT&CK — https://attack.mitre.org/ (free)
- CompTIA Security+ SY0-701 objectives — https://www.comptia.org/en-us/certifications/security/ (free) [Exam: $439]

</details>

<details>
<summary><strong>Defensive Security (Blue Team)</strong></summary>

- CyberDefenders — https://cyberdefenders.org/ (free tier generous)
- LetsDefend — https://letsdefend.io/ (freemium)
- TryHackMe SOC Level 1 path — https://tryhackme.com/path/outline/soclevel1
- *The Practice of Network Security Monitoring* — Richard Bejtlich [PAID]
- *Blue Team Handbook* — Don Murdoch [PAID]
- *Applied Incident Response* — Steve Anson [PAID] · *Intelligence-Driven Incident Response* — Roberts, Brown [PAID]
- CompTIA CySA+ CS0-004 objectives (v4, current since June 2026) — https://www.comptia.org/en-us/certifications/cybersecurity-analyst/v4/ (free) [Exam: $425]
- Security Onion / Wazuh (free) · Malware-Traffic-Analysis.net (free) · Blue Team Labs Online (freemium)

</details>

<details>
<summary><strong>Offensive Security (Red Team)</strong></summary>

- TryHackMe — https://tryhackme.com/ (free tier; premium ~$10.50/mo annual)
- Hack The Box + HTB Academy — https://academy.hackthebox.com/ (free tier; Labs+Academy ~$20–40+/mo combined)
- TCM Security "Practical Ethical Hacking" — https://academy.tcm-sec.com/ (~$30/mo or one-time)
- *Penetration Testing: A Hands-On Introduction to Hacking* — Georgia Weidman [PAID]
- *The Hacker Playbook 3* — Peter Kim [PAID]
- INE Penetration Testing Student / eJPT — https://security.ine.com/ [PAID]
- OffSec PEN-200 / OSCP — https://www.offsec.com/courses/pen-200/ [PAID: $1,749+]
- GOAD Active Directory lab (free) · VulnHub (free) · PentesterLab (freemium)
- IppSec HTB walkthroughs — https://www.youtube.com/c/ippsec (free)

</details>

<details>
<summary><strong>Reverse Engineering & Malware Analysis</strong></summary>

- OpenSecurityTraining2 — https://ost2.fyi/ (free)
- *Practical Malware Analysis* — Sikorski, Honig [PAID]
- *The Ghidra Book* — Eagle, Nance [PAID] · *Ghidra Software Reverse-Engineering for Beginners, 2nd ed.* [PAID]
- *Practical Reverse Engineering* — Dang, Gazet, Bachaalany [PAID; reference]
- Ghidra — https://ghidra-sre.org/ (free) · REMnux — https://remnux.org/ (free) · FLARE-VM (free)
- Nightmare (GuyInATuxedo, free) · pwn.college RE dojos (free)

</details>

<details>
<summary><strong>Cloud & Containers</strong></summary>

- *Container Security* — Liz Rice [PAID]
- *Practical Cloud Security* — Chris Dotson [PAID]
- CloudGoat — https://github.com/RhinoSecurityLabs/cloudgoat (free)
- Kubernetes Goat — https://madhuakula.com/kubernetes-goat/ (free)
- kube-bench / Trivy / Falco (free) · AWS Skill Builder security fundamentals (free tier)

</details>

<details>
<summary><strong>Advanced Security / Binary Exploitation</strong></summary>

- pwn.college — https://pwn.college/ (free)
- ROP Emporium (free) · pwnable.kr / pwnable.tw (free) · AFL++ (free)
- *The Shellcoder's Handbook* [PAID; reference]
- *A Guide to Kernel Exploitation* — Enrico Perla [PAID; reference]
- *The Art of Software Security Assessment* — Dowd, McDonald, Schuh [PAID; reference]

</details>

<details>
<summary><strong>Electives (Distributed Systems, Compilers)</strong></summary>

- *Designing Data-Intensive Applications, 2nd ed.* (2026) — Martin Kleppmann, Chris Riccomini — https://dataintensive.net/ [PAID]
- MIT 6.824 — https://pdos.csail.mit.edu/6.824/schedule.html (free)
- *Crafting Interpreters* — Robert Nystrom — https://craftinginterpreters.com/contents.html (free)

</details>

## Practice platforms

<details>
<summary><strong>Programming practice</strong></summary>

- **Exercism** (free, mentored) — beginner, language fluency. S0–S1.
- **LeetCode** (freemium) — intermediate, interview DS/algorithms. ~100 problems in S1.
- **CSES Problem Set** (free) — structured algorithmic depth, after LeetCode.
- **Codeforces / AtCoder** (free) — advanced contests; optional unless competitive programming appeals.
- **Project Euler** (free) — math + programming crossover, pairs with S2.

</details>

<details>
<summary><strong>Cybersecurity practice</strong></summary>

| Platform | Skill level | Offense/Defense | Cost | Best use | Stage |
|---|---|---|---|---|---|
| OverTheWire | Beginner | Off | Free | CLI + wargame intro | S0, S12 |
| PicoCTF | Beginner | Off | Free | Broad fundamentals | S12 |
| PortSwigger Web Security Academy | Beg–Adv | Off | Free | The web-security backbone | S7, S15 |
| TryHackMe | Beg–Int | Both | ~$10.50/mo annual | Structured ramp | S11, S12 |
| Hack The Box + Academy | Int–Adv | Off | Free tier; ~$20–40+/mo combined | Depth + realism | S12, S15 |
| pwn.college | Int–Adv | Off | Free | Best free binary-exploit/RE curriculum | S4, S13, S15 |
| CyberDefenders | Int | Def | Free tier generous | Blue-team investigations | S11 |
| LetsDefend | Beg–Int | Def | Freemium | SOC alert-triage simulation | S11 |
| Blue Team Labs Online | Int | Def | Freemium | Blue-team practice | S11 |
| OWASP Juice Shop / WebGoat / DVWA | Beg–Int | Off | Free | Local web practice | S6, S7 |
| Root-Me | Beg–Adv | Both | Free | Broad challenge variety | S7, S12 |
| VulnHub | Int | Off | Free | Offline vulnerable VMs | S12 |
| PentesterLab | Int | Off | Freemium | Web exploitation depth | S7, S12 |
| Cryptopals / CryptoHack | Int | — | Free | Crypto hands-on | S8 |
| Malware-Traffic-Analysis.net | Int | Def | Free | Traffic analysis | S5, S11 |
| crackmes.one / ROP Emporium / pwnable.kr | Int–Adv | Off | Free | RE + exploit drills | S13, S15 |

Don't sign up for everything at once. Core paid spend, if any: a few months of TryHackMe around S11–S12, then Hack The Box (Labs + Academy) during S12/S15. Everything else is free.

</details>

## Home lab

Host on your existing machine with QEMU/KVM or VirtualBox. Core VMs: an attack box (Kali/Parrot), one or more targets (Debian/Ubuntu with services), a small Windows + Active Directory environment (GOAD, free), a blue-team stack (Security Onion/Wazuh), and an isolated malware-analysis VM (REMnux/FLARE-VM, no network access). Snapshot everything before any exploitation or malware work.

## Gap analysis

Topics neither TYCS nor the Cybersecurity Mastery Roadmap covered well on their own, added explicitly to close the gap:

- **Threat modeling** (Shostack) — added to S9/S10.
- **Detection engineering** (Sigma, ATT&CK mapping) — added to S11.
- **DevSecOps / supply-chain security** (SBOM, dependency confusion, signing) — added to S9.
- **Secure coding depth** (Seacord for C/C++) — added to S1/S9.
- **Modern web/API attacks** (request smuggling, GraphQL, JWT) — via PortSwigger + *Hacking APIs* in S7.
- **Container/Kubernetes security** (CloudGoat, kube-bench, Falco) — S14; the security roadmap treats cloud only shallowly.
- **Binary exploitation as a taught path** (pwn.college) — S15; neither source teaches this directly, both only gesture at it.
- **Systems-level Linux security** (namespaces, capabilities, seccomp, LSMs) — S4, deeper than either source alone.

## Obsidian compatibility

RH1 originates from an Obsidian vault. This file uses standard GitHub-flavored Markdown so it renders correctly on GitHub; cross-stage references are plain Markdown anchor links (`#stage-4-operating-systems-and-linux`) rather than Obsidian's `[[wikilink]]` syntax, since GitHub doesn't resolve those. If you open this repo in an Obsidian vault, Obsidian will still render these as clickable links — you just won't get Obsidian's backlink graph unless you convert them back to `[[wikilinks]]` locally.

## Contributing

This is a personal, self-directed curriculum, not a community-maintained "awesome list" — curriculum decisions (primary vs. alternative resource, stage sequencing, cert targets) are made against the private master notes in Obsidian and reflected here afterward. That said:

- **Dead links, factual errors, or outdated cert logistics:** open an issue or PR — genuinely useful.
- **"Add resource X" suggestions:** open an issue with the case for it; it may end up as a listed alternative rather than the primary resource.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

The curriculum text in this repository is licensed under the [MIT License](LICENSE). The linked third-party books, courses, and platforms remain under their own respective licenses/terms.

---

_Curriculum sources: [Teach Yourself CS](https://teachyourselfcs.com/) · [Cybersecurity Mastery Roadmap](https://github.com/Hamed233/Cybersecurity-Mastery-Roadmap)_
