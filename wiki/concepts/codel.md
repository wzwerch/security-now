---
type: Concept
title: "CoDel"
description: "Kathie Nichols and Van Jacobson's parameterless queue management algorithm against bufferbloat."
aliases: ["Controlled Delay", "Controlling Queue Delay"]
tags: [networking, bufferbloat, latency, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0352.md, ../sources/sn-0359.md]
---

# CoDel

# Summary

In May 2012 Steve reported that Kathie Nichols and Van Jacobson, the designer of TCP's congestion control, had published "Controlling Queue Delay" in ACM Queue, describing CoDel: a parameterless adaptive queue management algorithm that separates good queue from bad, keeps delay low while allowing bursts, is insensitive to round-trip time, link rate and load, adapts to changing WiFi link rates, and is simple enough for cheap home routers. It changes router buffering rather than TCP and was already running in CeroWrt; Steve called it potentially the holy grail for bufferbloat.

Episode 359 (June 2012) explained CoDel in detail: it tracks each packet's sojourn time in the queue, and if the minimum sojourn time stays above a 5ms target for 100ms it enters a dropping state, dropping packets at an accelerating rate (the interval shrinks in inverse proportion to the square root of the drop count) until delay returns to target. It needs only four state variables and integer math, has no tuning knobs, works from $30 home routers to silicon core routers, adapts within moments to WiFi-style bandwidth swings where RED and tail drop fail, and keeps throughput near 90 to 100 percent; it was in CeroWrt and could reach routers through firmware updates.

# Related

* [Bufferbloat](bufferbloat.md)
* [OpenWrt](../entities/openwrt.md)

# Mentioned in

* [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
* [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)

# Citations

[1] [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
[2] [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)
