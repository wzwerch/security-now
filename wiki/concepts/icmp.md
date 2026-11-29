---
type: Concept
title: "ICMP"
description: "Internet Control Message Protocol, used for ping, traceroute and error reporting."
aliases: ["Internet Control Message Protocol", "ping", "traceroute", "path MTU discovery"]
tags: [networking, internet, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0313.md, ../sources/sn-0314.md]
---

# ICMP

# Summary

Part 2 of How the Internet Works (episode 313, August 2011) explained ICMP as the Internet's plumbing protocol, carried inside IP. Ping is echo request (type 8) and echo reply (type 0), answered by the IP stack itself. Type 3, destination unreachable, carries subtypes such as network, host, protocol and port unreachable and fragmentation needed, and time exceeded reports TTL expiry. Path MTU discovery sets the Don't Fragment bit so routers report their link's maximum size. Steve noted abuse of ping for host discovery and floods, the case for stealthing, and failures when routers mishandle these messages.

Listener follow-ups in episode 314 (August 2011): ICMP echo payloads can be any size up to the path MTU and carry arbitrary data, so encrypted tunnels can hide in pings that firewalls pass, a technique Steve had already listed for his VPN design. Spoofing a victim's source IP on packets sent with too-short TTLs, or on pings or TCP SYNs, makes routers and servers reflect traffic at the victim, a method used by early script-kiddie botnets.

# Related

* [Internet Protocol (IP)](internet-protocol.md)
* [Stealth ports](stealth-ports.md)
* [UDP](udp.md)

# Mentioned in

* [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
* [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)

# Citations

[1] [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
[2] [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
