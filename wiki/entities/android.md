---
type: Entity
title: "Android"
description: "Google's mobile OS, the subject of many 2018 vulnerability reports."
entity_type: software
tags: [mobile]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0701.md, ../sources/sn-0706.md, ../sources/sn-0708.md, ../sources/sn-0709.md, ../sources/sn-0673.md, ../sources/sn-0676.md, ../sources/sn-0678.md, ../sources/sn-0679.md, ../sources/sn-0685.md, ../sources/sn-0302.md, ../sources/sn-0321.md, ../sources/sn-0329.md, ../sources/sn-0355.md, ../sources/sn-0362.md, ../sources/sn-0372.md]
---

# Android

# Summary

Android security in 2019 included PNG-rendering and Media Framework flaws, the Android Q privacy changes, and Google's 2018 security report showing very low harmful-app rates on Google Play.

Stories include RAMpage, Kryptowire's 47 firmware flaws, man-in-the-disk, the Fortnite installer, a pre-Pie broadcast leak of MAC and WiFi data, the AT command analysis and CFI in the Android 9 kernel.

In May 2011 (episode 302) Google pushed a fix to 99.7 percent of Android devices (2.3.3 and earlier) for a flaw that let attackers on unsecured WiFi access and modify users' Google Contacts and Calendar. Steve advised preferring the encrypted cellular connection to open WiFi, since other apps may have the same problem.

In 2011 HTC's preinstalled logging service on many Android handsets undermined Android's permission model by giving any app with only the Internet permission access to call logs, SMS, accounts and location, which Steve contrasted with Apple's strict inter-app sandboxing.

In late 2011 Bruce Schneier relayed a Juniper Networks report of a 472 percent increase in Android malware samples since July, noting that a $25 developer account was easy to anonymize and that most new malware rooted devices through flaws present on nearly 90 percent of Android phones; Leo questioned the percentage-only figure, and Steve warned that apps are the new risky email links.

In 2012 University of Michigan researchers showed that unprivileged apps on HTC, Samsung and Motorola phones running Android 2.2 and 2.3.4 could read shared TCP counters and netstat information to help hijack other apps' connections without breaking the sandbox; Steve expected Android to restrict access to those counters.

Discussing app permissions in 2012, Steve and Leo agreed that Android and iOS apps request overly broad permissions, partly because platform APIs are coarse, and that users need granular, optional permissions; Steve praised the 200-dollar Nexus 7 as the first impressive Android tablet.

Android Beam, discussed in 2012, uses an NFC tap between two phones to exchange crypto keys and then transfers files over WiFi; Charlie Miller showed it could also make phones open content without user interaction.

# Related

* [Google](google.md)
* [Google Play Protect](google-play-protect.md)
* [Man-in-the-disk](../concepts/man-in-the-disk.md)
* [Kryptowire](kryptowire.md)
* [Control-flow integrity](../concepts/control-flow-integrity.md)

# Mentioned in

* [SN 0701 - Adiantum](../sources/sn-0701.md)
* [SN 0706 - Open Source eVoting](../sources/sn-0706.md)
* [SN 0708 - Android Security](../sources/sn-0708.md)
* [SN 0709 - URL "Ping" Tracking](../sources/sn-0709.md)
* [SN 673 - The Data Transfer Project](../sources/sn-0673.md)
* [SN 676 - The Mega FaxSploit](../sources/sn-0676.md)
* [SN 678 - Never a Dull Moment](../sources/sn-0678.md)
* [SN 679 - SonarSnoop](../sources/sn-0679.md)
* [SN 685 - Good Samaritans?](../sources/sn-0685.md)
* [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
* [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
* [SN 0329 - BrowserID](../sources/sn-0329.md)
* [SN 0355 - Poking Holes in TCP](../sources/sn-0355.md)
* [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
* [SN 0372 - NFC - Near Field Communications](../sources/sn-0372.md)

# Citations

[1] [SN 0701 - Adiantum](../sources/sn-0701.md)
[2] [SN 0706 - Open Source eVoting](../sources/sn-0706.md)
[3] [SN 0708 - Android Security](../sources/sn-0708.md)
[4] [SN 0709 - URL "Ping" Tracking](../sources/sn-0709.md)
[5] [SN 673 - The Data Transfer Project](../sources/sn-0673.md)
[6] [SN 676 - The Mega FaxSploit](../sources/sn-0676.md)
[7] [SN 678 - Never a Dull Moment](../sources/sn-0678.md)
[8] [SN 679 - SonarSnoop](../sources/sn-0679.md)
[9] [SN 685 - Good Samaritans?](../sources/sn-0685.md)
[10] [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
[11] [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
[12] [SN 0329 - BrowserID](../sources/sn-0329.md)
[13] [SN 0355 - Poking Holes in TCP](../sources/sn-0355.md)
[14] [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
[15] [SN 0372 - NFC - Near Field Communications](../sources/sn-0372.md)
