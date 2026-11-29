---
type: Concept
title: "Lithium-ion battery safety"
description: "Charging and design margins that determine lithium-ion life and fire risk."
tags: [battery]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0575.md, ../sources/sn-0577.md, ../sources/sn-0581.md, ../sources/sn-0582.md, ../sources/sn-0311.md, ../sources/sn-0321.md, ../sources/sn-0322.md, ../sources/sn-0324.md, ../sources/sn-0330.md, ../sources/sn-0332.md, ../sources/sn-0338.md]
---

# Lithium-ion battery safety

# Summary

Steve advises avoiding deep discharge and long sits at full charge, and keeping docked laptops near half. Qnovo explains cell failures via lithium crystals bridging thin margins, as in Samsung's Note 7 and hoverboards.

In episode 311 (July 2011) Steve explained laptop battery management. The connector taps every cell so the controller can rebalance cells that drift out of sync. Packs are disabled permanently if any cell falls below about 2 volts and are never charged past 4.2 volts per cell, with separate per-cell overcharge and temperature protection, which is why Charlie Miller's firmware hack could brick packs but probably not make them explode.

In 2011 Steve advised keeping lithium-ion devices such as Kindles and laptops charged rather than running them down, the opposite of NiCd and NiMH practice, since deep discharge shortens their life and protection-circuit drain can drop an idle cell below the point where it can be recharged.

In 2011 Steve explained that lithium-ion voltage drops slightly from 4.2 volts and then stays nearly flat until the very end, so battery gauges track current in and out over time and drift; an occasional full discharge lets the gauge resynchronize, but otherwise cells prefer to stay near full charge.

In October 2011 a listener cited Battery University data that lithium-ion kept at 100 percent at 25 C loses about 20 percent of capacity in a year versus about 4 percent at 40 percent charge; Steve clarified this applies to long-term storage, while devices in daily use should stay plugged in, and noted that lithium-polymer cells share the same chemistry but can be made in prismatic shapes.

In December 2011 Steve said a phone can stay plugged in overnight because battery management charges each cell to its cutoff voltage and then runs the device from AC, and noted the $6.95 Mac utility Watts, which prompts recalibration cycles and can shut a MacBook down at 50 percent for long-term storage.

In December 2011 Steve separated lithium-ion chemistry from its management: the cells must never be trickle-charged, so chargers stop at a terminal voltage, and Samsung's "unplug charger" prompt simply shifts that management to the user. Because charging stops when any series cell is full, imbalanced cells can leave a pack at 98 percent, which full conditioning cycles can help.

In February 2012 Steve stressed that lithium-ion batteries hate heat, which ages them quickly and makes responsible devices refuse to charge, so a phone used as a car GPS is better mounted on an air-conditioning vent than in direct sun.

# Related

* [Qnovo](../entities/qnovo.md)
* [Samsung](../entities/samsung.md)

# Mentioned in

* [SN 0575 - Pegasus & Trident](../sources/sn-0575.md)
* [SN 0577 - Listener Feedback #239](../sources/sn-0577.md)
* [SN 0581 - Yahoo & Primal Worries](../sources/sn-0581.md)
* [SN 0582 - Listener Feedback #241](../sources/sn-0582.md)
* [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
* [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
* [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
* [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
* [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
* [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
* [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)

# Citations

[1] [SN 0575 - Pegasus & Trident](../sources/sn-0575.md)
[2] [SN 0577 - Listener Feedback #239](../sources/sn-0577.md)
[3] [SN 0581 - Yahoo & Primal Worries](../sources/sn-0581.md)
[4] [SN 0582 - Listener Feedback #241](../sources/sn-0582.md)
[5] [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
[6] [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
[7] [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
[8] [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
[9] [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
[10] [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
[11] [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
