---
type: Concept
title: "Triple DES"
description: "Block cipher that applies DES three times with different keys to extend its 56-bit key strength."
aliases: ["3DES", "DES"]
tags: [cryptography, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0328.md]
---

# Triple DES

# Summary

In November 2011 Steve explained triple-DES: because DES's 56-bit key was too short, DES is run three times with three different 56-bit portions of a longer key, much as AES relies on many rounds. A European smart card using triple-DES was broken through a power-consumption side channel, which Steve compared to a safecracker listening to the tumblers fall.

# Related

* [Side-channel attack](side-channel-attack.md)

# Mentioned in

* [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)

# Citations

[1] [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
