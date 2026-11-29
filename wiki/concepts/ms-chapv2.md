---
type: Concept
title: "MS-CHAPv2"
description: "Microsoft challenge-handshake authentication protocol used by PPTP VPNs and WPA2 Enterprise, broken in 2012."
aliases: ["MS-CHAP", "CHAP"]
tags: [vpn, authentication, cryptography, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0366.md]
---

# MS-CHAPv2

# Summary

At DEF CON 20 in 2012 Moxie Marlinspike and David Hulton showed that an MS-CHAPv2 handshake reduces to a single 56-bit DES key. Using Pico Computing's FPGA box at 18 billion keys per second, their CloudCracker service cracks any captured handshake in under a day; the recovered MD4 hash decrypts the whole session and future ones, or logs into the VPN or WPA2 Enterprise RADIUS server.

# Related

* [PPTP](pptp.md)
* [Moxie Marlinspike](../entities/moxie-marlinspike.md)

# Mentioned in

* [SN 0366 - Password Cracking Update: The Death of "Clever"](../sources/sn-0366.md)

# Citations

[1] [SN 0366 - Password Cracking Update: The Death of "Clever"](../sources/sn-0366.md)
