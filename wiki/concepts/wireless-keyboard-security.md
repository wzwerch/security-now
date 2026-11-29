---
type: Concept
title: "Wireless keyboard security"
description: "How wireless and Bluetooth keyboards protect, or fail to protect, keystrokes over the air."
aliases: ["Bluetooth keyboard security", "keyboard sniffing"]
tags: [bluetooth, wireless, encryption, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0393.md]
---

# Wireless keyboard security

# Summary

In episode 393 (2013) Steve explained that early wireless keyboards XORed every keystroke with the same fixed byte, trivially broken by frequency analysis, but that current Microsoft and Logitech keyboards use proper encryption, and Bluetooth keyboards are secure once paired, since only derivatives of a never-exposed shared key are used. The only exposure is a man-in-the-middle at pairing time within about 10 meters, so pair somewhere empty and turn off discoverability.

# Related

* [Bluetooth BIAS attacks](bluetooth-impersonation.md)

# Mentioned in

* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)

# Citations

[1] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
