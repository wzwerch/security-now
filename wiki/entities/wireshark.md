---
type: Entity
title: "Wireshark"
description: "Packet capture and protocol analysis tool."
aliases: ["Ethereal"]
entity_type: software
tags: [networking, tools]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0704.md, ../sources/sn-0383.md]
---

# Wireshark

# Summary

Wireshark 3.0 replaced the WinPcap driver with Npcap, added localhost loopback capture and Wi-Fi capture without special hardware, and can decrypt TLS given a server key. Steve used it while building ShieldsUP! and his DNS spoofability test.

Episode 383 (2012) noted that sniffers like Wireshark run as privileged processes and can have buffer overflows, so a malformed packet could compromise the monitoring machine, one reason to use a receive-only LAN tap.

# Related

* [Gibson Research Corporation](grc.md)

# Mentioned in

* [SN 0704 - Careers in Bug Hunting](../sources/sn-0704.md)
* [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)

# Citations

[1] [SN 0704 - Careers in Bug Hunting](../sources/sn-0704.md)
[2] [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
