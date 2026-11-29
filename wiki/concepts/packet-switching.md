---
type: Concept
title: "Packet switching and best-effort delivery"
description: "The Internet's founding design of routing independent packets over shared links and silently dropping them under congestion."
aliases: ["packet routing", "best effort delivery"]
tags: [networking, internet, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0309.md]
---

# Packet switching and best-effort delivery

# Summary

Episode 309 (July 2011) opened the How the Internet Works series with packet routing as the first founding concept. Earlier computer links were leased lines or switched circuits dedicated to two endpoints, while the Internet chopped data into addressed packets that share links and routers. The second concept is "best effort": routers buffer bursts but silently drop packets when an outgoing buffer is full, without notifying anyone, because notices would add to congestion. Reliability is left to TCP at the endpoints.

# Related

* [Internet Protocol (IP)](internet-protocol.md)
* [TCP](tcp.md)

# Mentioned in

* [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)

# Citations

[1] [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)
