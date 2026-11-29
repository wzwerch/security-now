---
type: Entity
title: "CCleaner"
description: "Windows cleanup utility whose 5.33 installer was backdoored in 2017."
entity_type: software
tags: [security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0629.md, ../sources/sn-0630.md, ../sources/sn-0395.md]
---

# CCleaner

# Summary

CCleaner, published by Piriform, was distributed with the Floxif backdoor in version 5.33 for about a month, reaching about 2.2 million downloads. A command server delivered a second-stage payload to machines in about 20 targeted company domains, indicating a targeted supply-chain operation.

In episode 395 (2013) Steve recommended Piriform's freeware CCleaner, which found 775 MB of accumulated junk (430 MB from Chrome) and 1,126 orphaned registry keys on his machine, manages startup items and scheduled tasks, wipes free space and preserves login cookies, with no bundled junk; Leo cautioned that registry cleaning can harm a system.

# Related

* [Supply chain attack](../concepts/supply-chain-attack.md)

# Mentioned in

* [SN 629 - Apple Bakes Cookies](../sources/sn-0629.md)
* [SN 630 - The Great DOM Fuzz-Off](../sources/sn-0630.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)

# Citations

[1] [SN 629 - Apple Bakes Cookies](../sources/sn-0629.md)
[2] [SN 630 - The Great DOM Fuzz-Off](../sources/sn-0630.md)
[3] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
