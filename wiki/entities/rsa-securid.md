---
type: Entity
title: "RSA SecurID"
description: "RSA's one-time-code authentication tokens, in hardware and software forms."
aliases: ["SecurID"]
entity_type: product
tags: [two-factor-authentication, rsa, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0354.md, ../sources/sn-0359.md]
---

# RSA SecurID

# Summary

In May 2012 a researcher showed that RSA's SecurID software token for Windows derives its supposedly secret serial number from the machine's host name and the user's Windows security identifier, so any malware on the machine can clone the token and generate the same six-digit codes; Steve said a software token on a shared platform was a bad idea and that the TPM or a separate device like a YubiKey would have been safer.

In June 2012 Steve debunked reports that RSA SecurID 800 tokens were cracked and their keys stolen: researchers used an improved PKCS#1 v1.5 padding oracle attack to decrypt one wrapped key in about 13 minutes, the fastest of the devices tested, but did not extract the token's secret or its code sequence; RSA called it an academic exercise, and Steve faulted the industry for ignoring the 2002 fix. Simple one-time code generators were unaffected.

# Related

* [RSA Security](rsa-security.md)
* [Two-factor authentication](../concepts/two-factor-authentication.md)
* [Oracle attacks on encryption](../concepts/padding-oracle-attack.md)

# Mentioned in

* [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)
* [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)

# Citations

[1] [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)
[2] [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)
