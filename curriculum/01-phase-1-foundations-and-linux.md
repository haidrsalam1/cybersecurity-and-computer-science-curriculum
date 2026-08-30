# Phase 1 — Foundations & Linux (→ RHCSA)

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
- **Cert mapping:** underpins [U8: Applied Cryptography](02-phase-2-machines-and-security-plus.md#u8-applied-cryptography) → Security+ and OSCP crypto tasks.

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
- **Cert mapping:** **RHCSA EX200** (whole unit). Also grounds Linux privilege-escalation work in [U12: Network Pentesting and eJPT](03-phase-3-algorithms-networks-and-ejpt.md#u12-network-pentesting-and-ejpt) and [U20: OSCP (PEN-200)](05-phase-5-languages-distributed-and-oscp.md#u20-oscp-pen-200).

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
- **Cert mapping:** feeds directly into [U7: CompTIA Security+ (SY0-701)](02-phase-2-machines-and-security-plus.md#u7-comptia-security-sy0-701).

---

[← Overview](00-overview.md) · [Phase 2 →](02-phase-2-machines-and-security-plus.md)
