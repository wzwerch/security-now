---
type: Concept
title: "TCP reset injection"
description: "Forging reset packets to kill connections."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0504.md, ../sources/sn-0355.md]
---

# TCP reset injection

# Summary

The Great Firewall sniffs and sends reset packets with correct sequence numbers to both endpoints.

In the 2012 Michigan TCP hijacking research, once the attacker inferred the sequence window it sent a valid reset to the legitimate server, which then dropped the connection and ignored the phone's acknowledgments, leaving the attacker to feed data to the unsuspecting app.

# Related

* [Great Firewall of China](../entities/great-firewall.md)

# Mentioned in

* [SN 0504 - Great Firewalls & Cannons](../sources/sn-0504.md)
* [SN 0355 - Poking Holes in TCP](../sources/sn-0355.md)

# Citations

[1] [SN 0504 - Great Firewalls & Cannons](../sources/sn-0504.md)
[2] [SN 0355 - Poking Holes in TCP](../sources/sn-0355.md)
