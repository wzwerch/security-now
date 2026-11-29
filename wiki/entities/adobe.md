---
type: Entity
title: "Adobe"
description: "Software vendor."
entity_type: organization
tags: [data-exposure]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0738.md, ../sources/sn-0741.md, ../sources/sn-0429.md, ../sources/sn-0430.md, ../sources/sn-0434.md, ../sources/sn-0441.md, ../sources/sn-1088.md, ../sources/sn-1089.md, ../sources/sn-0330.md, ../sources/sn-0332.md, ../sources/sn-0348.md, ../sources/sn-0352.md, ../sources/sn-0391.md, ../sources/sn-0392.md, ../sources/sn-0393.md]
---

# Adobe

# Summary

Exposed a prototype database of about 7.5 million Creative Cloud user records in October 2019; also times patches with Patch Tuesday.

Suffered a breach of about 130 million accounts in which passwords were reversibly encrypted in ECB mode with plaintext hints; also shipped emergency Flash fixes for zero-days.

Moved to twice-monthly security updates because of the AI-driven patch volume (#1088).

Adobe's CSO says twice-monthly bulletins are needed to keep pace with frontier-AI bug discovery (#1089).

In December 2011 Adobe disclosed a zero-day in Reader and Acrobat 10.1.1 and earlier exploited through malformed PDFs in targeted email attacks. Because Reader X's Protected Mode (Protected View in Acrobat) contained it, Adobe fixed version 10 on its regular quarterly schedule but promised an emergency release for version 9 and earlier by the week of December 12, and Steve urged users to move to Reader 10.

In December 2011 Adobe shipped its emergency fix of the zero-day in Reader and Acrobat 9, while version 10's sandbox contained the same flaw. A SANS editor proposed driving a stake through PDF and starting over without JavaScript, Flash and Universal 3D, and Steve urged users to disable JavaScript and Flash in Reader since they are on by default.

In April 2012 Adobe updated Reader and Acrobat 10.1.2 and earlier and 9.5 and earlier on Windows and Mac, and Reader 9.4.6 and earlier on Linux; Steve had switched to the Sumatra PDF plug-in for Firefox.

In May 2012 Adobe patched remote code execution flaws in Shockwave Player 11.6.4.634 and earlier for Windows and Mac; Steve repeated that Shockwave, distinct from and older than Flash, should be removed unless needed.

In February 2013 (episode 391) FireEye found a zero-day in Adobe Reader 9.5.3, 10.1.5 and 11.0.1 used in spear phishing; on success it dropped one DLL that showed a fake error and a decoy PDF and another that contacted a remote domain. Adobe confirmed it, and Steve advised not opening PDFs and switching to a non-Adobe reader.

On February 20, 2013 (episode 392) Adobe released an emergency Reader update for Windows, Mac and Linux fixing the zero-day used in targeted phishing; Steve noted Reader is risky because it is bloated, runs JavaScript and loads plugins.

In episode 393 (2013) Steve said Adobe Reader is vulnerable because it is ridiculously complex, even interpreting JavaScript, and because a free, ubiquitous product that bundles crapware gives Adobe little economic pressure to fix it; even a new PC's chipset driver installer added Reader 9, which he replaced with Foxit.

# Related

* [Phishing from leaked account metadata](../concepts/phishing-risk-from-leaked-metadata.md)
* [Electronic Codebook mode](../concepts/ecb-mode.md)
* [Adobe Flash Player](adobe-flash-player.md)
* [LastPass](lastpass.md)

# Mentioned in

* [SN 0738 - A Foregone Conclusion](../sources/sn-0738.md)
* [SN 0741 - TPM-FAIL](../sources/sn-0741.md)
* [SN 0429 - "Monkey" Was 26th!](../sources/sn-0429.md)
* [SN 0430 - Listener Feedback #178](../sources/sn-0430.md)
* [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
* [SN 0441 - Password Policies](../sources/sn-0441.md)
* [SN 1088 - A Nefarious Novel Use for AI](../sources/sn-1088.md)
* [SN 1089 - Models Go Rogue and ExploitGym](../sources/sn-1089.md)
* [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
* [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
* [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
* [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
* [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
* [SN 0392 - The Internet Underworld](../sources/sn-0392.md)
* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)

# Citations

[1] [SN 0738 - A Foregone Conclusion](../sources/sn-0738.md)
[2] [SN 0741 - TPM-FAIL](../sources/sn-0741.md)
[3] [SN 0429 - "Monkey" Was 26th!](../sources/sn-0429.md)
[4] [SN 0430 - Listener Feedback #178](../sources/sn-0430.md)
[5] [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
[6] [SN 0441 - Password Policies](../sources/sn-0441.md)
[7] [SN 1088 - A Nefarious Novel Use for AI](../sources/sn-1088.md)
[8] [SN 1089 - Models Go Rogue and ExploitGym](../sources/sn-1089.md)
[9] [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
[10] [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
[11] [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
[12] [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
[13] [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
[14] [SN 0392 - The Internet Underworld](../sources/sn-0392.md)
[15] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
