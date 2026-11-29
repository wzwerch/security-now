---
type: Concept
title: "Export-grade cryptography"
description: "Weakened 1990s cipher and key sizes."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0509.md, ../sources/sn-0498.md, ../sources/sn-0373.md]
---

# Export-grade cryptography

# Summary

512-bit Diffie-Hellman and 40-bit ciphers lingered in server configurations and enabled Logjam.

Strong crypto was classified a munition; the leftover 40-bit and 512-bit suites enabled FREAK.

In 2012 UPEK's fingerprint software was found to use "AES-56," padding 200 of AES-256's key bits with zeros, apparently so one product could comply with jurisdictions limiting crypto to 56 bits; Steve called it worse than not using the feature.

# Related

* [Logjam](logjam-attack.md)
* [FREAK attack](freak-attack.md)

# Mentioned in

* [SN 0509 - LOGJAM:  Imperfect Forward Secrecy](../sources/sn-0509.md)
* [SN 0498 - FREAK and RowHammer](../sources/sn-0498.md)
* [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)

# Citations

[1] [SN 0509 - LOGJAM:  Imperfect Forward Secrecy](../sources/sn-0509.md)
[2] [SN 0498 - FREAK and RowHammer](../sources/sn-0498.md)
[3] [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
