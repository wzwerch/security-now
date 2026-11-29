---
type: Concept
title: "SHA-3"
description: "NIST's successor hash standard chosen by public competition in 2012."
aliases: ["SHA-3 competition"]
tags: [cryptography, hashing, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0371.md, ../sources/sn-0372.md]
---

# SHA-3

# Summary

In September 2012 Steve reported that NIST's six-year SHA-3 competition had narrowed 64 entrants to five, including Bruce Schneier's Skein based on Threefish. Schneier argued SHA-512 was holding up so well that none of the finalists justified switching unless speed or size were critical.

On October 2, 2012 NIST chose Keccak, co-designed by one of the Rijndael (AES) designers, as SHA-3. Steve described its sponge construction (message blocks XORed into a 5x5 array of words, up to 1,600 bits of state, then permuted), speed of about 12.5 cycles per byte on an Intel Core 2 and hardware friendliness, and noted cryptographers like that it is simple to analyze and very different from SHA-2, though there is no rush to adopt it.

# Related

* [NIST](../entities/nist.md)
* [Bruce Schneier](../entities/bruce-schneier.md)

# Mentioned in

* [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
* [SN 0372 - NFC - Near Field Communications](../sources/sn-0372.md)

# Citations

[1] [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
[2] [SN 0372 - NFC - Near Field Communications](../sources/sn-0372.md)
