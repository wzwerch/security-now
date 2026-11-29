---
type: Concept
title: "Bluetooth stack vulnerabilities"
description: "Remotely exploitable flaws in operating system Bluetooth protocol stacks."
tags: [bluetooth, windows, wireless, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0309.md]
---

# Bluetooth stack vulnerabilities

# Summary

In July 2011 (episode 309) Microsoft fixed a remote code execution flaw in the Bluetooth 2.1 stack it had shipped since Vista SP1. Crafted packets could take full control of a machine with no pairing or user notification. Because Windows loads the driver when a Bluetooth USB dongle is plugged in, even machines without Bluetooth were exposed. Steve recommended turning the radio off or using Microsoft's netsh command to disable the driver, and noted that XP was unaffected.

# Related

* [Patch Tuesday](patch-tuesday.md)
* [Bluetooth BIAS attacks](bluetooth-impersonation.md)

# Mentioned in

* [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)

# Citations

[1] [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)
