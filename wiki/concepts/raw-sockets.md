---
type: Concept
title: "Raw sockets"
description: "Operating-system interface that lets programs build arbitrary network packets, including spoofed ones."
aliases: ["Raw socket API"]
tags: [networking, windows, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0323.md]
---

# Raw sockets

# Summary

In 2011 Steve recalled his campaign against raw sockets in Windows XP: the API lets applications forge arbitrary packets such as spoofed SYNs, which was acceptable in Windows 2000 for servers but dangerous once XP brought it to infection-prone consumers. Microsoft eventually removed the full raw socket API in XP Service Pack 2, which Steve took as vindication.

# Related

* [SYN flood](syn-flood.md)
* [Microsoft](../entities/microsoft.md)

# Mentioned in

* [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)

# Citations

[1] [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
