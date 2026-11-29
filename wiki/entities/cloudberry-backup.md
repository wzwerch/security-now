---
type: Entity
title: "CloudBerry Backup"
description: "Backup software with client-side encryption to many clouds."
aliases: ["CloudBerry Lab"]
entity_type: software
tags: [backup]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0623.md, ../sources/sn-0626.md, ../sources/sn-0378.md, ../sources/sn-0380.md, ../sources/sn-0381.md]
---

# CloudBerry Backup

# Summary

Steve's choice after CrashPlan's consumer shutdown, preferring a one-time license and own storage provider.

In November 2012, after listener requests and a recommendation on Arq's site, Steve obtained CloudBerry's crypto documentation, which mentioned PBKDF2 and separate initialization vectors; he expected to endorse the 29.95-dollar Windows cloud backup tool, which supports Amazon Glacier and many other services, the following week.

In episode 380 (2012) Steve reviewed CloudBerry Backup, which by then supported Amazon Glacier, as a Windows option for cloud backup. It lets users choose AES, 3DES, DES or RC2, gives every file or block its own IV, derives keys from the password with 1,000 iterations of HMAC-SHA1 and an 8-byte random salt per file, and stores all parameters with the file; Steve judged it fully Trust No One but was still asking whether it adds a message authentication code.

In episode 381 Steve told a Jungle Disk user there was no need to switch if it works, but recommended CloudBerry for its full TNO encryption, one-time payment rather than a subscription, support for many clouds, and cheap Amazon Glacier storage, and said he planned to switch himself.

# Related

* [Amazon Web Services](aws.md)

# Mentioned in

* [SN 623 - Inching Forward](../sources/sn-0623.md)
* [SN 626 - Shattering Trust](../sources/sn-0626.md)
* [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)

# Citations

[1] [SN 623 - Inching Forward](../sources/sn-0623.md)
[2] [SN 626 - Shattering Trust](../sources/sn-0626.md)
[3] [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
[4] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
[5] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
