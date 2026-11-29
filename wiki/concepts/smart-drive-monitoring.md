---
type: Concept
title: "S.M.A.R.T. drive monitoring"
description: "Hard drive self-monitoring standard that reports limited health data such as relocated sectors."
aliases: ["SMART", "Self-Monitoring Analysis and Reporting Technology"]
tags: [storage, hard-drives, spinrite, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0346.md, ../sources/sn-0353.md, ../sources/sn-0385.md]
---

# S.M.A.R.T. drive monitoring

# Summary

In 2012 Steve explained that drives keep spare sectors at the end of each track and shift data down to skip bad spots, and that SMART exists because Compaq, which used SpinRite to qualify incoming drives, forced manufacturers to report drive health. He called SMART a weak specification that reveals little beyond a relocated-sector health indicator, which SpinRite monitors during its work.

In 2012 a listener used SpinRite's SMART page to spot millions of seek and ECC-corrected errors on two overheating drives, compared them with a similar healthy machine, and replaced them, curing both computers' slowness; Steve noted the constant head servoing generated the heat.

In episode 385 (2013) Steve explained that SMART (Self-Monitoring Analysis and Reporting Technology) arose when OEMs such as Compaq needed visibility into IDE drives, but manufacturers provided as little as they could. It only reveals much while the drive is working, which is why SpinRite 6 monitors SMART during a scan and shows error correction per megabyte. He also described grown defects: latent flaws worsen as the head's air bearing flexes the platter, and the drive relocates a sector to a spare once its error correction load becomes worrying.

# Related

* [SpinRite](../entities/spinrite.md)
* [Hard drive low-level formatting and interleave](hard-drive-low-level-format.md)

# Mentioned in

* [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
* [SN 0353 - DMARC - eMail Security](../sources/sn-0353.md)
* [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)

# Citations

[1] [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
[2] [SN 0353 - DMARC - eMail Security](../sources/sn-0353.md)
[3] [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
