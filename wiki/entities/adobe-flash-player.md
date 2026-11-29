---
type: Entity
title: "Adobe Flash Player"
description: "Browser plugin repeatedly exploited in 2015."
aliases: ["Flash"]
entity_type: software
tags: [end-of-life, plugin]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0797.md, ../sources/sn-0799.md, ../sources/sn-0649.md, ../sources/sn-0653.md, ../sources/sn-0514.md, ../sources/sn-0515.md, ../sources/sn-0516.md, ../sources/sn-0520.md, ../sources/sn-0521.md, ../sources/sn-0523.md, ../sources/sn-0526.md, ../sources/sn-0430.md, ../sources/sn-0434.md, ../sources/sn-0441.md, ../sources/sn-0302.md, ../sources/sn-0304.md, ../sources/sn-0308.md, ../sources/sn-0313.md, ../sources/sn-0314.md, ../sources/sn-0320.md, ../sources/sn-0326.md, ../sources/sn-0327.md, ../sources/sn-0328.md, ../sources/sn-0331.md, ../sources/sn-0339.md, ../sources/sn-0365.md, ../sources/sn-0373.md, ../sources/sn-0377.md, ../sources/sn-0382.md, ../sources/sn-0394.md, ../sources/sn-0395.md]
---

# Adobe Flash Player

# Summary

Adobe shipped a final update with a kill switch and browsers removed Flash in January 2021; Flashpoint and Ruffle preserve content.

A North Korean zero-day via Office documents hit Flash 28.0.0.137; usage fell from 80% to under 8% of daily Chrome users.

Zero-days from APT3 and from the Hacking Team leak, Amazon banning Flash ads, Chrome click-to-play defaults, and multiple emergency updates.

Emergency zero-day updates in December 2013 and February 2014 (integer underflow, exploited in the wild); malicious Flash files embedded in Word attachments.

In May 2011 (episode 302) Adobe released Flash 10.3 to fix several vulnerabilities on Windows, Mac, Linux, Solaris, Chrome and Android, one of them a memory-corruption bug already exploited in the wild. Steve noted Adobe had stopped talking about quarterly updates.

In June 2011 (episode 304) Adobe released an out-of-band fix for an exploited Flash cross-site scripting zero-day on Windows, Mac, Linux, Solaris and Android, with Chrome getting it first.

In episode 308 (July 2011) Steve advised removing Adobe Shockwave, an older plug-in once used for games like Elf Bowling, unless you know you need it, saying it is probably worse than Flash because it gets less attention.

In August 2011 (episode 313) Adobe fixed 13 critical vulnerabilities across Flash (moving to 10.3.183.5), AIR and Shockwave on Windows, Mac, Linux, Solaris and Android. Chrome updated its built-in Flash automatically. Steve suggested visiting adobe.com/shockwave/welcome: if it offers to install the plug-in, you don't have it, which is best.

The August 2011 dispute over Flash bug counts (episode 314) set Tavis Ormandy's 400 reported bugs against Adobe's roughly 80 CVEs. Steve's reaction to Adobe's explanation was "Just fix the damn stuff."

In September 2011 Adobe pushed an emergency, out-of-cycle Flash Player update to version 10.3.183.10 to fix an actively exploited cross-site scripting flaw. In the same week SANS reported a Mac Trojan disguised as a Flash Player installer, prompting the advice to download Flash only from Adobe.

In November 2011 Adobe formally abandoned Flash for mobile devices, finishing with version 11.1 for Android and the BlackBerry PlayBook and agreeing that HTML5 is the right solution for video, a day after announcing a 7 percent workforce cut of 750 jobs; Steve noted Steve Jobs did not live to see the victory of iOS's refusal to support Flash.

In November 2011 Steve predicted that HTML5 with JavaScript would make Flash an interim technology, noting how many people had been infected through Flash and that Adobe had too much power without enough responsibility.

In November 2011 Steve rejected a listener's argument that compiled Flash protects code better than HTML5, since Flash is p-code that decompilers reverse easily, and urged listeners to update less-savvy relatives' Flash over the holidays because many people cancel update prompts, often annoyed by the license agreement.

In December 2011 a Russian vulnerability research firm demonstrated two Flash zero-days that bypassed DEP, ASLR and Internet Explorer's sandbox on Windows, but refused to tell Adobe because Adobe does not pay, selling protection only to its customers.

In February 2012 Adobe released a public beta of Flash Player for Firefox running in a sandbox that blocks actions such as installing or deleting files, as Chrome's integrated Flash and Reader X already did; Steve noted Reader X's sandbox had held against recent zero-days.

In August 2012 Adobe patched Flash Player 11.3.300.270 and earlier on all platforms for a flaw exploited in targeted attacks through malicious Word documents using the ActiveX Flash control; Steve recommended confirming version 11.3.300.271.

On October 8, 2012 Adobe released an emergency out-of-cycle Flash update fixing 25 vulnerabilities, and Microsoft updated the Flash player built into IE10 just an hour later.

On November 6, 2012 Adobe shipped a scheduled update fixing seven critical Flash and AIR vulnerabilities on Windows, Mac, Linux and Android; Steve recommended a distribution page that avoids the pre-checked McAfee offer.

In December 2012 (episode 382) Adobe updated Flash and AIR for Windows, Mac, Linux and Android; Steve noted that the Flash players built into IE10 and Chrome update themselves.

In March 2013 (episode 394) Apple updated Safari to block all but the most recent version of Flash, joining Firefox, Chrome and IE in proactively policing plugin versions; Safari also puts idle plugins to sleep.

In March 2013 (episode 395) Adobe shipped its fourth Flash update in four weeks, version 11.6.602.180, fixing four flaws and this time pushing it immediately; Steve recommended click-to-play Flash such as Firefox with NoScript, since malicious Flash is usually embedded invisibly.

# Related

* [End-of-support devices on the internet](../concepts/end-of-support-iot.md)
* [Hacking Team](hacking-team.md)
* [APT3](apt3.md)
* [Adobe](adobe.md)
* [Malvertising](../concepts/malvertising.md)

# Mentioned in

* [SN 0797 - SolarWinds](../sources/sn-0797.md)
* [SN 0799 - Sunburst & Supernova](../sources/sn-0799.md)
* [SN 649 - Meltdown & Spectre Emerge](../sources/sn-0649.md)
* [SN 653 - "MemCrashed" DDoS Attacks](../sources/sn-0653.md)
* [SN 0514 - Tor's Astoria Client](../sources/sn-0514.md)
* [SN 0515 - A Crazy News Week!](../sources/sn-0515.md)
* [SN 0516 - SQRL Revisited](../sources/sn-0516.md)
* [SN 0520 - The Quest for Surfing Safety](../sources/sn-0520.md)
* [SN 0521 - Security Is Difficult](../sources/sn-0521.md)
* [SN 0523 - uBlock Origin](../sources/sn-0523.md)
* [SN 0526 - iOS Content Filters](../sources/sn-0526.md)
* [SN 0430 - Listener Feedback #178](../sources/sn-0430.md)
* [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
* [SN 0441 - Password Policies](../sources/sn-0441.md)
* [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
* [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
* [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
* [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
* [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
* [SN 0327 - Internet Privacy Update](../sources/sn-0327.md)
* [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
* [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
* [SN 0339 - "ScriptNo" for Chrome](../sources/sn-0339.md)
* [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
* [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
* [SN 0377 - Listener Feedback #154](../sources/sn-0377.md)
* [SN 0382 - QR Codes](../sources/sn-0382.md)
* [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)

# Citations

[1] [SN 0797 - SolarWinds](../sources/sn-0797.md)
[2] [SN 0799 - Sunburst & Supernova](../sources/sn-0799.md)
[3] [SN 649 - Meltdown & Spectre Emerge](../sources/sn-0649.md)
[4] [SN 653 - "MemCrashed" DDoS Attacks](../sources/sn-0653.md)
[5] [SN 0514 - Tor's Astoria Client](../sources/sn-0514.md)
[6] [SN 0515 - A Crazy News Week!](../sources/sn-0515.md)
[7] [SN 0516 - SQRL Revisited](../sources/sn-0516.md)
[8] [SN 0520 - The Quest for Surfing Safety](../sources/sn-0520.md)
[9] [SN 0521 - Security Is Difficult](../sources/sn-0521.md)
[10] [SN 0523 - uBlock Origin](../sources/sn-0523.md)
[11] [SN 0526 - iOS Content Filters](../sources/sn-0526.md)
[12] [SN 0430 - Listener Feedback #178](../sources/sn-0430.md)
[13] [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
[14] [SN 0441 - Password Policies](../sources/sn-0441.md)
[15] [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
[16] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[17] [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
[18] [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
[19] [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
[20] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
[21] [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
[22] [SN 0327 - Internet Privacy Update](../sources/sn-0327.md)
[23] [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
[24] [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
[25] [SN 0339 - "ScriptNo" for Chrome](../sources/sn-0339.md)
[26] [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
[27] [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
[28] [SN 0377 - Listener Feedback #154](../sources/sn-0377.md)
[29] [SN 0382 - QR Codes](../sources/sn-0382.md)
[30] [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
[31] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
