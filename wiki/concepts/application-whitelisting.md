---
type: Concept
title: "Application whitelisting"
description: "Permitting only approved executables to run."
aliases: ["AppLocker"]
tags: [defense, endpoint, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0405.md, ../sources/sn-0486.md, ../sources/sn-0488.md, ../sources/sn-0489.md, ../sources/sn-0490.md, ../sources/sn-0495.md, ../sources/sn-0370.md, ../sources/sn-0373.md, ../sources/sn-0375.md, ../sources/sn-0392.md]
---

# Application whitelisting

# Summary

Good but not a substitute for patching.

Steve and listeners champion Windows AppLocker, including a university IT director reporting zero infections in four years across 400 machines, as the real fix after Sony; works with publisher-signature rules and local policy on Ultimate or Enterprise.

In 2012 Mark Russinovich, who had promoted whitelisting since about 2000 at Winternals, said curated app stores had made iOS, Windows Phone and Windows 8 whitelisted ecosystems with dramatic security benefits, while blacklist antimalware had largely failed; his custom demo malware evades antivirus but would be blocked by whitelisting, which he wants mandated for critical infrastructure. Steve likened the shift to firewalls moving from default-allow to default-deny.

In October 2012 a Bit9 employee pointed out that Russinovich's whitelisting answers a library admin's antivirus failures; Leo described Mountain Lion's Gatekeeper options (App Store only, App Store plus identified developers, or anywhere), and Steve predicted we will look back on running arbitrary software as a bygone era.

In 2012 a Dutch listener asked who should control whitelists, given Apple's non-security exclusions; Steve doubted users could manage them and said more bulletproof systems are the answer, noting he opens suspicious mail on his iPad because it lacks Flash and Java.

In episode 392 (2013) Steve presented the CSIS paper by Jim Lewis, built on Australia's Defence Signals Directorate and NSA research: whitelisting so only preauthorized software runs, very rapid patching of OS and applications, and minimizing administrative privileges together reduced risk by 85 percent and often to zero; Steve compared whitelisting to curated app stores.

# Related

* [AppLocker](../entities/applocker.md)

# Mentioned in

* [SN 0405 - Listener Feedback #168](../sources/sn-0405.md)
* [SN 0486 - Listener Feedback #203](../sources/sn-0486.md)
* [SN 0488 - The (In)Security of 2014](../sources/sn-0488.md)
* [SN 0489 - Listener Feedback #204](../sources/sn-0489.md)
* [SN 0490 - The Enigma Machine](../sources/sn-0490.md)
* [SN 0495 - HTTP/2](../sources/sn-0495.md)
* [SN 0370 - Mark Russinovich & Other News](../sources/sn-0370.md)
* [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
* [SN 0375 - Listener Feedback #153](../sources/sn-0375.md)
* [SN 0392 - The Internet Underworld](../sources/sn-0392.md)

# Citations

[1] [SN 0405 - Listener Feedback #168](../sources/sn-0405.md)
[2] [SN 0486 - Listener Feedback #203](../sources/sn-0486.md)
[3] [SN 0488 - The (In)Security of 2014](../sources/sn-0488.md)
[4] [SN 0489 - Listener Feedback #204](../sources/sn-0489.md)
[5] [SN 0490 - The Enigma Machine](../sources/sn-0490.md)
[6] [SN 0495 - HTTP/2](../sources/sn-0495.md)
[7] [SN 0370 - Mark Russinovich & Other News](../sources/sn-0370.md)
[8] [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
[9] [SN 0375 - Listener Feedback #153](../sources/sn-0375.md)
[10] [SN 0392 - The Internet Underworld](../sources/sn-0392.md)
