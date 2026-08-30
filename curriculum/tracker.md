# Progress Tracker

## Progress table

| Phase | Units | Target cert | Status | Start | Finish |
|---|---|---|---|---|---|
| 1 Foundations & Linux | U1–U4 | RHCSA EX200 | ☐ |  |  |
| 2 Machines & Security+ | U5–U8 | Security+ SY0-701 | ☐ |  |  |
| 3 Algorithms, Networks & eJPT | U9–U12 | eJPT | ☐ |  |  |
| 4 OS, DB & Blue Team | U13–U16 | CySA+ CS0-003 | ☐ |  |  |
| 5 Languages, Distributed & OSCP | U17–U20 | OSCP | ☐ |  |  |

## Phase 1 — Foundations & Linux

- [ ] U1 Programming — SICP Mastery — start: ____ finish: ____
- [ ] U2 Discrete Mathematics — start: ____ finish: ____
- [ ] U3 Linux Fundamentals & RHCSA — start: ____ finish: ____
- [ ] U4 Security First Principles — start: ____ finish: ____
- [ ] ★ Pass RHCSA EX200 — date: ____

## Phase 2 — Machines & Security+

- [ ] U5 Computer Architecture — start: ____ finish: ____
- [ ] U6 Calculus & Linear Algebra — start: ____ finish: ____
- [ ] U8 Applied Cryptography — start: ____ finish: ____
- [ ] U7 CompTIA Security+ — start: ____ finish: ____
- [ ] ★ Pass Security+ SY0-701 — date: ____

## Phase 3 — Algorithms, Networks & eJPT

- [ ] U9 Algorithms & Data Structures — start: ____ finish: ____
- [ ] U10 Computer Networking — start: ____ finish: ____
- [ ] U11 Web Exploitation — start: ____ finish: ____
- [ ] U12 Network Pentesting & eJPT — start: ____ finish: ____
- [ ] ★ Pass eJPT — date: ____

## Phase 4 — OS, Databases & Blue Team

- [ ] U13 Operating Systems — start: ____ finish: ____
- [ ] U14 Databases — start: ____ finish: ____
- [ ] U15 Malware Analysis & Reverse Engineering — start: ____ finish: ____
- [ ] U16 SOC / Blue Team & CySA+ — start: ____ finish: ____
- [ ] ★ Pass CySA+ CS0-003 — date: ____

## Phase 5 — Languages, Distributed Systems & OSCP

- [ ] U17 Languages & Compilers — start: ____ finish: ____
- [ ] U18 Distributed Systems — start: ____ finish: ____
- [ ] U19 Binary Exploitation — start: ____ finish: ____
- [ ] U20 OSCP / PEN-200 — start: ____ finish: ____
- [ ] ★ Pass OSCP — date: ____

---

## Recommendations (staged, with change-thresholds)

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

## Caveats

- **Verify all cert logistics at booking.** RHCSA duration is reported inconsistently for 2026 (150 min per rhcsatest.com vs 180 min per other training sites); Security+ retirement is a CompTIA *estimate* (~2026); eJPT is valid 3 years (some third-party pages wrongly say "lifetime"). Prices are US list prices as of Aug 2026 and shift by region and promotion.
- **RHEL version:** Red Hat's official EX200 page (last published July 2026) states the exam is based on **RHEL 10**, and the objectives now include Flatpak while dropping the RHEL 9-era Podman/containers domain. Use AlmaLinux/Rocky **10** for lab alignment; older van Vugt (RHEL 9) and Paul Browning (older) materials are still useful but not perfectly current.
- **Paid vs free:** every paid item ([PAID]) has a free alternative listed. The genuinely unavoidable paid items are the **exam fees themselves** (RHCSA, Security+, eJPT, CySA+, OSCP) — there is no free path to the credentials, only to the knowledge.
- **Time estimates are effort hours, not calendar certainty.** They assume the ~22 h/week pace holds; illness, work crunch, and exam retakes will extend the ~3-year calendar. The hour figures are planning approximations, not measured data.
- **Editions/URLs drift.** Book editions (e.g., van Vugt's cert guide, Aumasson's *Serious Cryptography*) update roughly every 1–3 years; TYCS advises that older editions of stable textbooks are usually fine and cheaper. Course pages (MIT 6.1810, CS144, CS186) refresh yearly — the linked years are the latest verified as of Aug 2026; browse the parent path if a year rolls over.
- **Sequencing is a default, not a straitjacket.** TYCS itself notes the subjects overlap and refer to each other cyclically; the hard dependencies are the ones drawn in the [dependency graph](00-overview.md#dependency-graph) (architecture before OS/binary exploitation; networking before web/network exploitation; math before crypto; OS before malware analysis). Within those constraints, reorder freely.

---

[← Resources](resources.md) · [Overview](00-overview.md)
