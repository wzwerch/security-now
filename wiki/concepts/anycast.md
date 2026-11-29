---
type: Concept
title: "Anycast"
description: "One IP announced from many locations."
tags: [networking]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1035.md, ../sources/sn-0341.md]
---

# Anycast

# Summary

Explains Cloudflare's 1.1.1.1 performance and the BGP-driven outage.

Episode 341 (2012) introduced anycast as the technique, also used by content delivery networks, that lets many servers share one IP address, with BGP routing each query to the nearest instance; it is why the 13 DNS root addresses are backed by hundreds of physical servers.

# Related

* [Border Gateway Protocol](bgp.md)
* [Cloudflare](../entities/cloudflare.md)

# Mentioned in

* [SN 1035 - Cloudflare's 1.1.1.1 Outage](../sources/sn-1035.md)
* [SN 0341 - Can "Anonymous" Take Down the Internet?](../sources/sn-0341.md)

# Citations

[1] [SN 1035 - Cloudflare's 1.1.1.1 Outage](../sources/sn-1035.md)
[2] [SN 0341 - Can "Anonymous" Take Down the Internet?](../sources/sn-0341.md)
