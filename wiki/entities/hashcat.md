---
type: Entity
title: "Hashcat"
description: "GPU-accelerated password hash cracker."
entity_type: software
tags: [cracking, wifi]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0675.md, ../sources/sn-0366.md, ../sources/sn-0381.md]
---

# Hashcat

# Summary

Its author discovered the PMKID attack on WPA2 while studying WPA3, enabling offline cracking of a WiFi password from a single frame.

In 2012 Steve described Hashcat as a free, professional, multi-GPU cracker (up to 16 GPUs, Linux and Windows, more than 20 algorithms including MD5, SHA-1, NTLM and OS X hashes) that makes GPU cracking turnkey; a 12,000-dollar rig of eight AMD Radeon HD7970 cards running it exhausts the entire eight-character keyspace in 12 hours.

In episode 381 (2012) Steve reported that Hashcat developer Jens Steube showed at Passwords^12 an optimization for brute-forcing SHA-1 that precomputes work shared by closely related inputs, cutting cracking time by 21 percent.

# Related

* [WPA2 PMKID attack](../concepts/wpa2-pmkid-attack.md)
* [Wi-Fi Alliance](wi-fi-alliance.md)

# Mentioned in

* [SN 675 - New WiFi Password Attack](../sources/sn-0675.md)
* [SN 0366 - Password Cracking Update: The Death of "Clever"](../sources/sn-0366.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)

# Citations

[1] [SN 675 - New WiFi Password Attack](../sources/sn-0675.md)
[2] [SN 0366 - Password Cracking Update: The Death of "Clever"](../sources/sn-0366.md)
[3] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
