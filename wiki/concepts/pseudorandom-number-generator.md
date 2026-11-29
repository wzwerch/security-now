---
type: Concept
title: "Pseudorandom number generators"
description: "Algorithms producing random-looking numbers; unpredictable seeding is what security needs."
aliases: ["PRNG"]
tags: [cryptography, random-numbers, security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0980.md, ../sources/sn-0634.md, ../sources/sn-0533.md, ../sources/sn-0539.md, ../sources/sn-0417.md, ../sources/sn-0422.md, ../sources/sn-0425.md, ../sources/sn-0433.md, ../sources/sn-0434.md, ../sources/sn-0435.md, ../sources/sn-0441.md, ../sources/sn-0450.md, ../sources/sn-0455.md, ../sources/sn-1101.md, ../sources/sn-0301.md, ../sources/sn-0310.md, ../sources/sn-0316.md, ../sources/sn-0317.md, ../sources/sn-0320.md, ../sources/sn-0340.md, ../sources/sn-0390.md]
---

# Pseudorandom number generators

# Summary

RoboForm's time-seeded generator showed how a scrambled clock can make 20-character passwords guessable. Steve stresses entropy harvesting and hardware noise sources.

DUHK exploited ANSI X9.31 use with hard-coded keys.

Linux.Encoder used a time-seeded libc rand(), allowing recovery of keys; Juniper's generator weakness allowed decryption.

Android duplicate randoms leaked Bitcoin keys; entropy mixing keeps generators safe.

Duplicate server keys from low boot-time entropy, FreeBSD's move to Yarrow, hardware generators, and decentralised 256-bit identities depending on randomness.

Intel's hardware generator seeds a PRNG; SQRL harvests many sources.

Claude showed the NIST ECDSA curve seeds came from lrand48 seeded with 1997-98 Unix timestamps, recovering state via lattice methods (#1101).

In episode 301 (May 2011), part 2 of the Going Random series, Steve explained that deterministic computers need pseudorandom generators with a large state. A 32-bit linear congruential generator is trivially predictable. Netscape's first SSL seeded from time of day and process ID and was broken. In 2007 researchers showed that Windows 2000/XP's generator was predictable from a snapshot of its state. Fortuna hashes an entropy pool into an AES key that encrypts a counter, rekeying before the counter can wrap. Steve also listed NIST's randomness test suite.

In episode 310 (July 2011) Steve explained that weak random functions in languages such as BASIC fail mainly because of poor seeding, so hashing their output does not add entropy. He described combining a strong server-supplied seed with client-side entropy and explained that randomness matters because TLS uses public-key crypto only to send a randomly generated symmetric session key.

In episode 316 (September 2011) Steve explained why an AES-counter generator was not enough for Off The Grid. With a 256-bit key and 128-bit counter it has only 384 bits of state, so it cannot reach all of the roughly 2^1418 possible 26x26 Latin squares. He was building an "ultra-high entropy" generator with a 1,536-bit state, based on work by the designer of the diehard randomness tests, and would hand it to GRC's Thinktank newsgroup for testing.

In September 2011 (episode 317) Steve's new JavaScript pseudorandom generator with 1,536 bits of state, built for Off The Grid, passed the diehard and Dieharder test batteries run by GRC Thinktank members on gigabytes of output. He offered it free for anyone to use.

In 2011 Steve distinguished two aspects of a PRNG: the entropy it is seeded with and the quality of the stream it produces once seeded. Software cannot create entropy, so his Off The Grid generator would combine a seed from GRC with locally gathered entropy rather than rely on browsers' uneven JavaScript generators.

Episode 340 (2012) traced the shared-prime RSA keys found on the Internet to random number generators that were not seeded with enough entropy. Steve explained the idea of an entropy pool fed by packet timing, keystrokes and mouse movement, noted that busy SSL servers constantly drain it, and urged that key generation use the best entropy sources money can buy.

Episode 390 (2013) noted that many JavaScript implementations have poor random number generators, a problem for browser crypto such as Mega's; Steve described how his Off The Grid page sends good server entropy with the page and mixes in local mouse, keyboard and machine entropy so neither source alone determines the result.

# Related

* [RoboForm](../entities/roboform.md)
* [ROCA (Return of Coppersmith's Attack)](roca-vulnerability.md)
* [Dual EC DRBG and Extended Random](dual-ec-drbg.md)
* [Hardware entropy sources](hardware-entropy.md)
* [SQRL](../entities/sqrl.md)

# Mentioned in

* [SN 0980 - The Mixed Blessing of a Crappy PRNG](../sources/sn-0980.md)
* [SN 634 - IoT Flash Botnets](../sources/sn-0634.md)
* [SN 0533 - Listener Feedback #222](../sources/sn-0533.md)
* [SN 0539 - Listener Feedback #226](../sources/sn-0539.md)
* [SN 0417 - Listener Feedback #173](../sources/sn-0417.md)
* [SN 0422 - Listener Feedback #175](../sources/sn-0422.md)
* [SN 0425 - SQRL Q&A #176](../sources/sn-0425.md)
* [SN 0433 - BULLRUN: Breaking SSL](../sources/sn-0433.md)
* [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
* [SN 0435 - Listener Feedback #180](../sources/sn-0435.md)
* [SN 0441 - Password Policies](../sources/sn-0441.md)
* [SN 0450 - How the Heartbleeds](../sources/sn-0450.md)
* [SN 0455 - Listener Feedback #187](../sources/sn-0455.md)
* [SN 1101 - ECDSA'S CURVES ORIGIN](../sources/sn-1101.md)
* [SN 0301 - Going Random, Part 2 of 2](../sources/sn-0301.md)
* [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
* [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
* [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
* [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
* [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)

# Citations

[1] [SN 0980 - The Mixed Blessing of a Crappy PRNG](../sources/sn-0980.md)
[2] [SN 634 - IoT Flash Botnets](../sources/sn-0634.md)
[3] [SN 0533 - Listener Feedback #222](../sources/sn-0533.md)
[4] [SN 0539 - Listener Feedback #226](../sources/sn-0539.md)
[5] [SN 0417 - Listener Feedback #173](../sources/sn-0417.md)
[6] [SN 0422 - Listener Feedback #175](../sources/sn-0422.md)
[7] [SN 0425 - SQRL Q&A #176](../sources/sn-0425.md)
[8] [SN 0433 - BULLRUN: Breaking SSL](../sources/sn-0433.md)
[9] [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
[10] [SN 0435 - Listener Feedback #180](../sources/sn-0435.md)
[11] [SN 0441 - Password Policies](../sources/sn-0441.md)
[12] [SN 0450 - How the Heartbleeds](../sources/sn-0450.md)
[13] [SN 0455 - Listener Feedback #187](../sources/sn-0455.md)
[14] [SN 1101 - ECDSA'S CURVES ORIGIN](../sources/sn-1101.md)
[15] [SN 0301 - Going Random, Part 2 of 2](../sources/sn-0301.md)
[16] [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
[17] [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
[18] [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
[19] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
[20] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
[21] [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
