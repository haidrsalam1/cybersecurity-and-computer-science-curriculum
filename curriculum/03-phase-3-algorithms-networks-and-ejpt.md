# Phase 3 — Algorithms, Networks & Junior Pentest (→ eJPT)

### U9: Algorithms and Data Structures

- **Goal:** Master ubiquitous data structures and algorithmic problem-solving.
- **Track:** [CS]
- **Prerequisites:** [U1: Programming (SICP Mastery)](01-phase-1-foundations-and-linux.md#u1-programming-sicp-mastery), [U2: Discrete Mathematics](01-phase-1-foundations-and-linux.md#u2-discrete-mathematics)
- **Primary resource:** *The Algorithm Design Manual, 3rd ed.* (2020) by Steven S. Skiena — https://www.algorist.com/
- **Video lectures:** Steven Skiena's Stony Brook CSE 373 Analysis of Algorithms lectures — https://www3.cs.stonybrook.edu/~skiena/373/videos/
- **Practice:** ~100 curated LeetCode problems across arrays, trees, graphs, DP — https://leetcode.com/ ; plus the ADM "war stories" and exercises. Keep *How to Solve It* by George Pólya beside you.
- **Alternatives:**
  1. *Algorithms Illuminated* by Tim Roughgarden (free videos) — https://www.algorithmsilluminated.org/ — pick for cleaner lecture pacing and divide-and-conquer emphasis.
  2. *Introduction to Algorithms, 4th ed.* by Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest, Clifford Stein (CLRS) — pick for rigorous proofs and reference completeness.
- **Estimated:** ~140 hours, ~12 weeks
- **DONE WHEN:** You've read ADM Part I and solved 100 LeetCode problems (tracked in Obsidian by category).
- **Cert mapping:** none directly; prereq for [U17: Languages and Compilers](05-phase-5-languages-distributed-and-oscp.md#u17-languages-and-compilers).

### U10: Computer Networking

- **Goal:** Understand the Internet top-down: application → transport → network → link, and be able to read protocol specs.
- **Track:** [CS]
- **Prerequisites:** [U1: Programming (SICP Mastery)](01-phase-1-foundations-and-linux.md#u1-programming-sicp-mastery)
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
- **Prerequisites:** [U3: Linux Fundamentals and RHCSA](01-phase-1-foundations-and-linux.md#u3-linux-fundamentals-and-rhcsa), [U10: Computer Networking](#u10-computer-networking), [U7: CompTIA Security+ (SY0-701)](02-phase-2-machines-and-security-plus.md#u7-comptia-security-sy0-701)
- **Primary resource:** INE **Penetration Testing Student (PTS)** learning path (bundled with eJPT) **[PAID, INE subscription ~$299/yr or $249 voucher]** — https://security.ine.com/ — free alternative: **TryHackMe Jr Penetration Tester path** (free tier + ~$10.50/mo premium) — https://tryhackme.com/path/outline/jrpenetrationtester
- **Video lectures:** INE PTS videos (paid) or TryHackMe path walkthroughs
- **Practice:** Build enumeration muscle on **Metasploitable** (https://sourceforge.net/projects/metasploitable/) and free Hack The Box / TryHackMe machines; drill Nmap → service exploitation → pivoting → basic post-exploitation.
- **Alternatives:**
  1. *Penetration Testing: A Hands-On Introduction to Hacking* by Georgia Weidman — pick for a rigorous, book-length methodology grounding.
  2. TryHackMe "Complete Beginner" + "Offensive Pentesting" paths — pick for the most affordable guided ramp.
- **Estimated:** ~120 hours, ~11 weeks
- **DONE WHEN:** You compromise a multi-host lab network end-to-end with a written report, then **pass the eJPT** (48-hour hands-on, 35 questions, 70%). Note: the eJPT credential is valid 3 years from issue.
- **Cert mapping:** **eJPT** (whole unit); foundation for [U20: OSCP (PEN-200)](05-phase-5-languages-distributed-and-oscp.md#u20-oscp-pen-200).

---

[← Phase 2](02-phase-2-machines-and-security-plus.md) · [Overview](00-overview.md) · [Phase 4 →](04-phase-4-os-databases-and-cysa.md)
