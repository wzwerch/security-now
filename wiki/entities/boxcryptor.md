---
type: Entity
title: "Boxcryptor"
description: "Client-side encryption tool for cloud storage."
entity_type: software
tags: [encryption, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0466.md, ../sources/sn-0468.md, ../sources/sn-0349.md, ../sources/sn-0351.md]
---

# Boxcryptor

# Summary

Steve favours Boxcryptor Classic's one-time purchase with filename encryption.

In 2012 Steve described Boxcryptor as a mainly Windows tool, with Android and iOS clients, built on the open source EncFS: it encrypts per file rather than per block, which suits cloud sync but leaks file counts and approximate name lengths. It was free up to 2GB and one drive mapping, $40 for unlimited personal use.

After using it in May 2012, Steve called Boxcryptor mature and very nice on Windows: a guided setup maps a virtual drive to a cloud folder using EncFS, file names are encrypted (leaking only padded length and, lacking IV chaining, identical names across folders), iOS and Android viewers exist, and a one-time purchase of about $29 adds multiple drives and an advanced mode with per-file-set passwords.

# Related

* [Trust-No-One cloud storage](../concepts/cloud-storage-trust-no-one.md)

# Mentioned in

* [SN 0466 - Listener Feedback #193](../sources/sn-0466.md)
* [SN 0468 - Listener Feedback #194](../sources/sn-0468.md)
* [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
* [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)

# Citations

[1] [SN 0466 - Listener Feedback #193](../sources/sn-0466.md)
[2] [SN 0468 - Listener Feedback #194](../sources/sn-0468.md)
[3] [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
[4] [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
