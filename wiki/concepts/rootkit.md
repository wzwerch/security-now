---
type: Concept
title: "Rootkit"
description: "Malware that hides itself by subverting what the OS reports."
tags: [malware, security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0668.md, ../sources/sn-0516.md, ../sources/sn-0521.md, ../sources/sn-0302.md, ../sources/sn-0303.md, ../sources/sn-0304.md, ../sources/sn-0309.md, ../sources/sn-0330.md]
---

# Rootkit

# Summary

Steve explains rootkits using the Sony BMG CD example and Zacinlo on Windows 10, noting Secure Boot is meant to prevent them.

Hacking Team's UEFI rootkit and the Lenovo BIOS injection show firmware-level persistence surviving disk replacement.

Episode 302 (May 2011) described Kaspersky's x64 Banker rootkit. It exploits an obsolete Java, disables UAC and switches Windows into driver test mode so it can load an unsigned kernel driver despite PatchGuard. It hides itself by patching low-level APIs, and Steve concluded that once such a thing is installed you need to start over.

In June 2011 (episode 303) Steve highlighted Microsoft's beta System Sweeper, a free bootable 32- or 64-bit ISO containing a stripped-down Windows with malware and rootkit removal. He explained that only booting known-clean media lets a scanner see a rootkit that hides itself from the running OS.

In episode 304 (June 2011) Microsoft reported that its bootable scanner had been downloaded 420,000 times and had removed malware from 20,000 machines. SANS's Eugene Schultz argued the real infection rate is higher, because only savvy users run such tools. Listeners noted it cannot scan TrueCrypt-encrypted drives.

Episode 309 (July 2011) described Cidox, a new kind of bootkit. As MBR infection became easier to detect and BIOSes began write-protecting the boot sector, Cidox put its code in unoccupied NTFS space and overwrote part of the NTFS Initial Program Loader, appending an encrypted copy of the original. That let it load in place of Windows drivers after the MBR stage but before Windows could protect itself.

In December 2011 Steve defended his tweet that Carrier IQ is not a rootkit: a rootkit is malware installed by a malicious third party through a vulnerability that hides itself, typically with kernel hooks, whereas Carrier IQ was preinstalled with the handset maker's knowledge; Tom contrasted the Sony rootkit, which Microsoft never sanctioned.

# Related

* [Zacinlo](../entities/zacinlo.md)
* [UEFI Secure Boot](secure-boot.md)
* [Windows Platform Binary Table](windows-platform-binary-table.md)

# Mentioned in

* [SN 668 - Lazy FP State Restore](../sources/sn-0668.md)
* [SN 0516 - SQRL Revisited](../sources/sn-0516.md)
* [SN 0521 - Security Is Difficult](../sources/sn-0521.md)
* [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
* [SN 0303 - Password Haystacks](../sources/sn-0303.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)
* [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)

# Citations

[1] [SN 668 - Lazy FP State Restore](../sources/sn-0668.md)
[2] [SN 0516 - SQRL Revisited](../sources/sn-0516.md)
[3] [SN 0521 - Security Is Difficult](../sources/sn-0521.md)
[4] [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
[5] [SN 0303 - Password Haystacks](../sources/sn-0303.md)
[6] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[7] [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)
[8] [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
