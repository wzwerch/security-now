---
type: Concept
title: "Scrypt"
description: "Memory-hard key derivation."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0424.md, ../sources/sn-0425.md, ../sources/sn-0357.md, ../sources/sn-0383.md, ../sources/sn-0388.md]
---

# Scrypt

# Summary

Used by SQRL: about 1 second to unlock and 60 seconds for exports.

In 2012 Steve described the memory-hard functions pioneered by Tarsnap's Colin Percival as the future of password storage: algorithms that need large amounts of RAM and resist parallel and pipelined execution, so cracking hardware cannot pack many instances onto a chip.

In episode 383 (December 2012) a listener proposed memory-hard key stretching: scrypt, designed by Tarsnap's author, requires so much fast memory that a hardware cracker would cost about 20,000 times more than one for PBKDF2. Steve noted scrypt was heading to an IETF RFC and serves as proof of work for a non-bitcoin currency, and announced 'memory hard problems' as the next episode's topic.

In episode 388 (2013) Steve presented scrypt, developed by Colin Percival, author of Tarsnap, as a memory-hard key derivation function on track to become an IETF standard for protecting passwords against brute force, because no FPGA or GPU array can speed up a computation that needs a large, constantly accessed block of memory.

# Related

* [SQRL](../entities/sqrl.md)

# Mentioned in

* [SN 0424 - SQRL](../sources/sn-0424.md)
* [SN 0425 - SQRL Q&A #176](../sources/sn-0425.md)
* [SN 0357 - Flame On!](../sources/sn-0357.md)
* [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
* [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)

# Citations

[1] [SN 0424 - SQRL](../sources/sn-0424.md)
[2] [SN 0425 - SQRL Q&A #176](../sources/sn-0425.md)
[3] [SN 0357 - Flame On!](../sources/sn-0357.md)
[4] [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
[5] [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
