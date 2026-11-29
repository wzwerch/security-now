---
type: Entity
title: "Windows Defender"
description: "Microsoft's built-in antivirus, now able to run in a sandbox on Windows 10."
aliases: ["Microsoft Defender", "MsMpEng"]
entity_type: software
tags: [antivirus, sandbox]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0688.md, ../sources/sn-0689.md, ../sources/sn-0690.md, ../sources/sn-0331.md, ../sources/sn-0348.md]
---

# Windows Defender

# Summary

Steve and Leo enabled Defender sandboxing in late 2018 and argued third-party antivirus is unnecessary and may add attack surface. Only Windows 10 supports it; the setting is a machine-wide environment variable.

In December 2011 Microsoft released a beta of Windows Defender Offline in 32- and 64-bit versions, bootable from CD, DVD or USB, which Steve called the way to deal with boot-sector rootkits that subvert Windows before it starts.

In 2012 Microsoft's bootable offline malware scanner, previously called System Sweeper, came out of beta as Windows Defender Offline; Steve noted it runs from USB or CD outside Windows, which helps against rootkits.

# Related

* [Sandboxing](../concepts/sandboxing.md)
* [Microsoft](microsoft.md)
* [Sysinternals](sysinternals.md)

# Mentioned in

* [SN 688 - PortSmash](../sources/sn-0688.md)
* [SN 689 - Self-Decrypting Drives](../sources/sn-0689.md)
* [SN 690 - Are Passwords Immortal?](../sources/sn-0690.md)
* [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
* [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)

# Citations

[1] [SN 688 - PortSmash](../sources/sn-0688.md)
[2] [SN 689 - Self-Decrypting Drives](../sources/sn-0689.md)
[3] [SN 690 - Are Passwords Immortal?](../sources/sn-0690.md)
[4] [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
[5] [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
