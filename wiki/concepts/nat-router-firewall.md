---
type: Concept
title: "NAT router as firewall"
description: "How consumer NAT routers protect home networks and the ways that protection can lapse."
aliases: ["Hardware firewall", "NAT router"]
tags: [routers, firewalls, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0332.md, ../sources/sn-0334.md]
---

# NAT router as firewall

# Summary

In December 2011 a Helsinki listener reported that some configurable, Linux-based home routers bridge their LAN, WAN and DMZ ports for about a minute while booting, before NAT, stateful inspection and DHCP start, so a PC renewing its lease gets a public IP straight from the ISP with no protection. Steve suggested disconnecting LAN devices until the router settles and was glad PCs now have their own software firewalls.

In January 2012 Steve answered a listener who thought private 192.168 addresses protect PCs while a router reboots: the machines cannot reach out, but inbound traffic still passes through a bridging router to their TCP/IP stacks, so software firewalls matter during that window.

# Related

* [UPnP exposure and CallStranger](upnp-exposure.md)
* [ShieldsUP!](../entities/shieldsup.md)

# Mentioned in

* [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
* [SN 0334 - Listener Feedback #134](../sources/sn-0334.md)

# Citations

[1] [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
[2] [SN 0334 - Listener Feedback #134](../sources/sn-0334.md)
