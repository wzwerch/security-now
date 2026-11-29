---
type: Concept
title: "Public-key cryptography"
description: "Asymmetric cryptography using a public and private key pair."
aliases: ["Asymmetric cryptography"]
tags: [cryptography, public-key, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0374.md]
---

# Public-key cryptography

# Summary

In 2012 Steve contrasted symmetric ciphers such as AES and RC4, which share one secret key for fast bulk encryption, with public-key crypto, where a published key and a private key form a pair, solving key distribution. RSA-style systems rest on the difficulty of factoring large prime products and need big, slow keys, so in practice they only exchange a random symmetric session key, as SSL does.

# Related

* [Elliptic curve cryptography](elliptic-curve-cryptography.md)
* [RSA key length](rsa-key-length.md)

# Mentioned in

* [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)

# Citations

[1] [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)
