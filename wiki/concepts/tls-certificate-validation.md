---
type: Concept
title: "TLS certificate validation"
description: "Verifying server identity during TLS."
tags: [tls]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0598.md, ../sources/sn-0311.md]
---

# TLS certificate validation

# Summary

Many iOS apps skipped it (SN 598).

Episode 311 (July 2011) described a certificate validation failure in iOS before 4.3.5, which never checked the X.509v3 Basic Constraints extension. A site certificate could therefore act as a CA and sign a wildcard certificate for anything. Recurity's test page issl.recurity.com showed no warning on vulnerable devices, while Firefox correctly rejected the chain.

# Related

* [Man-in-the-middle attack](man-in-the-middle-attack.md)

# Mentioned in

* [SN 0598 - Two-Armed Bandits](../sources/sn-0598.md)
* [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)

# Citations

[1] [SN 0598 - Two-Armed Bandits](../sources/sn-0598.md)
[2] [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
