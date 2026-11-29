---
type: Entity
title: "LinkedIn"
description: "Professional network accused in the 'BrowserGate' extension-scanning report."
entity_type: service
tags: [privacy]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1073.md, ../sources/sn-0473.md, ../sources/sn-0356.md, ../sources/sn-0366.md]
---

# LinkedIn

# Summary

Its roughly 2.7 MB script probed Chromium browsers for over 6,000 extensions and collected 48 device attributes into an encrypted fingerprint header; LinkedIn disputes the framing.

Its contact-import feature let researchers verify guessed email addresses of celebrities.

In June 2012 LinkedIn was caught sending users' calendar details to its servers to show profiles of meeting attendees, and then 6,458,020 unsalted SHA-1 password hashes, about 10 percent of its users, were posted online. Crackers zeroed the first five characters of hashes they had reversed; simple passwords like "linkedinsucks" fell quickly, while Leo's random password was found in the list but uncracked. Steve urged everyone to change passwords and called unsalted SHA-1 a decade-old mistake.

After LinkedIn lost 6.5 million unsalted SHA-1 password hashes in June 2012, researcher Jeremi Gosney ran them against a 500-million-word list at 15.5 billion guesses per second and cracked 20 percent in 30 seconds, 53 percent within about two hours and 64 percent in a day; about 90 percent were cracked within a couple of months.

# Related

* [Browser fingerprinting](../concepts/browser-fingerprinting.md)
* [Tracking pixels](../concepts/tracking-pixels.md)

# Mentioned in

* [SN 1073 - The FCC Bans New Consumer Routers](../sources/sn-1073.md)
* [SN 0473 - Google vs. SHA-1](../sources/sn-0473.md)
* [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
* [SN 0366 - Password Cracking Update: The Death of "Clever"](../sources/sn-0366.md)

# Citations

[1] [SN 1073 - The FCC Bans New Consumer Routers](../sources/sn-1073.md)
[2] [SN 0473 - Google vs. SHA-1](../sources/sn-0473.md)
[3] [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
[4] [SN 0366 - Password Cracking Update: The Death of "Clever"](../sources/sn-0366.md)
