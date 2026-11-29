---
type: Entity
title: "iOS"
description: "Apple's mobile operating system for iPhone and iPad."
aliases: ["iPhone OS"]
entity_type: software
tags: [apple, mobile, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0311.md, ../sources/sn-0324.md, ../sources/sn-0330.md]
---

# iOS

# Summary

In July 2011 (episode 311) Apple shipped iOS 4.3.5 to fix a flaw found by Recurity Labs for Germany's BSI. iOS had never checked the X.509 Basic Constraints CA bit, so any end-entity certificate could sign further certificates, letting an attacker with an ordinary certificate impersonate any site and intercept SSL/TLS for Safari and every app using the iOS crypto framework. Devices older than the 3GS could not get the fix.

In 2011 a listener unlocked his brother's iPad by reading the four passcode digits from screen smudges and trying birthday combinations; Steve recommended switching to the full-keyboard passcode, which spreads taps over many keys, and enabling erase after repeated failed attempts. Leo described a Smart Cover (or any magnet) trick that reopened a locked iPad to whatever app was last running.

In December 2011 an iOS developer told Steve that his six App Store apps wait four weeks after submission, check the real date at time.nist.gov and then fetch instructions from his own server, sending usage data back without Apple's or users' knowledge; Steve said this shows Apple cannot know what apps really do, so users should install few apps and prefer reputable developers.

# Related

* [Apple](apple.md)

# Mentioned in

* [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
* [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
* [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)

# Citations

[1] [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
[2] [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
[3] [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
