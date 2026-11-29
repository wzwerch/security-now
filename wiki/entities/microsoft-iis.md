---
type: Entity
title: "Microsoft IIS"
description: "Windows web server with a kernel http.sys component."
aliases: ["IIS"]
entity_type: software
tags: [security-now, web-server]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0504.md, ../sources/sn-0391.md]
---

# Microsoft IIS

# Summary

A range-header integer overflow in the kernel HTTP driver could crash IIS servers; Steve was unaffected because he disabled kernel caching.

In episode 391 (2013) Steve suspected an undiscovered date bug in IIS 5 on Windows 2000, which he had run for 13 years, after it began crashing; he moved GRC to IIS 7 on Windows Server 2008 and liked loading only the modules he needed.

# Related

* [Integer overflow](../concepts/integer-overflow.md)

# Mentioned in

* [SN 0504 - Great Firewalls & Cannons](../sources/sn-0504.md)
* [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)

# Citations

[1] [SN 0504 - Great Firewalls & Cannons](../sources/sn-0504.md)
[2] [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
