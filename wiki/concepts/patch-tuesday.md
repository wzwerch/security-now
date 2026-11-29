---
type: Concept
title: "Patch Tuesday"
description: "Microsoft's monthly security update; March to May 2020 set record sizes."
tags: [microsoft, patching, security-now, windows]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1001.md, ../sources/sn-1009.md, ../sources/sn-1013.md, ../sources/sn-1017.md, ../sources/sn-0919.md, ../sources/sn-0928.md, ../sources/sn-0845.md, ../sources/sn-0854.md, ../sources/sn-0871.md, ../sources/sn-0880.md, ../sources/sn-0881.md, ../sources/sn-0884.md, ../sources/sn-0702.md, ../sources/sn-0706.md, ../sources/sn-0710.md, ../sources/sn-0712.md, ../sources/sn-0758.md, ../sources/sn-0763.md, ../sources/sn-0767.md, ../sources/sn-0529.md, ../sources/sn-0533.md, ../sources/sn-0537.md, ../sources/sn-1087.md, ../sources/sn-1088.md, ../sources/sn-1096.md, ../sources/sn-1101.md, ../sources/sn-0305.md, ../sources/sn-0309.md, ../sources/sn-0313.md, ../sources/sn-0322.md, ../sources/sn-0331.md, ../sources/sn-0335.md, ../sources/sn-0340.md, ../sources/sn-0344.md, ../sources/sn-0348.md, ../sources/sn-0352.md, ../sources/sn-0357.md, ../sources/sn-0365.md, ../sources/sn-0378.md, ../sources/sn-0382.md, ../sources/sn-0386.md, ../sources/sn-0391.md, ../sources/sn-0395.md, ../sources/sn-0399.md]
---

# Patch Tuesday

# Summary

Covered monthly with counts of fixes and exploited zero-days; January 2025 was a record at 159 CVEs and eight zero-days. Steve's recurring advice: do not expose legacy Windows services directly.

April 2023 fixed 97 flaws, June 73 with 26 RCEs.

November 2021 had 55 CVEs; January 2022 had 97, with server updates pulled for boot loops.

Episodes review May (domain controller breakage), July (84 flaws) and August 2022 (121 CVEs, DogWalk).

February to April 2019 releases were large, fixed win32k zero-days and caused AV conflicts.

Counts were 115, 113 and 111 fixes in March, April and May 2020, including zero-days in the Adobe Type library and the SMBGhost saga.

Steve's typical advice is to update soon; the December 2015 bundle had eight critical items and coincided with 78 Flash fixes.

Microsoft warns that AI discovery will keep driving record update volumes; July 2026 again broke the record (#1087).

July 2026 fixed 570 vulnerabilities, 59 critical, the third record month in a row (#1088).

September 2026 set a record with 974 fixes (114 critical, 20 wormable), pushing 2026 past 2,600 (#1096).

October 2026 set another record with 1,411 fixes and introduced experimental "risk cohorts" (#1101).

June 2011's Patch Tuesday (episode 305) fixed 34 vulnerabilities, 11 of them in IE, across 16 updates, more than half rated critical. A commentator suggested Microsoft alternates large and small months.

July 2011's Patch Tuesday (episode 309) fixed 22 flaws, 21 of them privilege elevation. The standout was a remote code execution bug in the Windows Bluetooth 2.1 stack of Vista SP1 and Windows 7, exploitable over the air without pairing.

August 2011's Patch Tuesday (episode 313) brought 13 bulletins fixing 22 vulnerabilities, continuing Microsoft's alternation of large and small months. The critical fixes were a cumulative IE update, rated critical for IE 7 to 9 but only important for IE6, and a Windows Server DNS flaw. Steve noted that the Malicious Software Removal Tool runs first because pre-existing infections had broken patched systems.

Microsoft's October 2011 Patch Tuesday fixed 23 vulnerabilities, nine critical and eight of those in Internet Explorer, and Microsoft warned that newly patched Media Center flaws were likely to be exploited soon, so Steve advised rebooting promptly.

Microsoft's December 2011 Patch Tuesday fixed at least 19 vulnerabilities in Windows, Office and Publisher, three of them critical, including the long-awaited fix for the Win32k TrueType font kernel flaw exploited by Duqu, plus ActiveX and Media Player flaws.

Microsoft's January 2012 Patch Tuesday was preannounced as seven bulletins fixing eight vulnerabilities in Windows and developer tools, one critical; it was unclear whether the SSL/TLS fix pulled in December would be included.

February 2012's Patch Tuesday brought nine Microsoft updates closing 21 vulnerabilities, four of them critical remote code execution, with about half rated likely to be exploited, alongside a critical Adobe Shockwave update.

March 2012's Patch Tuesday brought six bulletins (one critical, four important, one moderate) for Windows, Visual Studio and Expression Design, with Microsoft urging priority for the critical Remote Desktop fix MS12-020.

April 2012's Patch Tuesday brought six bulletins, four critical, including an actively exploited flaw in the ListView and TreeView controls of the Common Controls ActiveX library mscomctl.ocx, used by Internet Explorer and Office. Because applications bundle their own copies, Microsoft told third-party developers to redistribute the update, and offered setting the kill bit as a workaround.

May 2012's Patch Tuesday fixed 23 vulnerabilities, eight critical, in web browsing, file sharing and email; the top priority was MS12-029, which extended the 2011 fix for the flaw used by the Duqu worm to the same vulnerability found in Office, .NET and Silverlight.

June 2012's Patch Tuesday brought seven bundles fixing 26 flaws, 13 in Internet Explorer, plus a critical Remote Desktop flaw; an MSXML Core Services zero-day exploited through web pages and Office documents, which Brian Krebs dubbed "browse and get owned," was left to a Fix it workaround.

August 2012's Patch Tuesday brought nine bulletins, more than half critical, fixing at least 27 vulnerabilities, including remote code execution in IE 6 through 9, Remote Desktop, the Print Spooler, Windows Common Controls, JScript/VBScript on 64-bit Windows and Exchange Server; Steve urged installing them promptly.

November 2012's Patch Tuesday fixed critical flaws in IE, in Windows Explorer's handling of malformed Briefcase files, in .NET via malicious proxy auto-config files, and in kernel TrueType font handling, which Steve blamed on moving GDI into the kernel for performance, plus Excel and IIS FTP issues.

December 2012's Patch Tuesday (episode 382) brought seven updates fixing ten vulnerabilities, mostly critical, in Windows, Word and Exchange Server, including a folder-name parsing flaw in XP, Vista and 7 that allowed takeover by browsing to a specially named folder, and a critical flaw present only in IE9 and IE10.

January 2013's Patch Tuesday (episode 386) delivered seven bulletins, two critical, fixing about a dozen problems, including an XML Core Services flaw affecting nearly every Microsoft product down to Groove Server 2007 and a .NET Framework update, but not the actively exploited IE 6-8 zero-day; Adobe patched Reader and Flash the same day.

February 2013's Patch Tuesday (episode 391) fixed 57 vulnerabilities, mostly remote code execution, across IE, Office, .NET and desktop and server Windows, the second largest ever after a 64-vulnerability month in which 32 flaws came from one Google researcher.

March 2013's Patch Tuesday (episode 395) closed 20 vulnerabilities in seven bulletins across Windows, IE, Office, Silverlight and SharePoint, four rated critical. The most alarming, MS13-027, was rated only 'important' because Microsoft reserves 'critical' for remotely exploitable, wormable flaws, even though it gave anyone with brief physical access kernel-level control.

April 2013's Patch Tuesday (episode 399) delivered nine bulletins fixing 13 vulnerabilities, two critical, including two IE flaws present since the earliest versions (the rollup reached back to IE6) and a Remote Desktop client fix.

# Related

* [NTLM](../entities/ntlm.md)
* [Microsoft](../entities/microsoft.md)
* [Microsoft Exchange Server](../entities/microsoft-exchange.md)
* [Windows 10](../entities/windows-10.md)

# Mentioned in

* [SN 1001 - Artificial General Intelligence (AGI)](../sources/sn-1001.md)
* [SN 1009 - Attacking TOTP](../sources/sn-1009.md)
* [SN 1013 - Chrome Web Store Is a Mess](../sources/sn-1013.md)
* [SN 1017 - Is YOUR System Vulnerable to Rowhammer?](../sources/sn-1017.md)
* [SN 0919 - Forced Entry](../sources/sn-0919.md)
* [SN 0928 - The Massive MOVEit Maelstrom](../sources/sn-0928.md)
* [SN 0845 - Blacksmith](../sources/sn-0845.md)
* [SN 0854 - Anatomy of a Log4j Exploit](../sources/sn-0854.md)
* [SN 0871 - The New EU Surveillance State](../sources/sn-0871.md)
* [SN 0880 - RetBleed](../sources/sn-0880.md)
* [SN 0881 - The MV720](../sources/sn-0881.md)
* [SN 0884 - TLS PRIVATE KEY LEAKAGE](../sources/sn-0884.md)
* [SN 0702 - Authenticity on the Internet](../sources/sn-0702.md)
* [SN 0706 - Open Source eVoting](../sources/sn-0706.md)
* [SN 0710 - Dragonblood](../sources/sn-0710.md)
* [SN 0712 - Credential Stuffing Attacks](../sources/sn-0712.md)
* [SN 0758 - The SMBGhost Fiasco](../sources/sn-0758.md)
* [SN 0763 - The COVID Effect](../sources/sn-0763.md)
* [SN 0767 - WiFi 6](../sources/sn-0767.md)
* [SN 0529 - Listener Feedback #220](../sources/sn-0529.md)
* [SN 0533 - Listener Feedback #222](../sources/sn-0533.md)
* [SN 0537 - A Mega News Week](../sources/sn-0537.md)
* [SN 1087 - HalluSquatting, GhostApproval & GitLost](../sources/sn-1087.md)
* [SN 1088 - A Nefarious Novel Use for AI](../sources/sn-1088.md)
* [SN 1096 - Are We the Krell?](../sources/sn-1096.md)
* [SN 1101 - ECDSA'S CURVES ORIGIN](../sources/sn-1101.md)
* [SN 0305 - Ghostery](../sources/sn-0305.md)
* [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)
* [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
* [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
* [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
* [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
* [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
* [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
* [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
* [SN 0357 - Flame On!](../sources/sn-0357.md)
* [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
* [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
* [SN 0382 - QR Codes](../sources/sn-0382.md)
* [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
* [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
* [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)

# Citations

[1] [SN 1001 - Artificial General Intelligence (AGI)](../sources/sn-1001.md)
[2] [SN 1009 - Attacking TOTP](../sources/sn-1009.md)
[3] [SN 1013 - Chrome Web Store Is a Mess](../sources/sn-1013.md)
[4] [SN 1017 - Is YOUR System Vulnerable to Rowhammer?](../sources/sn-1017.md)
[5] [SN 0919 - Forced Entry](../sources/sn-0919.md)
[6] [SN 0928 - The Massive MOVEit Maelstrom](../sources/sn-0928.md)
[7] [SN 0845 - Blacksmith](../sources/sn-0845.md)
[8] [SN 0854 - Anatomy of a Log4j Exploit](../sources/sn-0854.md)
[9] [SN 0871 - The New EU Surveillance State](../sources/sn-0871.md)
[10] [SN 0880 - RetBleed](../sources/sn-0880.md)
[11] [SN 0881 - The MV720](../sources/sn-0881.md)
[12] [SN 0884 - TLS PRIVATE KEY LEAKAGE](../sources/sn-0884.md)
[13] [SN 0702 - Authenticity on the Internet](../sources/sn-0702.md)
[14] [SN 0706 - Open Source eVoting](../sources/sn-0706.md)
[15] [SN 0710 - Dragonblood](../sources/sn-0710.md)
[16] [SN 0712 - Credential Stuffing Attacks](../sources/sn-0712.md)
[17] [SN 0758 - The SMBGhost Fiasco](../sources/sn-0758.md)
[18] [SN 0763 - The COVID Effect](../sources/sn-0763.md)
[19] [SN 0767 - WiFi 6](../sources/sn-0767.md)
[20] [SN 0529 - Listener Feedback #220](../sources/sn-0529.md)
[21] [SN 0533 - Listener Feedback #222](../sources/sn-0533.md)
[22] [SN 0537 - A Mega News Week](../sources/sn-0537.md)
[23] [SN 1087 - HalluSquatting, GhostApproval & GitLost](../sources/sn-1087.md)
[24] [SN 1088 - A Nefarious Novel Use for AI](../sources/sn-1088.md)
[25] [SN 1096 - Are We the Krell?](../sources/sn-1096.md)
[26] [SN 1101 - ECDSA'S CURVES ORIGIN](../sources/sn-1101.md)
[27] [SN 0305 - Ghostery](../sources/sn-0305.md)
[28] [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)
[29] [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
[30] [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
[31] [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
[32] [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
[33] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
[34] [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
[35] [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
[36] [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
[37] [SN 0357 - Flame On!](../sources/sn-0357.md)
[38] [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
[39] [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
[40] [SN 0382 - QR Codes](../sources/sn-0382.md)
[41] [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
[42] [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
[43] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
[44] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
