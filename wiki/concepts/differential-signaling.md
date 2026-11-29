---
type: Concept
title: "Differential signaling and Manchester coding"
description: "How twisted-pair Ethernet cancels noise and keeps bits self-clocking."
aliases: ["twisted pair", "Manchester code", "common-mode noise"]
tags: [networking, ethernet, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0389.md]
---

# Differential signaling and Manchester coding

# Summary

Answering a listener in episode 389 (2013), Steve explained how Ethernet carries data: twisted pairs pick up the same interference, so the receiver looks only at the voltage difference between the wires and ignores common-mode noise; 10Base-T then uses self-clocking Manchester coding, where a transition early or late in each bit cell encodes a one or a zero, so long runs of identical bits stay countable. Checksums and retransmission cover errors, unlike disks, which must embed error correction.

# Related

* [Hard drive low-level formatting and interleave](hard-drive-low-level-format.md)

# Mentioned in

* [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)

# Citations

[1] [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)
