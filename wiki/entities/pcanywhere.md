---
type: Entity
title: "pcAnywhere"
description: "Symantec's remote-control software whose source code was stolen around 2006 and disclosed in 2012."
aliases: ["Symantec pcAnywhere"]
entity_type: software
tags: [remote-access, breaches, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0338.md, ../sources/sn-0340.md]
---

# pcAnywhere

# Summary

In early 2012 Symantec acknowledged that hackers had stolen source code for Norton products and pcAnywhere from its servers six years earlier, and, reversing earlier statements, said pcAnywhere users faced increased risk, including unauthorized login, and should disable it unless absolutely necessary; Steve said an open listening remote-access port had always given him goose bumps.

In February 2012 Symantec disclosed that the pcAnywhere server copied the username from authentication requests on port 5631 into a fixed 264-byte buffer without checking its length, allowing remote code execution with system privileges. Steve called it security programming 101 and urged users to update and to move pcAnywhere off its default port because attackers scan for 5631.

# Related

* [Symantec / Norton](symantec.md)
* [Buffer overflow](../concepts/buffer-overflow.md)

# Mentioned in

* [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)

# Citations

[1] [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
[2] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
