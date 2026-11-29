---
type: Concept
title: "HTML5 web storage abuse"
description: "Abuse of browser localStorage quotas, such as filling a disk through many subdomains."
aliases: ["localStorage", "web storage", "disk-filling attack"]
tags: [browsers, html5, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0394.md]
---

# HTML5 web storage abuse

# Summary

In episode 394 (March 2013) Steve reported that HTML5 web storage allows 2.5 to 10 MB per domain (Chrome 2, Firefox 5, IE 10), and that the W3C spec warns browsers to prevent sites multiplying their quota across subdomains. Only Firefox did; a developer's proof of concept filled free disk space on Chrome 25, Safari 6, Opera 12 and IE 10 at about 1 GB every 16 seconds. Steve noted that legitimate sites like GitHub use per-user subdomains, so a fix is hard, and doubted large site-controlled local storage was ever a good idea.

# Related

* [Firefox](../entities/firefox.md)

# Mentioned in

* [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)

# Citations

[1] [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
