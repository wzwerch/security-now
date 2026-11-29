---
type: Concept
title: "Bogon and reserved IPv4 space"
description: "Special-use IPv4 ranges proposed for reclamation."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0846.md, ../sources/sn-0847.md, ../sources/sn-0387.md]
---

# Bogon and reserved IPv4 space

# Summary

The IETF 127/8 proposal and the IPv4 Unicast Extensions Project would free loopback, 0/8 and 240/4 space, with compatibility caveats.

In episode 387 (2013) a listener allocated addresses in 5.0.0.0/8, released by RIPE and formerly used by Hamachi, found GoDaddy and Adobe unreachable over TCP and UDP though ICMP passed. Steve blamed overzealous router tables that still drop formerly unallocated ranges alongside the private ones, and suggested a TCP or UDP traceroute to find the blocking router.

# Related

* [IPv6 transition](ipv6.md)

# Mentioned in

* [SN 0846 - HTTP REQUEST SMUGGLING](../sources/sn-0846.md)
* [SN 0847 - Bogons Begone!](../sources/sn-0847.md)
* [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)

# Citations

[1] [SN 0846 - HTTP REQUEST SMUGGLING](../sources/sn-0846.md)
[2] [SN 0847 - Bogons Begone!](../sources/sn-0847.md)
[3] [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
