---
type: Entity
title: "Flashback trojan"
description: "Mac botnet malware of 2011-2012 that infected over 600,000 Macs through an unpatched Java flaw."
aliases: ["Flashfake", "Flashback"]
entity_type: software
tags: [malware, macos, botnet, java, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0348.md, ../sources/sn-0351.md]
---

# Flashback trojan

# Summary

In April 2012 Steve covered Flashback (also called Flashfake), the Mac botnet that began in September 2011 as a fake Flash update prompt and later exploited a Java flaw Oracle had patched in February but Apple had not. Kaspersky sinkholed one of its generated domains and counted about 670,000 infected Macs, roughly 300,000 in the U.S., using the UUIDs the bots reported, and offered FlashbackCheck.com and a removal tool. Steve said the bot did not want to hurt users but to use their Macs for spam and DDoS, and that it could be removed cleanly.

Symantec's 2012 analysis of Flashback's ad-click component showed it loaded into Chrome, Firefox and Safari, intercepted Google search and ad-click requests, and redirected them to the attackers' servers so they, not Google, collected the click revenue, about 8 cents per click; Steve estimated the botnet earned about $10,000 a day.

# Related

* [Kaspersky](kaspersky.md)
* [Java](java.md)
* [Apple](apple.md)
* [Domain generation algorithms](../concepts/domain-generation-algorithm.md)

# Mentioned in

* [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
* [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)

# Citations

[1] [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
[2] [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
