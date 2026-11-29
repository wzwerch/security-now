---
type: Entity
title: "libupnp"
description: "Portable UPnP SDK, originally from Intel, with remote code execution flaws found in 2013."
aliases: ["Portable UPnP SDK", "Intel UPnP SDK"]
entity_type: software
tags: [upnp, routers, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0389.md]
---

# libupnp

# Summary

In episode 389 (2013) Steve explained that libupnp, the open-source Portable UPnP SDK derived from Intel's reference implementation, had eight newly found flaws exploitable by one spoofable UDP packet and matched 23 million of the 81 million exposed devices; reading the code, he said it had no buffer overrun or input checks, like example code never meant for production.

# Related

* [UPnP exposure and CallStranger](../concepts/upnp-exposure.md)
* [MiniUPnP](miniupnp.md)

# Mentioned in

* [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)

# Citations

[1] [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)
