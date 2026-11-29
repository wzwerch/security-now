---
type: Concept
title: "Latin square"
description: "An n-by-n grid in which each symbol appears exactly once per row and column, the basis of GRC's Off The Grid cipher."
aliases: ["Latin squares"]
tags: [cryptography, mathematics, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0315.md, ../sources/sn-0316.md]
---

# Latin square

# Summary

In episode 315 (August 2011) Steve explained how designing Off The Grid led him to Latin squares, grids in which each symbol occurs exactly once in every row and column, like a less constrained Sudoku. A 26x26 Latin square turns a paper cipher into a 676-state finite state machine. Nobody knows how many Latin squares larger than 11x11 exist, and the lower bound for 26x26 corresponds to about 1,418 bits. GRC built a Latin Square Workbench page for experimenting, and Steve believes Off The Grid is the first cryptographic use of Latin squares.

In episode 316 (September 2011) Steve explained GRC's Latin square generator. It fills each row with random choices from the characters still allowed, found by ANDing row and column bitmaps, and backtracks on dead ends, remembering failed choices. The last row comes free, and "Get It Done" mode simply restarts a row at the first backtrack. A listener suggested shuffling the rows and columns of a cyclic square, but Steve showed that the resulting (26!)^2 squares fall into closed sets that cannot reach all Latin squares, which is why he built GRC's Latin Squares Workbench. The known lower bound for 26x26 is about 9.3 x 10^426, roughly 2^1418.

# Related

* [Off The Grid](../entities/off-the-grid.md)

# Mentioned in

* [SN 0315 - Off The Grid](../sources/sn-0315.md)
* [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)

# Citations

[1] [SN 0315 - Off The Grid](../sources/sn-0315.md)
[2] [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
