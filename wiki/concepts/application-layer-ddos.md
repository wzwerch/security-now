---
type: Concept
title: "Application-layer (layer 7) DDoS"
description: "DDoS that floods servers with valid requests, measured in requests per second."
aliases: ["RPS attack"]
tags: [ddos]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0836.md, ../sources/sn-0336.md]
---

# Application-layer (layer 7) DDoS

# Summary

Unlike SYN floods and reflection attacks, layer-7 floods use completed TCP connections, cannot spoof sources, and are hard to filter because each request looks valid.

In January 2012 Steve described a shift to slow-motion denial-of-service attacks that dribble requests to servers or force them to dribble replies, for instance by advertising a zero TCP receive window, tying up connection resources with valid but slow connections and almost no bandwidth, which existing flood defenses could not detect.

# Related

* [DDoS attack](ddos-attack.md)
* [Meris botnet](../entities/meris-botnet.md)

# Mentioned in

* [SN 0836 - The Meris Botnet](../sources/sn-0836.md)
* [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)

# Citations

[1] [SN 0836 - The Meris Botnet](../sources/sn-0836.md)
[2] [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)
