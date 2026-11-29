---
type: Concept
title: "SSD data retention"
description: "Flash media decays and untouched regions read artificially fast."
aliases: ["read disturb", "cell voltage drift"]
tags: [security-now, storage]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1010.md, ../sources/sn-1023.md, ../sources/sn-0968.md, ../sources/sn-0971.md, ../sources/sn-0989.md, ../sources/sn-0992.md, ../sources/sn-0998.md, ../sources/sn-0507.md, ../sources/sn-0512.md, ../sources/sn-0334.md, ../sources/sn-0335.md, ../sources/sn-0387.md]
---

# SSD data retention

# Summary

Rewriting refreshes cells; heat and wear accelerate decay.

SpinRite Level 3 rewrites restore speed; one pass a year is reasonable.

Read disturb and charge leakage slow aged SSDs; rewriting restores speed; never-written regions return instantly; TRIM resets.

JEDEC-based tables suggested months to a year, strongly temperature dependent; Facebook study added failure data.

In January 2012 Steve said he uses only SSDs in his laptops because small spinning drives are too fragile, while noting that writing fatigues flash cells; GRC's new main server would use SLC rather than MLC SSDs with 28 percent over-provisioning in a four-drive RAID 6, at roughly $5,000. He added that SSDs' built-in encryption with a drive password can stand in for full-disk encryption.

In January 2012 Steve explained that flash memory wears because programming uses internally generated high voltage to force electrons through insulation onto a floating island, gradually weakening it, and that flash keeps spare blocks like hard drives' spare sectors; he noted HP's memristor and phase-change memory as nonvolatile alternatives nearing production.

In episode 387 (2013) Steve explained why SSDs fail like hard drives: cells are tiny, slowly leaking 'tanks' of electrons, and multi-level cells store two bits as four fill levels, shrinking the margin, so drives depend on error correction and relocate weak sectors. He uses only single-level-cell SSDs, including four heavily over-provisioned OWC drives in RAID 6 in his new server.

# Related

* [SpinRite](../entities/spinrite.md)

# Mentioned in

* [SN 1010 - DNS Over TLS](../sources/sn-1010.md)
* [SN 1023 - Preventing Windows Sandbox Abuse](../sources/sn-1023.md)
* [SN 0968 - A Cautionary Tale](../sources/sn-0968.md)
* [SN 0971 - Chat (out of) Control](../sources/sn-0971.md)
* [SN 0989 - Cascading Bloom Filters](../sources/sn-0989.md)
* [SN 0992 - Password Manager Injection Attacks](../sources/sn-0992.md)
* [SN 0998 - The Endless Journey to IPv6](../sources/sn-0998.md)
* [SN 0507 - Listener Feedback #212](../sources/sn-0507.md)
* [SN 0512 - Mozilla's Tracking Protection](../sources/sn-0512.md)
* [SN 0334 - Listener Feedback #134](../sources/sn-0334.md)
* [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
* [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)

# Citations

[1] [SN 1010 - DNS Over TLS](../sources/sn-1010.md)
[2] [SN 1023 - Preventing Windows Sandbox Abuse](../sources/sn-1023.md)
[3] [SN 0968 - A Cautionary Tale](../sources/sn-0968.md)
[4] [SN 0971 - Chat (out of) Control](../sources/sn-0971.md)
[5] [SN 0989 - Cascading Bloom Filters](../sources/sn-0989.md)
[6] [SN 0992 - Password Manager Injection Attacks](../sources/sn-0992.md)
[7] [SN 0998 - The Endless Journey to IPv6](../sources/sn-0998.md)
[8] [SN 0507 - Listener Feedback #212](../sources/sn-0507.md)
[9] [SN 0512 - Mozilla's Tracking Protection](../sources/sn-0512.md)
[10] [SN 0334 - Listener Feedback #134](../sources/sn-0334.md)
[11] [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
[12] [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
