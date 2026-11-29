---
type: Concept
title: "Honeypots"
description: "Decoy systems used to observe attackers."
tags: [threat-intel]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0978.md, ../sources/sn-0328.md, ../sources/sn-0390.md]
---

# Honeypots

# Summary

Microsoft's MSTIC turned the hijackable code.microsoft.com into a simulator of 300+ vulnerabilities that tracked Log4Shell and ProxyLogon exploitation until it was exposed in April 2024.

In 2011 Steve explained that security firms learn about Internet threats by watching their own large networks and unused address space; his own block of 64 never-allocated IPs still received stray traffic, including Code Red and Nimda packets, and an unpatched Windows machine on a raw connection is still found quickly.

In episode 390 (2013) Steve described his quick UPnP honeypot: a machine on 64 otherwise unused IPs with IPv4 and IPv6 unbound from its adapter so it had no protocol stack to attack, running Wireshark promiscuously to log incoming UDP port 1900 probes.

# Related

* [Dangling DNS and subdomain takeover](dangling-dns-subdomain-takeover.md)

# Mentioned in

* [SN 0978 - The rise and fall of code.microsoft.com](../sources/sn-0978.md)
* [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
* [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)

# Citations

[1] [SN 0978 - The rise and fall of code.microsoft.com](../sources/sn-0978.md)
[2] [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
[3] [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
