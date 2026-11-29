---
type: Concept
title: "Internet Protocol (IP)"
description: "The Internet's base datagram protocol that addresses and carries every packet."
aliases: ["IP", "IPv4", "IP datagram"]
tags: [networking, internet, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0309.md, ../sources/sn-0313.md, ../sources/sn-0314.md]
---

# Internet Protocol (IP)

# Summary

In episode 309 (July 2011) Steve presented the nested protocol hierarchy as the third founding concept of the Internet. The IP datagram, with a 4-bit version field, 32-bit source and destination addresses, checksum and lengths in a minimal 20-byte header, carries any payload: TCP, UDP, ICMP or even tunneled IPv6. Ports exist only in the higher-layer protocols. He said the design was so lean and careful that it has survived for decades almost unchanged.

In episode 313 (August 2011) Steve explained the IP header's 8-bit Time To Live, which every router decrements. At zero the packet is dropped and an ICMP time-exceeded message returned, which keeps routing loops from clogging the Internet with immortal packets. Early systems' TTLs of 16 or 32 became too small as the "Internet diameter" grew, so modern stacks use 128 or 255. Routers may fragment packets but never reassemble them.

In episode 314 (August 2011) Steve answered listeners: every ICMP, UDP or TCP packet inherits its TTL from the enclosing IP header. Paths can change from moment to moment, with "flapping" links rerouting traffic and packets arriving out of order, and only TCP restores ordering. The TCP/IP "stack" is a conceptual layering that wraps data going down and unwraps it coming up, and router forwarding doesn't use a full stack.

# Related

* [Packet switching and best-effort delivery](packet-switching.md)
* [IPv6 transition](ipv6.md)
* [TCP](tcp.md)
* [UDP](udp.md)

# Mentioned in

* [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)
* [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
* [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)

# Citations

[1] [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)
[2] [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
[3] [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
