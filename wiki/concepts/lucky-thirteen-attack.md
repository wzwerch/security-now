---
type: Concept
title: "Lucky Thirteen attack"
description: "2013 timing side-channel attack on TLS CBC-mode record processing."
aliases: ["Lucky 13"]
tags: [tls, side-channel, cbc, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0390.md]
---

# Lucky Thirteen attack

# Summary

In February 2013 (episode 390) Steve explained the Lucky Thirteen attack: a multi-session timing side channel that measures tiny differences in how long TLS takes to return error messages for attacker-modified ciphertext when HMAC-SHA1 is the MAC, requiring the same plaintext in the same position across about 2^23 sessions (2^19 if base64) from an attacker on the same LAN to recover one 16-byte block. Its authors said it posed no significant danger to ordinary users, yet OpenSSL, GnuTLS, CyaSSL and Mozilla NSS promptly made error responses constant-time, which Steve contrasted with router makers' silence over UPnP.

# Related

* [Side-channel attack](side-channel-attack.md)
* [Cipher block chaining](cipher-block-chaining.md)
* [OpenSSL](../entities/openssl.md)

# Mentioned in

* [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)

# Citations

[1] [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
