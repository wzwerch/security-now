---
type: Entity
title: "Backblaze"
description: "Cloud backup provider."
entity_type: service
tags: [security-now, storage]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0430.md, ../sources/sn-0439.md, ../sources/sn-0350.md, ../sources/sn-0352.md]
---

# Backblaze

# Summary

Published hard-drive failure statistics (80 percent survive four years; Hitachi best).

In April 2012 Steve examined Backblaze after listeners asked about it: its client creates a 2048-bit key pair, sends the private key to Backblaze, and encrypts each backup with a random 128-bit AES key wrapped by the public key, so only Backblaze can decrypt the data. Its optional private passphrase encrypts the stored private key but must be given to Backblaze at restore time. CEO Gleb Budman replied that 90 percent of users want password recovery and that the passphrase only lives in RAM; Steve found the company trustworthy but the architecture not Trust No One, and suggested returning encrypted data for local decryption.

In 2012 a listener defended Backblaze, arguing that any integrated client must be trusted anyway; Steve agreed but held that Backblaze's server-side keys still fail TNO, especially as the FBI was proposing that online services build in monitoring, and preferred separating the encryption provider (Jungle Disk) from the storage provider (Amazon).

# Related

* [SpinRite](spinrite.md)

# Mentioned in

* [SN 0430 - Listener Feedback #178](../sources/sn-0430.md)
* [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
* [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
* [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)

# Citations

[1] [SN 0430 - Listener Feedback #178](../sources/sn-0430.md)
[2] [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
[3] [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
[4] [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
