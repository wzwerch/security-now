---
type: Concept
title: "Secure data erasure"
description: "Methods to make old drive data unrecoverable."
tags: []
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0940.md, ../sources/sn-0941.md, ../sources/sn-0942.md, ../sources/sn-0304.md]
---

# Secure data erasure

# Summary

Episode 940: SSDs need one pass plus the secure-erase command, hard drives two noise passes, self-encrypting drives a key change; encrypt-then-discard also works.

In June 2011 (episode 304) Steve recommended Darik's Boot And Nuke (DBAN), a bootable ISO, for wiping drives. He argued that a few pseudorandom overwrite passes are enough, since forensic recovery at best subtracts the top known signal to glimpse the layer beneath.

# Related

* [VeraCrypt](../entities/veracrypt.md)
* [SSD data retention](ssd-data-retention.md)

# Mentioned in

* [SN 0940 - When Hashes Collide](../sources/sn-0940.md)
* [SN 0941 - We Told You So!](../sources/sn-0941.md)
* [SN 0942 - Encrypting Client Hello](../sources/sn-0942.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)

# Citations

[1] [SN 0940 - When Hashes Collide](../sources/sn-0940.md)
[2] [SN 0941 - We Told You So!](../sources/sn-0941.md)
[3] [SN 0942 - Encrypting Client Hello](../sources/sn-0942.md)
[4] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
