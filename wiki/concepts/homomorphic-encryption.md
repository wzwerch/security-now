---
type: Concept
title: "Homomorphic Encryption"
description: "Encryption allowing computation on ciphertext, used by ElectionGuard to tally votes."
tags: [cryptography, voting]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0724.md, ../sources/sn-0725.md, ../sources/sn-0754.md, ../sources/sn-0376.md]
---

# Homomorphic Encryption

# Summary

ElectionGuard's use lets votes be counted while encrypted and lets third parties verify tallies without seeing individual ballots.

ElectionGuard uses it to tally votes while ballots stay encrypted, with verifiers able to check the result.

Episode 376 (October 2012) explained fully homomorphic encryption: operations on ciphertexts mirror operations on plaintext, a possibility the RSA inventors posed in 1978. In lattice schemes values are encoded as points offset by deliberate noise only the key holder can remove; addition and multiplication grow the noise and limit computation, until Craig Gentry's 2009 thesis showed the scheme can homomorphically re-encrypt itself to reset the noise. Steve saw future uses in untrusted cloud processing, private search and tamper-proof voting, but noted keys of 17 MB to 2.3 GB.

# Related

* [ElectionGuard](../entities/electionguard.md)

# Mentioned in

* [SN 0724 - Hide Your RDP Now!](../sources/sn-0724.md)
* [SN 0725 - Urgent/11](../sources/sn-0725.md)
* [SN 0754 - The Internet of Troubles](../sources/sn-0754.md)
* [SN 0376 - Fully Homomorphic Encryption (FHE)](../sources/sn-0376.md)

# Citations

[1] [SN 0724 - Hide Your RDP Now!](../sources/sn-0724.md)
[2] [SN 0725 - Urgent/11](../sources/sn-0725.md)
[3] [SN 0754 - The Internet of Troubles](../sources/sn-0754.md)
[4] [SN 0376 - Fully Homomorphic Encryption (FHE)](../sources/sn-0376.md)
