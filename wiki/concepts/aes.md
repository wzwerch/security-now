---
type: Concept
title: "AES (Rijndael)"
description: "The Advanced Encryption Standard block cipher and the attacks analyzed against it."
aliases: ["AES", "Rijndael", "Advanced Encryption Standard"]
tags: [cryptography, ciphers, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0314.md, ../sources/sn-0315.md]
---

# AES (Rijndael)

# Summary

In August 2011 (episode 314) Steve headed off panic over a new AES attack. It extends the 2009 key-schedule related-key work to a single key and gives a four-fold speedup, reducing AES-128 to about 126 bits of strength. Key recovery still needs about 8 x 10^37 steps, more than two billion years on a trillion machines each testing a billion keys a second, so AES remains the strongest cipher known, and AES-256 has a far larger margin.

After the August 2011 AES result, Steve quoted Bruce Schneier in episode 315. Schneier repeated his 2009 advice that NIST should raise the round counts (AES-128 from 10 to 16, AES-192 from 12 to 20, AES-256 from 14 to 28) and that new applications should use AES-128 rather than AES-256. SANS's William Murray noted that an attack begun at the Big Bang would still not have finished.

# Related

* [Bruce Schneier](../entities/bruce-schneier.md)
* [Blowfish](blowfish.md)

# Mentioned in

* [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
* [SN 0315 - Off The Grid](../sources/sn-0315.md)

# Citations

[1] [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
[2] [SN 0315 - Off The Grid](../sources/sn-0315.md)
