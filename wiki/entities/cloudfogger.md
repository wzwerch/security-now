---
type: Entity
title: "Cloudfogger"
description: "Free German client-side encryption tool for files stored in cloud sync folders."
entity_type: software
tags: [cloud-storage, encryption, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0351.md]
---

# Cloudfogger

# Summary

In May 2012 Steve reviewed Cloudfogger, a free, very new Windows and Android tool from Germany built on the Crypto++ library: it encrypts each file with a random AES-256 key wrapped by the user's RSA public key, lets files be shared by adding wraps under other users' public keys, and offers optional recovery by storing half of the strengthened 256-bit password hash with Cloudfogger (emailed on request) and half locally. Steve praised the crypto but found it immature: visible file names, a single-threaded UI, growing memory use and an overbroad EULA paragraph it quickly withdrew.

# Related

* [Trust No One (TNO) encryption](../concepts/trust-no-one-encryption.md)
* [Boxcryptor](boxcryptor.md)

# Mentioned in

* [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)

# Citations

[1] [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
