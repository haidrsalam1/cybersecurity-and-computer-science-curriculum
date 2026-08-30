# Phase 5 — Languages, Distributed Systems & Offensive Mastery (→ OSCP)

### U17: Languages and Compilers

- **Goal:** Understand how languages and compilers work by building an interpreter, so you learn new languages faster and write better code.
- **Track:** [CS]
- **Prerequisites:** [U1: Programming (SICP Mastery)](01-phase-1-foundations-and-linux.md#u1-programming-sicp-mastery), [U9: Algorithms and Data Structures](03-phase-3-algorithms-networks-and-ejpt.md#u9-algorithms-and-data-structures)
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
- **Prerequisites:** [U10: Computer Networking](03-phase-3-algorithms-networks-and-ejpt.md#u10-computer-networking), [U13: Operating Systems](04-phase-4-os-databases-and-cysa.md#u13-operating-systems)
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
- **Prerequisites:** [U5: Computer Architecture](02-phase-2-machines-and-security-plus.md#u5-computer-architecture), [U13: Operating Systems](04-phase-4-os-databases-and-cysa.md#u13-operating-systems) (and C from CS:APP)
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
- **Prerequisites:** [U12: Network Pentesting and eJPT](03-phase-3-algorithms-networks-and-ejpt.md#u12-network-pentesting-and-ejpt), [U15: Malware Analysis and Reverse Engineering](04-phase-4-os-databases-and-cysa.md#u15-malware-analysis-and-reverse-engineering), [U16: SOC and Blue Team (CySA+)](04-phase-4-os-databases-and-cysa.md#u16-soc-and-blue-team-cysa), [U19: Binary Exploitation](#u19-binary-exploitation)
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

[← Phase 4](04-phase-4-os-databases-and-cysa.md) · [Overview](00-overview.md) · [Resources →](resources.md)
