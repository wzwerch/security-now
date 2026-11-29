---
type: Concept
title: "Compression side channel"
description: "Leaking secrets through compressed-size changes."
aliases: ["CRIME-style leakage"]
tags: [crypto]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0585.md, ../sources/sn-0416.md, ../sources/sn-0370.md, ../sources/sn-0371.md]
---

# Compression side channel

# Summary

VoIP speech reconstructed from packet sizes (SN 585).

CRIME targeted request headers and BREACH extended it to responses.

In September 2012 Juliano Rizzo and Thai Duong announced CRIME (Compression Ratio Info-leak Made Easy) for Ekoparty: from a man-in-the-middle position with JavaScript in the victim's browser, they decrypt HTTPS session cookies by watching how injected content changes the compressed size under TLS compression or SPDY. Steve explained the compression-ratio principle and how to disable SPDY in Firefox.

Episode 371 (2012) reported that CRIME, presented at Ekoparty, stands for Compression Ratio Info-leak Mass Exploitation: injecting guesses ahead of a secret cookie and watching compressed sizes recovers about one byte per six requests. Chrome and Firefox, the only browsers supporting TLS-level compression, and SPDY had already disabled it, so users needed to do nothing.

# Related

* [Side-channel attack](side-channel-attack.md)

# Mentioned in

* [SN 0585 - The Windows AtomBomb](../sources/sn-0585.md)
* [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
* [SN 0370 - Mark Russinovich & Other News](../sources/sn-0370.md)
* [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)

# Citations

[1] [SN 0585 - The Windows AtomBomb](../sources/sn-0585.md)
[2] [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
[3] [SN 0370 - Mark Russinovich & Other News](../sources/sn-0370.md)
[4] [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
