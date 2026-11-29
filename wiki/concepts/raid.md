---
type: Concept
title: "RAID"
description: "Redundant disk arrays using XOR parity to survive drive failure."
aliases: ["RAID 5", "RAID 6"]
tags: [storage]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0570.md, ../sources/sn-0572.md, ../sources/sn-0470.md, ../sources/sn-0471.md, ../sources/sn-0473.md, ../sources/sn-0475.md, ../sources/sn-0336.md, ../sources/sn-0391.md, ../sources/sn-0393.md]
---

# RAID

# Summary

Steve explains XOR parity across drives, why RAID 6 adds a second redundancy as arrays and rebuild times grow, and how the last-failed drive in a degraded array holds the freshest data (relevant to SpinRite recovery).

Steve argues RAID 5 rebuilds risk read errors on huge drives and prefers RAID 6; SpinRite cannot see behind hardware RAID.

In January 2012 Steve explained choosing RAID 6 over RAID 10 for GRC's new four-drive SSD server: both give twice a single drive's capacity, but RAID 6's two parity drives survive any two failures at the same spot, and a hardware controller with a battery-backed write-back cache hides the parity overhead, especially for a read-heavy web server whose site fits in under 4GB of RAM.

In episode 391 (2013) Steve explained why he uses RAID 6 rather than RAID 10 on four drives: RAID 10 (striping plus mirroring) is faster, but two of the six possible two-drive failures destroy it, while RAID 6 survives any two; RAID 0 striping multiplies the chance of losing everything. A battery-backed write-back cache hides RAID 6's parity overhead.

Asked in episode 393 (2013) whether a large RAID cache adds risk, Steve explained his controller monitors its lithium battery, monthly switches to write-through while it drains and recharges it, emails reports, and that he keeps an entire identical spare server in case the controller itself fails.

# Related

* [Drobo](../entities/drobo.md)
* [ZFS](../entities/zfs.md)
* [SpinRite](../entities/spinrite.md)

# Mentioned in

* [SN 0570 - Listener Feedback #238](../sources/sn-0570.md)
* [SN 0572 - DEF CON & Black Hat, Part 1](../sources/sn-0572.md)
* [SN 0470 - Listener Feedback #195](../sources/sn-0470.md)
* [SN 0471 - PGP: Time for an Upgrade?](../sources/sn-0471.md)
* [SN 0473 - Google vs. SHA-1](../sources/sn-0473.md)
* [SN 0475 - Shocked by the Shell](../sources/sn-0475.md)
* [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)
* [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)

# Citations

[1] [SN 0570 - Listener Feedback #238](../sources/sn-0570.md)
[2] [SN 0572 - DEF CON & Black Hat, Part 1](../sources/sn-0572.md)
[3] [SN 0470 - Listener Feedback #195](../sources/sn-0470.md)
[4] [SN 0471 - PGP: Time for an Upgrade?](../sources/sn-0471.md)
[5] [SN 0473 - Google vs. SHA-1](../sources/sn-0473.md)
[6] [SN 0475 - Shocked by the Shell](../sources/sn-0475.md)
[7] [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)
[8] [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
[9] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
