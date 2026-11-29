---
type: Concept
title: "WPAD and proxy auto-config"
description: "Legacy Windows discovery of PAC JavaScript."
tags: [security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0642.md, ../sources/sn-0356.md]
---

# WPAD and proxy auto-config

# Summary

Project Zero chained JScript flaws via spoofed WPAD answers.

In 2012 the Flame malware abused Web Proxy Auto-Discovery: an infected machine answered other LAN machines' WPAD queries, became their proxy, and used that man-in-the-middle position to serve itself as a signed Windows Update. Steve had first criticized WPAD on the show in October 2006, when it slowed Internet Explorer's startup.

# Related

* [Man-in-the-middle attack](man-in-the-middle-attack.md)

# Mentioned in

* [SN 642 - BGP](../sources/sn-0642.md)
* [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)

# Citations

[1] [SN 642 - BGP](../sources/sn-0642.md)
[2] [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
