---
type: Concept
title: "SYN flood"
description: "Denial-of-service attack that exhausts a server's half-open TCP connection resources or overwhelms routers with minimum-size SYN packets."
aliases: ["SYN flooding"]
tags: [ddos, tcp, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0323.md]
---

# SYN flood

# Summary

Episode 323 explained SYN floods: a server allocates memory and retransmission timers for every incoming SYN, so an attacker sending spoofed SYNs and never completing the handshake can exhaust the connection pool, and in TCP's early days one machine could take down a major site. A second effect is that 60-byte SYN packets let a flood present routers with about 25 times the packets per second of 1,500-byte data traffic, collapsing routers upstream of the target. Early defenses were front-end proxy appliances that absorbed half-open connections and discarded the oldest ones.

# Related

* [TCP](tcp.md)
* [SYN cookies](syn-cookies.md)
* [DDoS attack](ddos-attack.md)

# Mentioned in

* [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)

# Citations

[1] [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
