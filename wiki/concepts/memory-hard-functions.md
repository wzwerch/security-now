---
type: Concept
title: "Memory-hard functions"
description: "Password-hashing and proof-of-work functions that require large amounts of memory, making massive hardware acceleration impractical."
tags: [passwords, cryptography, hashing, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0310.md, ../sources/sn-0388.md, ../sources/sn-0391.md, ../sources/sn-0393.md]
---

# Memory-hard functions

# Summary

In episode 310 (July 2011) Steve explained memory-hard functions. FPGAs can lay out thousands of SHA-256 engines in silicon, collapsing defenses like WPA's 4,096 iterations. A function that needs a large private block of memory, such as a gigabyte, for each evaluation cannot be massively parallelized that way, which made it the leading edge of password-cracking defense.

Episode 388 (January 2013) explained memory-hard problems. Iterated hashing such as PBKDF2 only scales cost linearly in time and can be loop-unrolled into a hardware pipeline of hash units that, once full, emits one guess per cycle. A memory-hard function instead fills a large region, gigabytes in Steve's example, with pseudorandom data derived from the password, then makes a data-dependent pseudorandom walk through it, so the whole array must be present; recomputing it without memory is possible but enormously slower. Because memory takes chip area, attack hardware costs rise by roughly 2,000 to 20,000 times, and the defense does not erode as chips shrink.

Listener questions in episode 391 (2013): a web farm can afford a memory-hard login check taking about a second, since that is negligible over a user's session while slowing attackers billions of times relative to fast hashes; and the work cannot be split across pipelined FPGAs sharing one memory, because each step's address comes from the contents of the previous cell, forcing a strictly sequential path.

In episode 393 (2013) Steve corrected a listener who thought iterated hashing could not be pipelined: stage N+1 takes stage N's output, exactly as in CPU pipelines and loop unrolling, so iteration alone does not stop hardware acceleration, which is why memory-hard designs matter.

# Related

* [Password-based key derivation](key-derivation-function.md)
* [Scrypt](scrypt.md)
* [Litecoin](../entities/litecoin.md)

# Mentioned in

* [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
* [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
* [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)

# Citations

[1] [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
[2] [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
[3] [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
[4] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
