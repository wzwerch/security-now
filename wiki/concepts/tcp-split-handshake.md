---
type: Concept
title: "TCP split handshake"
description: "A reversed TCP handshake by a malicious server that can confuse intrusion detection systems."
aliases: ["split handshake"]
tags: [tcp, networking, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0300.md]
---

# TCP split handshake

# Summary

In episode 300 (May 2011) Steve answered how a TCP split handshake works. The server answers a client's SYN with a SYN of its own instead of a SYN-ACK, which reverses the handshake and can confuse intrusion detection. Only a malicious server the victim connects to can do this.

# Related

* [Man-in-the-middle attack](man-in-the-middle-attack.md)

# Mentioned in

* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)

# Citations

[1] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
