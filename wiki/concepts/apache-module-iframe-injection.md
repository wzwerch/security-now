---
type: Concept
title: "Malicious Apache module iframe injection"
description: "2012-2013 campaign in which a rogue Apache module and backdoored SSH daemon stealthily injected malware iframes into hosted sites."
aliases: ["Apache malicious module", "iframe injection"]
tags: [web-servers, malware, linux, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0398.md]
---

# Malicious Apache module iframe injection

# Summary

In April 2013 (episode 398) Steve described a malicious Apache module, seen since August 2012 on more than 2,000 servers running Apache 2.2.2 or later and hosting some 20,000 sites, including the L.A. Times and media.seagate.com. Sitting in Apache's request pipeline, it injected iframes pointing to malware hosted on other hacked sites, but only for selected Windows visitors, never for known security researchers' IPs or search spiders, using cookies and referrer checks to stay hidden. Infected servers also had a backdoored SSH daemon that bypassed authentication and harvested admins' credentials for lateral spread; Unmask Parasites' Dennis said attackers were somehow gaining root, even on a hardened server, without log traces.

# Related

* [Apache HTTP Server](../entities/apache-http-server.md)
* [Watering-hole attack](watering-hole-attack.md)

# Mentioned in

* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)

# Citations

[1] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
