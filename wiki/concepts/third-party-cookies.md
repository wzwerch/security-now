---
type: Concept
title: "Third-party cookies"
description: "Cross-site tracking mechanism Google plans to replace with browser-side ad selection."
aliases: ["Privacy Sandbox", "cookie phase-out"]
tags: [advertising, chrome, privacy, tracking]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0953.md, ../sources/sn-0957.md, ../sources/sn-0958.md, ../sources/sn-0960.md, ../sources/sn-0961.md, ../sources/sn-0968.md, ../sources/sn-0970.md, ../sources/sn-0971.md, ../sources/sn-0972.md, ../sources/sn-0973.md, ../sources/sn-0975.md, ../sources/sn-0980.md, ../sources/sn-0984.md, ../sources/sn-0985.md, ../sources/sn-0986.md, ../sources/sn-0999.md, ../sources/sn-0875.md, ../sources/sn-0876.md, ../sources/sn-0877.md, ../sources/sn-0882.md, ../sources/sn-0703.md, ../sources/sn-0405.md, ../sources/sn-0407.md, ../sources/sn-0410.md, ../sources/sn-0415.md, ../sources/sn-0416.md, ../sources/sn-0417.md, ../sources/sn-0341.md, ../sources/sn-0342.md, ../sources/sn-0344.md, ../sources/sn-0345.md, ../sources/sn-0378.md, ../sources/sn-0393.md]
---

# Third-party cookies

# Summary

Firefox partitions cookies per site; Chrome began disabling them in 2024.

Steve predicts sites will force first-party sign-ups; he praises the Sandbox design while Google delayed removal to 2025 pending UK CMA review. Studies show 65 percent of sites ignore cookie rejections.

Google delayed, then abandoned, deprecation after UK CMA review, noyb's complaint and industry pushback; Chrome will instead offer a user choice.

W3C TAG says remove them; Firefox's Total Cookie Protection and UI confusion; Firefox 132 fixes Strict mode.

Firefox partitions them, Chrome keeps delaying removal, and Steve doubts anti-tracking can succeed without regulation.

Trackers flooding cookies evicted login cookies; Safari blocks them by default.

Safari blocks, Firefox planned; sites that break.

Firefox 23 did not block them; keep until exit option; iframe use cases.

In February 2012 Jonathan Mayer showed that Google and three other ad companies sent Safari-only code that used JavaScript to submit a form inside an ad iframe, exploiting Safari's form-submission exception to get third-party cookies set despite Safari blocking them by default; Google said it would stop. Steve cited GRC's cookie data showing 84.59 percent of visitors accepted third-party cookies but only 26.65 percent of Safari users, and Leo argued tracking funds free content, a debate that continued into the next episode.

In episode 342 (2012) Steve argued that cross-site tracking was an unintended abuse of cookies, which were meant to let a site keep state with its own visitors, and proposed "cookie jars": binding third-party cookies to the first-party site where they were received, so embedded widgets keep working but cannot follow users across sites. Leo countered that tracking helps pay for free content.

In 2012 Steve told a listener that ads following him from site to site after an Amazon search are a direct product of third-party cookies, which every browser lets users disable. He also noted that if sites proxied ads through their own domain to evade blocking, the ads would only get first-party cookies and lose cross-site tracking.

In 2012 Steve recommended Firefox's network.cookie.thirdparty.sessionOnly setting as a middle ground for people who need third-party cookies for Facebook apps or some Google services: the cookies work during a session but are discarded and never stored.

Steve's GRC cookie test in November 2012 showed 85.6 percent of 57,529 weekly visitors had third-party cookies enabled, but only 30 percent of Safari users, because Safari blocks them by default, which he cited as proof of the tyranny of the default.

In February 2013 (episode 393) Steve reported that Firefox 22, planned for June 25, would disable third-party cookies by default, joining Safari, thanks to Stanford's Jonathan Mayer; GRC's long-running cookie statistics showed how sharply Safari's default lowered third-party cookie use, illustrating 'the tyranny of the default'. In Firefox 19 the setting only appeared under 'Use custom settings for history'.

# Related

* [Privacy Sandbox](privacy-sandbox.md)
* [Tracking pixels](tracking-pixels.md)
* [Google](../entities/google.md)
* [Cookie consent compliance](cookie-consent.md)
* [Email-link login](email-link-login.md)
* [Firefox](../entities/firefox.md)
* [Chrome Root Program](../entities/chrome-root-program.md)
* [Intelligent Tracking Prevention](intelligent-tracking-prevention.md)

# Mentioned in

* [SN 0953 - Active Listening](../sources/sn-0953.md)
* [SN 0957 - The Protected Audience API](../sources/sn-0957.md)
* [SN 0958 - A Week of News and Listener Views](../sources/sn-0958.md)
* [SN 0960 - UNFORESEEN CONSEQUENCES](../sources/sn-0960.md)
* [SN 0961 - BitLocker: Chipped or Cracked?](../sources/sn-0961.md)
* [SN 0968 - A Cautionary Tale](../sources/sn-0968.md)
* [SN 0970 - GhostRace](../sources/sn-0970.md)
* [SN 0971 - Chat (out of) Control](../sources/sn-0971.md)
* [SN 0972 - Passkeys:  A Shattered Dream?](../sources/sn-0972.md)
* [SN 0973 - Not So Fast](../sources/sn-0973.md)
* [SN 0975 - 312 SCIENTISTS & RESEARCHERS RESPOND](../sources/sn-0975.md)
* [SN 0980 - The Mixed Blessing of a Crappy PRNG](../sources/sn-0980.md)
* [SN 0984 - CrowdStruck](../sources/sn-0984.md)
* [SN 0985 - Platform Key Disclosure](../sources/sn-0985.md)
* [SN 0986 - How Revoking!](../sources/sn-0986.md)
* [SN 0999 - AI Vulnerability Discovery](../sources/sn-0999.md)
* [SN 0875 - The PACMAN Attack](../sources/sn-0875.md)
* [SN 0876 - Microsoft's Patchy Patches](../sources/sn-0876.md)
* [SN 0877 - The Hertzbleed Attack](../sources/sn-0877.md)
* [SN 0882 - Rowhammer's Nine Lives](../sources/sn-0882.md)
* [SN 0703 - Out in the Wild](../sources/sn-0703.md)
* [SN 0405 - Listener Feedback #168](../sources/sn-0405.md)
* [SN 0407 - Listener Feedback #169](../sources/sn-0407.md)
* [SN 0410 - Interesting & Useful Intel History](../sources/sn-0410.md)
* [SN 0415 - Listener Feedback #172](../sources/sn-0415.md)
* [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
* [SN 0417 - Listener Feedback #173](../sources/sn-0417.md)
* [SN 0341 - Can "Anonymous" Take Down the Internet?](../sources/sn-0341.md)
* [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
* [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
* [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
* [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)

# Citations

[1] [SN 0953 - Active Listening](../sources/sn-0953.md)
[2] [SN 0957 - The Protected Audience API](../sources/sn-0957.md)
[3] [SN 0958 - A Week of News and Listener Views](../sources/sn-0958.md)
[4] [SN 0960 - UNFORESEEN CONSEQUENCES](../sources/sn-0960.md)
[5] [SN 0961 - BitLocker: Chipped or Cracked?](../sources/sn-0961.md)
[6] [SN 0968 - A Cautionary Tale](../sources/sn-0968.md)
[7] [SN 0970 - GhostRace](../sources/sn-0970.md)
[8] [SN 0971 - Chat (out of) Control](../sources/sn-0971.md)
[9] [SN 0972 - Passkeys:  A Shattered Dream?](../sources/sn-0972.md)
[10] [SN 0973 - Not So Fast](../sources/sn-0973.md)
[11] [SN 0975 - 312 SCIENTISTS & RESEARCHERS RESPOND](../sources/sn-0975.md)
[12] [SN 0980 - The Mixed Blessing of a Crappy PRNG](../sources/sn-0980.md)
[13] [SN 0984 - CrowdStruck](../sources/sn-0984.md)
[14] [SN 0985 - Platform Key Disclosure](../sources/sn-0985.md)
[15] [SN 0986 - How Revoking!](../sources/sn-0986.md)
[16] [SN 0999 - AI Vulnerability Discovery](../sources/sn-0999.md)
[17] [SN 0875 - The PACMAN Attack](../sources/sn-0875.md)
[18] [SN 0876 - Microsoft's Patchy Patches](../sources/sn-0876.md)
[19] [SN 0877 - The Hertzbleed Attack](../sources/sn-0877.md)
[20] [SN 0882 - Rowhammer's Nine Lives](../sources/sn-0882.md)
[21] [SN 0703 - Out in the Wild](../sources/sn-0703.md)
[22] [SN 0405 - Listener Feedback #168](../sources/sn-0405.md)
[23] [SN 0407 - Listener Feedback #169](../sources/sn-0407.md)
[24] [SN 0410 - Interesting & Useful Intel History](../sources/sn-0410.md)
[25] [SN 0415 - Listener Feedback #172](../sources/sn-0415.md)
[26] [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
[27] [SN 0417 - Listener Feedback #173](../sources/sn-0417.md)
[28] [SN 0341 - Can "Anonymous" Take Down the Internet?](../sources/sn-0341.md)
[29] [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
[30] [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
[31] [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
[32] [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
[33] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
