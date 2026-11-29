---
type: Concept
title: "Data diode"
description: "Hardware-enforced one-way network link for exporting data from protected networks."
aliases: ["Unidirectional gateway", "DualDiode"]
tags: [industrial-control-systems, network-security, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0379.md, ../sources/sn-0380.md, ../sources/sn-0381.md, ../sources/sn-0383.md]
---

# Data diode

# Summary

In 2012 a listener from Owl Computing Technologies described its DualDiode, used at more than half of US nuclear facilities: one fiber card can only transmit and the other only receive, with a protocol break that strips TCP/UDP headers and maps channels to destinations, so monitoring data can leave a protected network with no possible return path. Steve noted it requires a protocol needing no acknowledgment.

Episode 380 (2012) described a listener's company's DualDiode: two machines joined only by a fiber optic link where the protected side has only an emitter and the outside only a receiver, so data can flow out for monitoring but the hardware makes any reverse control path impossible.

In episode 381 (2012) a listener asked whether cutting one pair of an Ethernet cable could make a cheap one-way link. Steve explained that 10/100 Ethernet uses one pair per direction, but ARP, ICMP and other layers under UDP are bidirectional, so it would take tricks such as a hardwired ARP table; Owl Computing Technologies instead terminates the protocols at each end of a fiber that has only a transmitter on one side.

In episode 383 (2012) a listener recommended the Throwing Star LAN Tap from Great Scott Gadgets, a 15-dollar kit or 40 dollars assembled, which passes traffic through and provides two receive-only taps, so a privileged sniffer such as Wireshark cannot be used to interfere with the monitored network even if a malformed packet compromises it.

# Related

* [Air-gap covert channel](air-gap-covert-channel.md)
* [SCADA](scada.md)
* [Owl Computing Technologies](../entities/owl-computing-technologies.md)

# Mentioned in

* [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
* [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)

# Citations

[1] [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
[2] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
[3] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
[4] [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
