---
type: Entity
title: "Blizzard Entertainment"
description: "Game maker whose updater flaw was reported by Tavis Ormandy."
entity_type: organization
tags: [gaming]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0648.md, ../sources/sn-0308.md]
---

# Blizzard Entertainment

# Summary

A weakly authenticated update service let any website run code on gamers' PCs; Blizzard went silent, shipped a poor fix, then apologized and agreed to a proper fix.

In episode 308 (July 2011) Steve explained why Blizzard stopped requiring its World of Warcraft authenticator code on every login. It had made the token, a modified Vasco device sold at cost, effectively mandatory after rampant account theft, but malware (emcor.dll) relayed codes to attackers in real time. Blizzard switched to asking for the code only when a login looks unusual, for example from a new IP address. Steve considered that risk-based approach sensible.

# Related

* [Tavis Ormandy](tavis-ormandy.md)

# Mentioned in

* [SN 648 - Post Spectre?](../sources/sn-0648.md)
* [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)

# Citations

[1] [SN 648 - Post Spectre?](../sources/sn-0648.md)
[2] [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
