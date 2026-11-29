---
type: Entity
title: "Duqu"
description: "Stuxnet-related espionage malware discovered in 2011 that targeted industrial control firms."
aliases: ["DuQu"]
entity_type: software
tags: [malware, cyberwar, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0324.md, ../sources/sn-0325.md, ../sources/sn-0326.md, ../sources/sn-0327.md, ../sources/sn-0331.md]
---

# Duqu

# Summary

In October 2011 Symantec and McAfee were analyzing Duqu, a Stuxnet variant named for the "DQ" prefix on its files. Portions of its code were identical to Stuxnet, it appeared to target industrial control firms, and it removed itself from infected systems after 36 days, presumably to avoid discovery.

In early November 2011 researchers began backpedaling on Duqu's close relationship to Stuxnet as it turned up all over the world with unclear intentions, which Steve said felt a little like the novel "Daemon."

In November 2011 analysis of Duqu showed it propagated using a previously unknown Windows kernel flaw in Win32k TrueType font parsing, reachable through Word documents and web pages. Microsoft confirmed targeted attacks and offered a one-click Fix it that denies access to t2embed.dll before a patch was available, and researchers were by then unsure whether Duqu shared authors with Stuxnet.

In mid-November 2011 rumors suggested Microsoft would take a month to fix the Win32k TrueType flaw found through Duqu, raising concern that other malware would adopt it, so Steve again pointed listeners to Microsoft's Fix it.

Microsoft fixed the Win32k TrueType font kernel flaw exploited by Duqu in its December 2011 Patch Tuesday release.

# Related

* [Stuxnet](stuxnet.md)
* [Symantec / Norton](symantec.md)

# Mentioned in

* [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
* [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
* [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
* [SN 0327 - Internet Privacy Update](../sources/sn-0327.md)
* [SN 0331 - Mega Security News Update](../sources/sn-0331.md)

# Citations

[1] [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
[2] [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
[3] [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
[4] [SN 0327 - Internet Privacy Update](../sources/sn-0327.md)
[5] [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
