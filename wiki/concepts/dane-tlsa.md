---
type: Concept
title: "DANE / TLSA"
description: "Publishing certificates through DNSSEC-secured DNS."
tags: [security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0632.md, ../sources/sn-0635.md, ../sources/sn-0454.md, ../sources/sn-0455.md, ../sources/sn-0319.md]
---

# DANE / TLSA

# Summary

Replaces trust in many CAs with DNS-delivered keys; EV assertions do not apply to this model.

With DNSSEC, a domain could publish certificate hashes; CAA records restrict issuers.

In September 2011 (episode 319) Steve mentioned that the IETF was pursuing a DNSSEC-based alternative to CAs, publishing a domain's public key in signed DNS records alongside its IP address, but said DNSSEC was still far from ubiquitous.

# Related

* [DNSSEC](dnssec.md)

# Mentioned in

* [SN 632 - The DNSSEC Challenge](../sources/sn-0632.md)
* [SN 635 - Reaper Redux](../sources/sn-0635.md)
* [SN 0454 - Certificate Revocation Part 2](../sources/sn-0454.md)
* [SN 0455 - Listener Feedback #187](../sources/sn-0455.md)
* [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)

# Citations

[1] [SN 632 - The DNSSEC Challenge](../sources/sn-0632.md)
[2] [SN 635 - Reaper Redux](../sources/sn-0635.md)
[3] [SN 0454 - Certificate Revocation Part 2](../sources/sn-0454.md)
[4] [SN 0455 - Listener Feedback #187](../sources/sn-0455.md)
[5] [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
