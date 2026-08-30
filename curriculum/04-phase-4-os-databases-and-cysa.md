# Phase 4 — Operating Systems, Databases & Blue Team (→ CySA+)

### U13: Operating Systems

- **Goal:** Understand virtualization, concurrency, and persistence — processes, threads, scheduling, memory, file systems.
- **Track:** [CS]
- **Prerequisites:** [U5: Computer Architecture](02-phase-2-machines-and-security-plus.md#u5-computer-architecture)
- **Primary resource:** *Operating Systems: Three Easy Pieces* by Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau (free) — https://pages.cs.wisc.edu/~remzi/OSTEP/
- **Video lectures:** MIT 6.1810 *Operating System Engineering* (Fall 2024) — https://pdos.csail.mit.edu/6.1810/2024/
- **Practice:** OSTEP homeworks/projects; then extend the **xv6** kernel via the MIT 6.1810 labs — https://pdos.csail.mit.edu/6.1810/2024/ (system calls, page tables, threads, file system).
- **Alternatives:**
  1. *Modern Operating Systems, 4th ed.* by Andrew S. Tanenbaum and Herbert Bos — pick for broad conceptual coverage.
  2. *Operating System Concepts, 10th ed.* by Abraham Silberschatz, Peter B. Galvin, Greg Gagne — pick for the classic, exhaustive reference.
- **Estimated:** ~150 hours, ~13 weeks
- **DONE WHEN:** You complete OSTEP's core projects and ≥4 xv6 labs (including page tables and a syscall lab).
- **Cert mapping:** hard prerequisite for [U15: Malware Analysis and Reverse Engineering](#u15-malware-analysis-and-reverse-engineering) and [U19: Binary Exploitation](05-phase-5-languages-distributed-and-oscp.md#u19-binary-exploitation).

### U14: Databases

- **Goal:** Understand how RDBMS actually work — storage, indexing, query execution, transactions, recovery.
- **Track:** [CS]
- **Prerequisites:** [U5: Computer Architecture](02-phase-2-machines-and-security-plus.md#u5-computer-architecture)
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
- **Prerequisites:** [U5: Computer Architecture](02-phase-2-machines-and-security-plus.md#u5-computer-architecture), [U13: Operating Systems](#u13-operating-systems)
- **Primary resource:** *Practical Malware Analysis* (2012) by Michael Sikorski and Andrew Honig, No Starch Press **[PAID]** — free alternative: **pwn.college** reverse-engineering modules (ASU) — https://pwn.college/
- **Video lectures:** pwn.college lecture videos (free); OALabs walkthroughs — https://www.youtube.com/c/OALabs
- **Practice:** Analyze the *Practical Malware Analysis* lab binaries in an isolated VM using **Ghidra** (https://ghidra-sre.org/), x64dbg, and REMnux (https://remnux.org/). Build a sandboxed analysis VM — never on your host.
- **Alternatives:**
  1. *Practical Reverse Engineering* by Bruce Dang, Alexandre Gazet, Elias Bachaalany — pick for deeper Windows internals + ARM coverage.
  2. begin.re by Ophir Harpaz (free) — https://beginners.re/ — pick for a from-zero RE on-ramp.
- **Estimated:** ~120 hours, ~11 weeks
- **DONE WHEN:** You produce written analysis reports for ≥6 *Practical Malware Analysis* lab samples (static + dynamic).
- **Cert mapping:** CySA+ threat detection; feeds [U20: OSCP (PEN-200)](05-phase-5-languages-distributed-and-oscp.md#u20-oscp-pen-200) tooling fluency.

### U16: SOC and Blue Team (CySA+)

- **Goal:** Detect, triage, and respond — SIEM, log analysis, threat intel, incident response — and certify as an analyst.
- **Track:** [SECURITY]
- **Prerequisites:** [U3: Linux Fundamentals and RHCSA](01-phase-1-foundations-and-linux.md#u3-linux-fundamentals-and-rhcsa), [U11: Web Exploitation](03-phase-3-algorithms-networks-and-ejpt.md#u11-web-exploitation), [U12: Network Pentesting and eJPT](03-phase-3-algorithms-networks-and-ejpt.md#u12-network-pentesting-and-ejpt)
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

[← Phase 3](03-phase-3-algorithms-networks-and-ejpt.md) · [Overview](00-overview.md) · [Phase 5 →](05-phase-5-languages-distributed-and-oscp.md)
