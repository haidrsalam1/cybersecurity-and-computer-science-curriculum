# Phase 2 — Machines & Security+ (→ Security+ SY0-701)

### U5: Computer Architecture

- **Goal:** Build a solid mental model of how a computer works from NAND gates up, then understand systems from a programmer's perspective (memory hierarchy, assembly, linking).
- **Track:** [CS]
- **Prerequisites:** [U1: Programming (SICP Mastery)](01-phase-1-foundations-and-linux.md#u1-programming-sicp-mastery)
- **Primary resource:** *The Elements of Computing Systems, 2nd ed.* (2021) by Noam Nisan and Shimon Schocken (Nand2Tetris) — free materials: https://www.nand2tetris.org/ — then *Computer Systems: A Programmer's Perspective, 3rd ed.* (2015) by Randal E. Bryant and David R. O'Hallaron, chapters 1–6 — http://csapp.cs.cmu.edu/3e/home.html
- **Video lectures:** Berkeley CS 61C "Great Ideas in Computer Architecture" archived lectures — https://archive.org/details/ucberkeley-webcast-PL-XXv-cvA_iCl2-D-FS5mk0jFF6cYSJs_
- **Practice:** Nand2Tetris projects 1–6 (logic gates → CPU → assembler); then the CS:APP labs (Data Lab, Bomb Lab, Attack Lab) — http://csapp.cs.cmu.edu/3e/labs.html. The Attack Lab is your first real taste of memory corruption.
- **Alternatives:**
  1. *Computer Organization and Design, RISC-V ed.* by David A. Patterson and John L. Hennessy — pick for deeper pipelining and memory-hierarchy coverage that Nand2Tetris omits.
  2. Nand2Tetris on Coursera (Hebrew University) **[PAID for cert; audit free]** — https://www.coursera.org/learn/build-a-computer — pick for auto-graded submissions and video lectures.
- **Estimated:** ~160 hours, ~14 weeks
- **DONE WHEN:** Nand2Tetris projects 1–6 pass their tests AND you complete the CS:APP Bomb Lab and Attack Lab.
- **Cert mapping:** none directly, but a hard prerequisite for [U15: Malware Analysis and Reverse Engineering](04-phase-4-os-databases-and-cysa.md#u15-malware-analysis-and-reverse-engineering) and [U19: Binary Exploitation](05-phase-5-languages-distributed-and-oscp.md#u19-binary-exploitation) (OSCP).

### U6: Calculus and Linear Algebra

- **Goal:** Fill the TYCS math gap: single-variable calculus for mathematical maturity, and linear algebra for graphics/ML/crypto foundations.
- **Track:** [MATH]
- **Prerequisites:** [U2: Discrete Mathematics](01-phase-1-foundations-and-linux.md#u2-discrete-mathematics)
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
- **Prerequisites:** [U2: Discrete Mathematics](01-phase-1-foundations-and-linux.md#u2-discrete-mathematics), [U6: Calculus and Linear Algebra](#u6-calculus-and-linear-algebra)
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
- **Prerequisites:** [U4: Security First Principles](01-phase-1-foundations-and-linux.md#u4-security-first-principles), [U8: Applied Cryptography](#u8-applied-cryptography)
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

[← Phase 1](01-phase-1-foundations-and-linux.md) · [Overview](00-overview.md) · [Phase 3 →](03-phase-3-algorithms-networks-and-ejpt.md)
