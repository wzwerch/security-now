---
type: Entity
title: "Apache HTTP Server"
description: "Widely used open-source web server."
aliases: ["httpd", "Apache"]
entity_type: software
tags: [web-server]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0840.md, ../sources/sn-0345.md, ../sources/sn-0369.md, ../sources/sn-0393.md, ../sources/sn-0395.md, ../sources/sn-0398.md]
---

# Apache HTTP Server

# Summary

Version 2.4.49 introduced an actively exploited path traversal flaw fixed in 2.4.50, leaving over 100,000 servers briefly exposed.

In March 2012 Jeremy Collake reported that many Apache servers, including Apache.org's, left the mod_status /server-status page open, revealing recently requested URLs (after SSL decryption) and visitor IP addresses; Steve urged admins to lock it down.

A September 2012 Apache commit titled "Apache does not tolerate deliberate abuse of open standards" made the server remove the Do Not Track header from Internet Explorer 10 requests, so applications behind Apache would not see it.

In episode 393 (2013) Steve objected that Apache preemptively strips the Do Not Track header so applications running on it cannot see whether it was sent, calling it overstepping and predicting a reversal.

In March 2013 (episode 395) Apache's rule stripping IE10's Do Not Track header was commented out after a Bugzilla thread argued that the server is the wrong layer, that it hid political agenda in open source, and that it ignored users' explicit choices; Jonathan Mayer added the W3C tracking committee's view that IE10 was not non-compliant.

In episode 398 (2013) Steve warned that a malicious module in Apache's request pipeline, on more than 2,000 servers running version 2.2.2 or later, was stealthily injecting malware iframes into tens of thousands of hosted sites; he pointed admins to Unmask Parasites for scripts to verify loaded modules.

# Mentioned in

* [SN 0840 - 0-Day Angst](../sources/sn-0840.md)
* [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
* [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)

# Citations

[1] [SN 0840 - 0-Day Angst](../sources/sn-0840.md)
[2] [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
[3] [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
[4] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
[5] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
[6] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
