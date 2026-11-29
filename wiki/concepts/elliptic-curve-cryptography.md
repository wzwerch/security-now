---
type: Concept
title: "Elliptic curve cryptography"
description: "Public-key cryptography based on the discrete logarithm problem over elliptic curves, giving short keys and fast operations."
aliases: ["ECC"]
tags: [cryptography, public-key, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0362.md, ../sources/sn-0374.md]
---

# Elliptic curve cryptography

# Summary

In 2012 Steve told a listener that elliptic curve cryptography is the most actively researched public-key system, based on the elliptic curve discrete logarithm problem, already used by BlackBerry, Windows Phone and DNSCurve. A 256-bit ECC key gives security comparable to 3072-bit RSA with less computation, which suits low-power devices.

Episode 374 (October 2012) explained ECC visually: curves of the form y^2 = x^3 + ax + b with published parameters (NIST defines standard curves), point addition defined as the third intersection of the line through two points (or the tangent when doubling), and a private key n that multiplies a base point to yield the public key, a trapdoor easy forward and infeasible to reverse. Because 160-bit ECC matches 1024-bit RSA, it suits smart cards, NFC and 8-bit devices; it is in OpenSSL, Crypto++, GnuTLS, OpenSSH and NSS, and cryptographers consider it less likely to fall than factoring.

# Related

* [RSA key length](rsa-key-length.md)
* [Standard elliptic curve parameters](elliptic-curve-standard-curves.md)

# Mentioned in

* [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
* [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)

# Citations

[1] [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
[2] [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)
