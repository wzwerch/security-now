---
type: Concept
title: "TCP congestion control"
description: "TCP's slow start and congestion window mechanisms that probe for available bandwidth and back off on packet loss."
aliases: ["TCP slow start", "Congestion window"]
tags: [networking, tcp, how-the-internet-works, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0325.md, ../sources/sn-0343.md, ../sources/sn-0345.md]
---

# TCP congestion control

# Summary

In November 2011 Steve explained TCP slow start: a sender may start with about two unacknowledged packets and adds one to its congestion window for each acknowledgment, until a weak link drops packets; missing ACKs make it cut back sharply, typically by half, and climb again. Packet loss is thus the signal that a path is saturated, and strategies named Tahoe, Reno and others refine this, which Steve said sets up a later discussion of SPDY.

In 2012 Steve explained that TCP starts every connection cautiously and ramps up its sending rate until it finds congestion, which is efficient for long transfers but wasteful for the dozens of short-lived connections a modern web page opens; this cost is what SPDY's single multiplexed connection was designed to avoid.

In the 2012 bufferbloat episode Steve recalled that TCP keeps creeping its rate up until acknowledgments stop arriving, then backs off by a percentage; this only works if packet loss is reported quickly, which oversized buffers prevent.

# Related

* [TCP](tcp.md)
* [HTTP/2](http2-protocol.md)
* [QUIC and HTTP/3](quic-and-http3.md)
* [Bufferbloat](bufferbloat.md)

# Mentioned in

* [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
* [SN 0343 - HTTP & SPDY](../sources/sn-0343.md)
* [SN 0345 - Buffer Bloat](../sources/sn-0345.md)

# Citations

[1] [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
[2] [SN 0343 - HTTP & SPDY](../sources/sn-0343.md)
[3] [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
