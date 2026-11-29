---
type: Concept
title: "What a VPN protects"
description: "VPNs secure the local segment, not global anonymity."
tags: [security-now, vpn]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0428.md, ../sources/sn-0439.md, ../sources/sn-0330.md, ../sources/sn-0381.md]
---

# What a VPN protects

# Summary

Verify with packet capture; exit traffic still identifies the provider.

In December 2011 a listener's Roku order, placed over a VPN from an open WiFi cafe, was cancelled as fraud because his IP address geolocated far from his billing address, and Roku refused to let him reorder. Steve welcomed IP-location fraud checks but noted a VPN makes users appear at the far end of the tunnel; a listener also noted that MPLS VPN tunnels hide router hops from traceroute.

In episode 381 (2012) Steve explained that a VPN only encrypts traffic between the user and the VPN server and offers little anonymity, because the server's incoming and outgoing traffic can be correlated; it also does nothing against tracking. VPN operators face the same risk as Tor exit nodes, and free VPNs are mostly limited trials.

# Mentioned in

* [SN 0428 - Listener Feedback #177](../sources/sn-0428.md)
* [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
* [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)

# Citations

[1] [SN 0428 - Listener Feedback #177](../sources/sn-0428.md)
[2] [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
[3] [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
[4] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
