---
type: Concept
title: "MD5 collision attacks"
description: "Chosen-prefix collision attacks on MD5 used to forge digital certificates."
aliases: ["MD5 chosen-prefix collision"]
tags: [cryptography, hashing, certificates, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0357.md, ../sources/sn-0359.md]
---

# MD5 collision attacks

# Summary

In 2012 Steve recalled Marc Stevens's earlier forged RapidSSL CA certificate, made by precomputing an MD5 chosen-prefix collision on 200 PlayStation 3s and timing the request to predict serial number and timestamp. Stevens's forensic analysis of the certificate used to sign Flame showed an entirely new collision variant, with an estimated $200,000 of computation and a timing window about 100 times narrower, made possible because Microsoft's Terminal Server licensing still used MD5 until 2011.

In 2012 Steve compared the industry's decade-long failure to move off PKCS#1 v1.5 with Microsoft's late abandonment of MD5, which only stopped in 2011 and enabled the Flame certificate forgery.

# Related

* [SHA-1 collision attacks](sha-1-collision-attacks.md)
* [Code signing](code-signing.md)
* [Flame malware](../entities/flame-malware.md)

# Mentioned in

* [SN 0357 - Flame On!](../sources/sn-0357.md)
* [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)

# Citations

[1] [SN 0357 - Flame On!](../sources/sn-0357.md)
[2] [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)
