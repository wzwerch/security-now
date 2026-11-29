---
type: Synthesis
title: "WPS PIN brute-force flaw (2011-2012)"
description: "Timeline of the WiFi Protected Setup PIN weakness, the Reaver tool and vendor responses."
tags: [wifi, routers, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0333.md, ../sources/sn-0335.md, ../sources/sn-0336.md, ../sources/sn-0337.md, ../sources/sn-0338.md]
---

# WPS PIN brute-force flaw (2011-2012)

# Overview

Timeline of the WiFi Protected Setup PIN weakness, the Reaver tool and vendor responses.

# Timeline

* **#333 (2011-12-29)** — Steve urgently tells listeners to disable WiFi Protected Setup after a researcher shows its PIN can be brute-forced in hours. ([source](../sources/sn-0333.md))
* **#335 (2012-01-10)** — Steve walks through the WPS specification, the split-PIN confirmation flaw, Reaver and the routers that cannot really disable WPS. ([source](../sources/sn-0335.md))
* **#336 (2012-01-19)** — New WPS scanning tools appear, Verizon FiOS and AT&T U-verse move to disable WPS, and Apple's AirPort is shown to implement it safely. ([source](../sources/sn-0336.md))
* **#337 (2012-01-26)** — Steve explains the WPS commitment protocol and why static PINs let a captured pairing be cracked offline, making WPS unfixable. (Passive-cracking claim corrected in episode 338.) ([source](../sources/sn-0337.md))
* **#338 (2012-02-02)** — Steve corrects that a Diffie-Hellman exchange protects WPS pairings from passive cracking, while default PINs like 12345670 and Cisco's March fix date emerge. ([source](../sources/sn-0338.md))

# Related

* [WPS vulnerability](../concepts/wps-vulnerability.md)

# Citations

[1] [SN 0333 - Holiday Science Fiction Special Edition](../sources/sn-0333.md)
[2] [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
[3] [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)
[4] [SN 0337 - WPS: A Troubled Protocol](../sources/sn-0337.md)
[5] [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
