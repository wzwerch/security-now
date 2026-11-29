---
type: Concept
title: "Bufferbloat"
description: "Excessive buffering in routers and drivers that inflates latency and defeats TCP congestion control."
aliases: ["buffer bloat"]
tags: [networking, tcp, latency, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0345.md, ../sources/sn-0346.md, ../sources/sn-0348.md, ../sources/sn-0352.md, ../sources/sn-0359.md, ../sources/sn-0360.md, ../sources/sn-0362.md]
---

# Bufferbloat

# Summary

Episode 345 (March 2012) explained bufferbloat: as RAM became cheap, router and network driver makers added huge buffers, but TCP relies on timely packet loss at the bottleneck to learn when to slow down. A deep buffer keeps acknowledgments flowing, so senders overshoot, the queue fills, and every other flow, including web browsing, games and VoIP, waits behind it; a full upstream buffer even delays the acknowledgments downloads need. Steve described Random Early Detection, TCP global synchronization, Bufferbloat.net's CeroWrt firmware and Linux 3.3's Byte Queue Limits, and noted there is no single optimal buffer size.

After episode 345, listeners reported Netalyzr measurements of 2,000ms downlink and 5,700ms or even 7,500ms uplink buffering. Steve said there were as yet no user-serviceable fixes beyond avoiding saturating uploads while others need interactivity, and praised Astaro's gateway for combining SFQ and RED queuing with an upload optimizer that moves SYN, short ACK and DNS packets to the front of the queue.

In 2012 a listener fixed his bufferbloat by using his router's QoS setting to cap upstream bandwidth at 600Kb, just under his 650Kb link, cutting ping times during a large upload from over 500ms to about 80ms. Steve explained that sending slightly slower than the bottleneck keeps any buffer from filling, and that more bandwidth makes buffers harder to fill.

In May 2012 Steve announced CoDel, Nichols and Jacobson's new queue management algorithm, as a likely real solution to bufferbloat, and explained that testing bufferbloat requires traffic through the Internet bottleneck, such as pinging a game server while downloading a podcast, not a transfer between two home machines.

Revisiting bufferbloat in June 2012, Steve explained that buffers should absorb bursts, not hold standing queues; queues form wherever a fast link feeds a slow one, such as a 100Mb home LAN into a 2Mb uplink, and dropped packets are the signal TCP needs. Tail drop and Random Early Detection require tuning to bandwidth and traffic, and fail under WiFi's constantly changing link rates, which is why coffee-shop WiFi is so poor; CoDel addresses all of this.

In episode 360 (2012) Steve explained that in theory any unmanaged buffer along a path can cause bufferbloat, but in practice the backlog builds at the pinch point from fast home LAN to slower ISP link, so running CoDel active queue management in the home router captures most of the benefit.

Episode 362 (2012) explained that CoDel starts dropping packets if the delay through a buffer never falls to 5 ms during a 100 ms window; the constants were found empirically and reflect human perception of interactivity across many hops, and because they are time-based they need no change as bandwidth grows.

# Related

* [TCP congestion control](tcp-congestion-control.md)
* [OpenWrt](../entities/openwrt.md)
* [Netalyzr](../entities/netalyzr.md)
* [CoDel](codel.md)

# Mentioned in

* [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
* [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
* [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
* [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
* [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)
* [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
* [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)

# Citations

[1] [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
[2] [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
[3] [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
[4] [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
[5] [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)
[6] [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
[7] [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
