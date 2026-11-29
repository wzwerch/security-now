---
type: Synthesis
title: "Off The Grid development (2011)"
description: "Timeline of Steve Gibson's design and release of the Off The Grid paper password system."
tags: [passwords, grc, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0313.md, ../sources/sn-0314.md, ../sources/sn-0315.md, ../sources/sn-0316.md, ../sources/sn-0317.md, ../sources/sn-0318.md, ../sources/sn-0320.md, ../sources/sn-0323.md, ../sources/sn-0324.md, ../sources/sn-0325.md, ../sources/sn-0327.md, ../sources/sn-0329.md]
---

# Off The Grid development (2011)

# Overview

Timeline of Steve Gibson's design and release of the Off The Grid paper password system.

# Timeline

* **#313 (2011-08-11)** — Steve reveals Off The Grid, a paper grid that turns domain names into per-site passwords with no technology at use time, and promises it within weeks. ([source](../sources/sn-0313.md))
* **#314 (2011-08-18)** — Steve explains that Off The Grid began right after Password Haystacks to give per-site passwords with nothing stored, and schedules its unveiling in studio. ([source](../sources/sn-0314.md))
* **#315 (2011-08-25)** — Steve unveils Off The Grid in studio: a paper 26x26 Latin square that turns the first six characters of a domain into a 12-character password, with GRC's grid generator and Latin Square Workbench. ([source](../sources/sn-0315.md))
* **#316 (2011-09-01)** — Listener Q&A covers grid theft, salting, alternate starting rows, the abandoned interleaved design, the backtracking generator and a 1,536-bit PRNG in development. ([source](../sources/sn-0316.md))
* **#317 (2011-09-08)** — Steve's 1,536-bit JavaScript PRNG for generating Off The Grid grids passes the diehard and Dieharder tests. ([source](../sources/sn-0317.md))
* **#318 (2011-09-15)** — Steve adds a final random row and column permutation to remove generation bias and outlines an encrypted-key design for phone apps. ([source](../sources/sn-0318.md))
* **#320 (2011-09-29)** — Steve explains how Off The Grid's proven PRNG will be seeded from GRC and local entropy, and why an app version still keeps the paper grid as a backup. ([source](../sources/sn-0320.md))
* **#323 (2011-10-20)** — Steve reports the PRNG and GRC-supplied entropy are integrated and a visible key now reproduces the same grid, leaving only the printing interface. ([source](../sources/sn-0323.md))
* **#324 (2011-10-27)** — Steve posts a screenshot of the grid customization interface and expects to finish Off The Grid the following week. ([source](../sources/sn-0324.md))
* **#325 (2011-11-03)** — Off The Grid is functional; newsgroup feedback is driving final interface changes. ([source](../sources/sn-0325.md))
* **#327 (2011-11-17)** — Steve reports Off The Grid's technology and grid printing are finished, with only documentation and public pages remaining. ([source](../sources/sn-0327.md))
* **#329 (2011-12-01)** — The Off The Grid printing page is finalized at GRC.com/offthegrid, pending documentation. ([source](../sources/sn-0329.md))

# Related

* [Off The Grid](../entities/off-the-grid.md)
* [Latin square](../concepts/latin-square.md)

# Citations

[1] [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
[2] [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
[3] [SN 0315 - Off The Grid](../sources/sn-0315.md)
[4] [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
[5] [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
[6] [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
[7] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
[8] [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
[9] [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
[10] [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
[11] [SN 0327 - Internet Privacy Update](../sources/sn-0327.md)
[12] [SN 0329 - BrowserID](../sources/sn-0329.md)
