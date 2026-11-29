---
type: Entity
title: "Internet Explorer"
description: "Microsoft's legacy browser."
aliases: ["IE"]
entity_type: software
tags: [browser, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0490.md, ../sources/sn-0496.md, ../sources/sn-0498.md, ../sources/sn-0303.md, ../sources/sn-0332.md, ../sources/sn-0364.md, ../sources/sn-0369.md, ../sources/sn-0370.md, ../sources/sn-0371.md, ../sources/sn-0376.md, ../sources/sn-0378.md, ../sources/sn-0382.md, ../sources/sn-0385.md, ../sources/sn-0386.md, ../sources/sn-0387.md]
---

# Internet Explorer

# Summary

Patched for FREAK in March 2015, the last major browser to add HSTS, and flaky with SPDY.

In episode 303 (June 2011) Steve covered an unpatched IE zero-day affecting all versions, including fully patched IE9, shown at Hack in the Box Amsterdam. HTML5 drag-and-drop combined with iframes and a security-zone flaw let a Facebook puzzle app steal session cookies even over HTTPS. Microsoft downplayed it because it requires user interaction.

In December 2011 Microsoft announced that starting in 2012 Internet Explorer would update itself silently in the background, opt-out and respecting earlier refusals, beginning in Australia and Brazil, as part of its push to move users off IE6; XP users would only reach IE 8.

IE10, due for Windows 7 and 8, was announced in August 2012 to ship with Do Not Track enabled by default in express setup, making it the first browser to do so.

In September 2012 Leo clarified that IE10 enables Do Not Track only through its express setup, and Apache responded by ignoring IE10's DNT header as non-compliant with the W3C standard.

In September 2012 a zero-day affecting IE 9 and earlier on all Windows versions (but not IE10) was found in the wild installing Poison Ivy and was in Metasploit within days. Microsoft could only recommend EMET or high security zone settings until a fix, so Steve advised not using IE for general browsing.

Two days after the September 2012 IE zero-day was discussed, Microsoft pushed an out-of-cycle update through Windows Update fixing it and four privately reported flaws, rated critical for IE 6 through 9 on clients and moderate on servers.

IE10 shipped in October 2012 with Do Not Track enabled by default, and Microsoft said the same default would apply when IE10 came to Windows 7.

The IE10 preview for Windows 7 (November 2012) shows a "New privacy setting" notice on first run stating that sites receive a Do Not Track request, and places the checked-by-default "Always send Do Not Track header" option under the Advanced tab.

In episode 382 (December 2012) Steve noted a critical patch for a flaw that exists only in IE9 and IE10, introduced with new features, as evidence that newer code is not always better than code that has been pounded on longer.

At the start of 2013 (episode 385) a zero-day in IE 6, 7 and 8, a remote code execution flaw in how IE accesses deleted or improperly allocated objects in memory, was being exploited in targeted attacks; IE 9 and 10 were not affected. Microsoft released the 'MSHTML Shim Workaround' Fix it (KB 2794220), which blocks exploitation without fixing the bug, and Steve urged IE-standardized companies to deploy it.

By episode 386 (January 2013) the IE 6-8 zero-day remained unpatched after Patch Tuesday, Microsoft's Fix it shim had been found to be bypassable, and Brian Krebs reported the exploit had been added to Metasploit, so Steve advised minimizing use of those IE versions.

On January 14, 2013 (episode 387) Microsoft released the out-of-cycle MS13-008, fully fixing the IE 6-8 zero-day that its Fix it shim had only partly blocked.

# Related

* [Microsoft](microsoft.md)

# Mentioned in

* [SN 0490 - The Enigma Machine](../sources/sn-0490.md)
* [SN 0496 - Listener Feedback #207](../sources/sn-0496.md)
* [SN 0498 - FREAK and RowHammer](../sources/sn-0498.md)
* [SN 0303 - Password Haystacks](../sources/sn-0303.md)
* [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
* [SN 0364 - Mat Honan's Weekend](../sources/sn-0364.md)
* [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
* [SN 0370 - Mark Russinovich & Other News](../sources/sn-0370.md)
* [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
* [SN 0376 - Fully Homomorphic Encryption (FHE)](../sources/sn-0376.md)
* [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
* [SN 0382 - QR Codes](../sources/sn-0382.md)
* [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
* [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
* [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)

# Citations

[1] [SN 0490 - The Enigma Machine](../sources/sn-0490.md)
[2] [SN 0496 - Listener Feedback #207](../sources/sn-0496.md)
[3] [SN 0498 - FREAK and RowHammer](../sources/sn-0498.md)
[4] [SN 0303 - Password Haystacks](../sources/sn-0303.md)
[5] [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
[6] [SN 0364 - Mat Honan's Weekend](../sources/sn-0364.md)
[7] [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
[8] [SN 0370 - Mark Russinovich & Other News](../sources/sn-0370.md)
[9] [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
[10] [SN 0376 - Fully Homomorphic Encryption (FHE)](../sources/sn-0376.md)
[11] [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
[12] [SN 0382 - QR Codes](../sources/sn-0382.md)
[13] [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
[14] [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
[15] [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
