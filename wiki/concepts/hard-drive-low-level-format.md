---
type: Concept
title: "Hard drive low-level formatting and interleave"
description: "How early hard drives addressed sectors with low-level format IDs and interleave, and why alignment drift made those IDs fail over time."
aliases: ["low-level format", "sector interleave", "long-term drive alignment drift"]
tags: [hard-drives, spinrite, history, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0384.md, ../sources/sn-0385.md]
---

# Hard drive low-level formatting and interleave

# Summary

Episode 384 (2012) replayed Steve's 1990 explanation of low-level formatting: sector IDs recording cylinder, head and sector are laid down once at manufacture, and the controller finds a sector by listening for its ID. Because data written later is rewritten and follows the drive's long-term alignment drift, caused by different metals expanding at different rates and mechanical wear, while the sector IDs are only ever read, the heads eventually miss them and report 'sector not found'; drift also moves tracks relative to fixed surface defects, so defects come and go. Interleave, which placed consecutive sectors apart so the controller had time to process each one, was set at 6:1 by IBM's PC XT and 3:1 by Western Digital's clone controllers. Steve noted that in 2012 PRML encoding and embedded servo positioning had replaced dead-reckoning stepper motors and interleave was obsolete.

Answering listeners in episode 385 (2013), Steve explained what replaced the 1990 design: IDE moved the controller into the drive, hiding geometry and defect lists, then a dedicated servo surface and finally embedded 'wedge' servo bursts, laid down at the factory by servo writers, solved alignment drift. Since then a low-level format command only zeroes sectors, interleave is 1:1, and successive tracks are rotationally skewed to allow time for head switching.

# Related

* [SpinRite](../entities/spinrite.md)
* [Western Digital](../entities/western-digital.md)
* [IBM](../entities/ibm.md)

# Mentioned in

* [SN 0384 - Once Upon a Time](../sources/sn-0384.md)
* [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)

# Citations

[1] [SN 0384 - Once Upon a Time](../sources/sn-0384.md)
[2] [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
