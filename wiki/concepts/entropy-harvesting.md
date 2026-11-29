---
type: Concept
title: "Entropy harvesting"
description: "Collecting unpredictable data for random number generation."
tags: [random, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0456.md, ../sources/sn-0457.md, ../sources/sn-0466.md, ../sources/sn-0301.md]
---

# Entropy harvesting

# Summary

SN 456: SQRL streams system timers, process stats, OS crypto RNG, RdRand and RDTSC into SHA-512 and finalises on demand; camera noise is another source.

Episode 301 (May 2011) explained entropy harvesting. Sampling the low bits of a gigahertz CPU cycle counter when packets arrive, disk sectors complete, the mouse moves, keys are pressed or the display interrupts gives unpredictable values. These are poured into an entropy pool until there is enough to reseed the generator. GRC's JavaScript page combines a 256-bit seed from GRC with client-side timing and input events so the result diverges from anything GRC knows.

# Related

* [Pseudorandom number generators](pseudorandom-number-generator.md)
* [Hardware entropy sources](hardware-entropy.md)

# Mentioned in

* [SN 0456 - Harvesting Entropy](../sources/sn-0456.md)
* [SN 0457 - Listener Feedback #188](../sources/sn-0457.md)
* [SN 0466 - Listener Feedback #193](../sources/sn-0466.md)
* [SN 0301 - Going Random, Part 2 of 2](../sources/sn-0301.md)

# Citations

[1] [SN 0456 - Harvesting Entropy](../sources/sn-0456.md)
[2] [SN 0457 - Listener Feedback #188](../sources/sn-0457.md)
[3] [SN 0466 - Listener Feedback #193](../sources/sn-0466.md)
[4] [SN 0301 - Going Random, Part 2 of 2](../sources/sn-0301.md)
