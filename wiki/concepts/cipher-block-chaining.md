---
type: Concept
title: "Cipher block chaining"
description: "A block cipher mode that XORs each plaintext block with the previous ciphertext block so identical blocks encrypt differently."
aliases: ["CBC"]
tags: [cryptography, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0315.md, ../sources/sn-0319.md, ../sources/sn-0321.md, ../sources/sn-0387.md]
---

# Cipher block chaining

# Summary

In episode 315 (August 2011) Steve said the property he most wanted for Off The Grid came from encryption modes such as cipher block chaining: mixing the previous result into the next encryption so identical input blocks don't produce identical output. He pointed to Wikipedia's encrypted Tux penguin image showing what leaks without a mode.

In episode 319 (September 2011) Steve explained that through TLS 1.0 the residual from the last block of one packet initializes the CBC chain of the next packet. That cross-packet carryover is the weakness BEAST exploits, and it was fixed in TLS 1.1.

In 2011 Steve explained cipher block chaining while covering BEAST: because encrypting identical plaintext blocks with a bare block cipher yields identical ciphertext (the penguin image still shows through), each plaintext block is XORed with the previous ciphertext block before encryption, starting from an initialization vector. SSL 3.0 and TLS 1.0 carried the last block of one record over as the next record's IV, which made it predictable to an attacker.

In episode 387 (2013) Steve explained CBC: because a cipher maps the same input to the same output, a mode is needed to hide repeated blocks. A random initialization vector the size of the block, which need not be secret, is XORed with the first plaintext block before encryption, and each ciphertext block is XORed into the next plaintext, chaining the blocks so identical plaintext never yields identical ciphertext. In episode 380 he had noted TLS 1.2 fixed a CBC weakness where context carried between packets.

# Related

* [AES (Rijndael)](aes.md)
* [BEAST attack](beast-attack.md)
* [Electronic Codebook mode](ecb-mode.md)

# Mentioned in

* [SN 0315 - Off The Grid](../sources/sn-0315.md)
* [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
* [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
* [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)

# Citations

[1] [SN 0315 - Off The Grid](../sources/sn-0315.md)
[2] [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
[3] [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
[4] [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
