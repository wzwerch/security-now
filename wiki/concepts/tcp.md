---
type: Concept
title: "TCP"
description: "Transmission Control Protocol, the Internet's connection-oriented transport protocol built on sequence numbers and a three-way handshake."
aliases: ["Transmission Control Protocol", "TCP three-way handshake"]
tags: [networking, internet, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0317.md, ../sources/sn-0318.md, ../sources/sn-0323.md, ../sources/sn-0325.md]
---

# TCP

# Summary

TCP Part 1 (episode 317, September 2011) explained how TCP builds a reliable, ordered, full-duplex virtual connection on top of IP's best-effort delivery. A connection exists only because both ends agree it does and is identified by source and destination IP and port (96 bits). Every byte is numbered with a 32-bit sequence number, and the receiver acknowledges the highest in-order byte, so the sender buffers data and retransmits anything not acknowledged in time. The SYN, SYN-ACK, ACK three-way handshake exchanges each side's starting sequence number and proves both directions work. Starting numbers aren't zero so stray packets from an earlier connection can't be mistaken for new data.

In episode 318 (September 2011) Steve explained to an Indian listener, whose IP had been traced by police, that email travels over TCP. TCP's three-way handshake prevents source-IP spoofing, so harassing mail couldn't simply have been forged from his address without a proxy running on his router. With a dynamic IP, the first question is who held the address at the time.

Episode 323 (October 2011) covered attacks that follow from TCP's design rather than from bugs. A connection is identified by source and destination IP and port, and each side starts numbering from a random 32-bit initial sequence number so stray packets from old connections are rejected; where routers and old UNIX stacks chose those numbers predictably, attackers could probe them and splice forged packets into existing connections.

Episode 325 explained the TCP receive window: every ACK acknowledges the highest in-order byte received and carries a 16-bit field giving the receiver's free buffer space, letting senders keep data in flight rather than waiting on each round trip. A receiver advertising a zero window stops the sender, which then sends window probes; defenders can use this to stall worm connections and tie up their resources.

# Related

* [Internet Protocol (IP)](internet-protocol.md)
* [UDP](udp.md)
* [SYN flood](syn-flood.md)
* [SYN cookies](syn-cookies.md)
* [Border Gateway Protocol](bgp.md)

# Mentioned in

* [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
* [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
* [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
* [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)

# Citations

[1] [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
[2] [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
[3] [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
[4] [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
