---
type: Concept
title: "Oracle attacks on encryption"
description: "Attacks that learn secrets from a system's responses to crafted ciphertexts."
aliases: ["Bleichenbacher-style oracle"]
tags: [cryptography]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0552.md, ../sources/sn-0478.md, ../sources/sn-0359.md]
---

# Oracle attacks on encryption

# Summary

Both the iMessage attachment weakness and DROWN used a server or device that reveals whether a manipulated message was acceptable; authenticating ciphertext correctly prevents it.

Basis of POODLE against CBC in SSL 3.0 because decryption precedes authentication.

In June 2012 headlines claimed RSA SecurID 800 tokens had been cracked. Steve explained the research improved padding oracle attacks on PKCS#1 v1.5, descended from Bleichenbacher's 1998 "million probes" attack and a 2003 refinement, about five times further, so a device's yes or no answer on padding validity let researchers recover one wrapped key in about 13 minutes on the SecurID 800 and up to hours on other devices, including Estonia's national ID card, without extracting the devices' own secrets. PKCS#1 v2.1 had fixed this in 2002 but vendors never moved.

# Related

* [DROWN attack](drown-attack.md)
* [POODLE](poodle-attack.md)

# Mentioned in

* [SN 0552 - D.R.O.W.N.](../sources/sn-0552.md)
* [SN 0478 - Poodle Bites](../sources/sn-0478.md)
* [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)

# Citations

[1] [SN 0552 - D.R.O.W.N.](../sources/sn-0552.md)
[2] [SN 0478 - Poodle Bites](../sources/sn-0478.md)
[3] [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)
