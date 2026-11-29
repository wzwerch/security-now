---
type: Concept
title: "DNS cache poisoning"
description: "Injecting forged DNS replies by guessing the port and transaction ID."
aliases: ["Kaminsky attack"]
tags: [security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1049.md, ../sources/sn-1050.md, ../sources/sn-0870.md, ../sources/sn-0337.md]
---

# DNS cache poisoning

# Summary

BIND/Unbound CVEs in 2025 revived Kaminsky-era concerns due to a weak PRNG.

uClibc's sequential transaction IDs revive the 2008 Kaminsky problem for IoT devices.

In January 2012 Anonymous claimed credit for changing CBS.com's main DNS record from 92.122.127.27 to 198.99.118.36 and .37 for about 20 minutes; Steve explained that long caching times could keep the bad record alive for days at ISPs, that the attackers only served a blank page rather than a fake login, and that DNSSEC-signed records would have made the spoof impossible.

# Related

* [GRC DNS Benchmark](../entities/dns-benchmark.md)
* [uClibc](../entities/uclibc.md)

# Mentioned in

* [SN 1049 - DNS Cache Poisoning Returns](../sources/sn-1049.md)
* [SN 1050 - Here Come the AI Browsers](../sources/sn-1050.md)
* [SN 0870 - THAT "PASSKEYS" THING](../sources/sn-0870.md)
* [SN 0337 - WPS: A Troubled Protocol](../sources/sn-0337.md)

# Citations

[1] [SN 1049 - DNS Cache Poisoning Returns](../sources/sn-1049.md)
[2] [SN 1050 - Here Come the AI Browsers](../sources/sn-1050.md)
[3] [SN 0870 - THAT "PASSKEYS" THING](../sources/sn-0870.md)
[4] [SN 0337 - WPS: A Troubled Protocol](../sources/sn-0337.md)
