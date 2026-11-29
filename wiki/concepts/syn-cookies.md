---
type: Concept
title: "SYN cookies"
description: "Stateless TCP handshake technique that encodes connection state in the server's sequence number to survive SYN floods."
aliases: ["SYN cookie", "GENESIS"]
tags: [ddos, tcp, cryptography, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0323.md]
---

# SYN cookies

# Summary

In 2011 Steve described SYN cookies: the server cryptographically encodes the client's IP, port and sequence number into its own initial sequence number in the SYN/ACK and stores nothing, then validates the final ACK by redoing the computation. Daniel Bernstein invented the technique, and Steve independently built his own version, GENESIS, when GRC was under constant attack; Windows switches into a similar mode when its connection queue grows, and Linux offered it as an option.

# Related

* [Daniel J. Bernstein](../entities/daniel-bernstein.md)
* [SYN flood](syn-flood.md)

# Mentioned in

* [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)

# Citations

[1] [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
