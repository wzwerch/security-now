---
type: Entity
title: "Netalyzr"
description: "ICSI Berkeley's network diagnostic applet that measures bandwidth, buffering and connectivity problems."
aliases: ["ICSI Netalyzr"]
entity_type: service
tags: [networking, diagnostics, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0345.md, ../sources/sn-0346.md]
---

# Netalyzr

# Summary

In 2012 Steve recommended Netalyzr, a Java applet from the International Computer Science Institute at Berkeley, which measures bandwidth, buffering under load, packet reordering and DNS and port handling; it showed 940ms of uplink buffering and over 1,500 reordered packets on Steve's bonded T1s, and listeners briefly overloaded the site.

ICSI thanked TWiT in 2012 for the record traffic Security Now! listeners sent to Netalyzr, which helped its research; listeners found DNS problems and multi-second buffering with it.

# Related

* [Bufferbloat](../concepts/bufferbloat.md)

# Mentioned in

* [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
* [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)

# Citations

[1] [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
[2] [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
