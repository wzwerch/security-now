---
type: Entity
title: "BitLocker"
description: "Windows disk encryption, subject of key escrow and the YellowKey bypass."
entity_type: software
tags: [encryption]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1062.md, ../sources/sn-1079.md, ../sources/sn-1080.md, ../sources/sn-0385.md]
---

# BitLocker

# Summary

Microsoft gave recovery keys to the FBI on a court order; YellowKey bypassed TPM-only setups, mitigated by a TPM+PIN and a CVE-2026-45585 script.

Episode 385 (2013) noted that ElcomSoft's Forensic Disk Decryptor supports BitLocker, but only by pulling keys from RAM through FireWire DMA or from a hibernation file, not by breaking the encryption.

# Related

* [Microsoft](microsoft.md)
* [Chaotic Eclipse (Nightmare-Eclipse)](chaotic-eclipse.md)
* [Lawful access](../concepts/lawful-access.md)

# Mentioned in

* [SN 1062 - VoidLink:  AI-Generated Malware](../sources/sn-1062.md)
* [SN 1079 - Daybreak & Codename MDASH](../sources/sn-1079.md)
* [SN 1080 - Vulnerability Debt Repayment](../sources/sn-1080.md)
* [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)

# Citations

[1] [SN 1062 - VoidLink:  AI-Generated Malware](../sources/sn-1062.md)
[2] [SN 1079 - Daybreak & Codename MDASH](../sources/sn-1079.md)
[3] [SN 1080 - Vulnerability Debt Repayment](../sources/sn-1080.md)
[4] [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
