---
type: Concept
title: "DNS root servers"
description: "The 13 anycast root name server addresses at the top of the DNS hierarchy."
aliases: ["root DNS servers", "DNS root"]
tags: [dns, internet-infrastructure, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0341.md, ../sources/sn-0342.md]
---

# DNS root servers

# Summary

Episode 341 (2012) examined whether the DNS root could be knocked offline. Steve explained that the 13 roots, a through m, are really 13 IP addresses anycast to hundreds of servers worldwide (the I root alone in 25 countries), that they mainly serve long-lived top-level-domain records so caches would keep resolving for days, and that the 2007 attack on the roots disrupted only a few of the weaker ones.

Answering a listener in 2012 who suggested search engines could link to IP addresses during a DNS outage, Steve noted that modern pages pull scripts, images and media from many other named hosts, so keeping DNS itself robust makes more sense than workarounds.

# Related

* [Anycast](anycast.md)
* [DNS TTL and SOA expiry](dns-ttl-caching.md)
* [DDoS attack](ddos-attack.md)

# Mentioned in

* [SN 0341 - Can "Anonymous" Take Down the Internet?](../sources/sn-0341.md)
* [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)

# Citations

[1] [SN 0341 - Can "Anonymous" Take Down the Internet?](../sources/sn-0341.md)
[2] [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
