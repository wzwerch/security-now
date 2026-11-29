---
type: Concept
title: "DNS-level blocking"
description: "Blocking content by refusing to resolve domains."
tags: [dns]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0913.md, ../sources/sn-0914.md, ../sources/sn-0325.md, ../sources/sn-0326.md, ../sources/sn-0338.md]
---

# DNS-level blocking

# Summary

Discussed for a hypothetical TikTok ban and in the Quad9 case, where Quad9 argues malware filtering is opt-in protection while content blocking is censorship.

In late 2011 a UK High Court judge ordered BT to block the piracy site Newzbin2 at its own expense after a suit by U.S. movie studios, and a U.S. House bill proposed court orders making ISPs stop resolving DNS for infringing sites, search engines remove them, and letting the attorney general block distribution of workarounds. Steve noted DNS blocking is trivially bypassed with other DNS servers and quoted a SANS editor: "The Internet routes around censorship."

In November 2011 BT complied with the Newzbin2 court order simply by adding the site to its Cleanfeed blocklist, built to block child abuse sites, which Newzbin said nearly all its users already bypassed; the UK music trade group BPI then demanded that BT also block the Pirate Bay.

In February 2012 Steve agreed with a listener that publishing a site's IP address (GRC is 4.79.142.203) bypasses DNS blocking, though DNS also provides round-robin load balancing and failover; he believed the DNSSEC argument had killed legislated DNS spoofing and expected search engines to be the next pressure point.

# Related

* [Quad9](../entities/quad9.md)
* [TikTok](../entities/tiktok.md)

# Mentioned in

* [SN 0913 - A Fowl Incident](../sources/sn-0913.md)
* [SN 0914 - Sony Sues Quad9](../sources/sn-0914.md)
* [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
* [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
* [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)

# Citations

[1] [SN 0913 - A Fowl Incident](../sources/sn-0913.md)
[2] [SN 0914 - Sony Sues Quad9](../sources/sn-0914.md)
[3] [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
[4] [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
[5] [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
