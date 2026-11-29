---
type: Concept
title: "UDP"
description: "User Datagram Protocol, the Internet's connectionless, unreliable transport used for DNS, voice and streaming."
aliases: ["User Datagram Protocol"]
tags: [networking, internet, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0313.md, ../sources/sn-0328.md]
---

# UDP

# Summary

In episode 313 (August 2011) Steve described UDP, the User (or "Unreliable") Datagram Protocol, as the minimal layer over IP. It adds a 16-bit source port, destination port, length and checksum, with ports being just agreed numbers (1 to 1023 reserved for services, such as DNS on 53). It has no delivery guarantee, ordering or congestion control, so DNS retries with backoff and real-time audio and video simply conceal lost packets.

In 2011 Steve explained that Skype and other real-time streams use UDP rather than TCP, because TCP's retransmission and in-order delivery would stall audio waiting for lost packets, while Skype simply interpolates over missing small packets; DNS also uses UDP to avoid handshake overhead for tiny queries, and UDP still carries a checksum.

# Related

* [Internet Protocol (IP)](internet-protocol.md)
* [TCP](tcp.md)
* [Skype](../entities/skype.md)

# Mentioned in

* [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
* [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)

# Citations

[1] [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
[2] [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
