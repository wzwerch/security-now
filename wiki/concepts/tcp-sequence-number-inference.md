---
type: Concept
title: "TCP sequence number inference attack"
description: "Off-path TCP hijacking that infers sequence numbers through firewall behavior and side channels."
aliases: ["off-path TCP hijacking"]
tags: [tcp, networking, android, side-channel, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0355.md]
---

# TCP sequence number inference attack

# Summary

Episode 355 (May 2012) explained University of Michigan research on off-path TCP hijacking: stateful middlebox firewalls in about a third of 147 cellular networks drop out-of-window packets, and an unprivileged Android app can read the system-wide PAWSEstab counter to tell a remote server which probes got through, letting it binary search the 32-bit sequence number, reset the real server's side with a valid RST and inject redirects or JavaScript. Steve traced the weakness to TCP's design, recalled earlier attacks on predictable initial sequence numbers and the randomization that followed, and said HTTPS is the only real defense.

# Related

* [Side-channel attack](side-channel-attack.md)
* [TCP reset injection](tcp-reset-injection.md)
* [TCP congestion control](tcp-congestion-control.md)

# Mentioned in

* [SN 0355 - Poking Holes in TCP](../sources/sn-0355.md)

# Citations

[1] [SN 0355 - Poking Holes in TCP](../sources/sn-0355.md)
