---
type: Concept
title: "Cryptographic commitment"
description: "Scheme in which a party binds itself to a value by publishing a hash of it plus a random nonce, revealing it later."
aliases: ["Commitment scheme", "Hash commitment"]
tags: [cryptography, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0337.md]
---

# Cryptographic commitment

# Summary

In January 2012 Steve explained commitments as used in WPS: a party sends the hash of a secret concatenated with a random nonce, binding itself to the secret without revealing it, and later reveals the nonce so the other party can verify. Salting with the nonce prevents precomputed tables, but if the secret has few possibilities, as with an eight-digit PIN, the commitment and nonce together allow offline guessing. (Steve corrected this in episode 338: a Diffie-Hellman key agreement precedes the exchange, so passive eavesdroppers cannot crack a captured pairing, though active attacks remain possible.)

# Related

* [Zero-knowledge proof](zero-knowledge-proof.md)
* [WPS vulnerability](wps-vulnerability.md)

# Mentioned in

* [SN 0337 - WPS: A Troubled Protocol](../sources/sn-0337.md)

# Citations

[1] [SN 0337 - WPS: A Troubled Protocol](../sources/sn-0337.md)
