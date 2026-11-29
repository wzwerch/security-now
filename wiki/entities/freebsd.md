---
type: Entity
title: "FreeBSD"
description: "BSD operating system with an NFS remote-root bug (CVE-2026-4747) found by AI."
entity_type: software
tags: [os]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1074.md, ../sources/sn-1085.md, ../sources/sn-0434.md, ../sources/sn-0379.md, ../sources/sn-0383.md, ../sources/sn-0399.md]
---

# FreeBSD

# Summary

Mythos built an unauthenticated remote root exploit; OpenAI's Daybreak later confirmed 34 FreeBSD flaws.

FreeBSD 10 stops trusting CPU hardware random number generators and mixes them through Yarrow.

On November 11, 2012 FreeBSD discovered that two servers had been breached on September 19 using a developer's stolen SSH key. The kernel, system libraries, compiler and command-line tools were not affected, but users who installed third-party packages from the repository since September 19 were advised to reinstall. FreeBSD is Steve's Unix of choice.

Episode 383 (2012) relayed FreeBSD's November 22 update after its server intrusion: CTM-sourced trees and the experimental Git repository were verified against Subversion with no differences, so downloads during the window were not tampered with.

In episode 399 (2013) Steve said he is a FreeBSD person, introduced to it by Brett Glass, running FreeBSD at Level 3 for his OpenVPN terminus and the INN server for GRC's newsgroups, while coding mostly on Windows.

# Related

* [Claude Mythos](claude-mythos.md)
* [OpenBSD](openbsd.md)
* [Hardware entropy sources](../concepts/hardware-entropy.md)

# Mentioned in

* [SN 1074 - What Mythos Means](../sources/sn-1074.md)
* [SN 1085 - A SOTA State-Sponsored Campaign](../sources/sn-1085.md)
* [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
* [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
* [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
* [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)

# Citations

[1] [SN 1074 - What Mythos Means](../sources/sn-1074.md)
[2] [SN 1085 - A SOTA State-Sponsored Campaign](../sources/sn-1085.md)
[3] [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
[4] [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
[5] [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
[6] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
