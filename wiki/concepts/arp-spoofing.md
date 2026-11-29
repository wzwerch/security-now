---
type: Concept
title: "ARP spoofing"
description: "Answering ARP broadcasts to become a man in the middle on a local Ethernet."
tags: [lan]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0545.md, ../sources/sn-0555.md, ../sources/sn-0328.md]
---

# ARP spoofing

# Summary

Because ARP is unauthenticated and not routed, devices on the same segment can impersonate a gateway; this is why isolating IoT behind separate routers works.

In November 2011 a listener's Norton AV for Mac reported ARP cache poisoning from his own smartphone; Steve explained ARP's IP-to-MAC binding and said it was almost certainly a false positive, since DHCP keeps reassigning addresses and a monitor's own table easily drifts out of sync, which is why he dislikes such alerts.

# Related

* [Man-in-the-middle attack](man-in-the-middle-attack.md)
* [IoT network isolation](iot-network-isolation.md)

# Mentioned in

* [SN 0545 - Three Dumb Routers](../sources/sn-0545.md)
* [SN 0555 - WhatsApp](../sources/sn-0555.md)
* [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)

# Citations

[1] [SN 0545 - Three Dumb Routers](../sources/sn-0545.md)
[2] [SN 0555 - WhatsApp](../sources/sn-0555.md)
[3] [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
