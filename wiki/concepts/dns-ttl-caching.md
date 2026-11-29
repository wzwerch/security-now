---
type: Concept
title: "DNS TTL and SOA expiry"
description: "How cached DNS records age and persist."
tags: [dns]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0839.md, ../sources/sn-0341.md]
---

# DNS TTL and SOA expiry

# Summary

Facebook's records have a five-minute TTL but a seven-day SOA expiry, which is why Steve concludes the 2021 outage was a routing collapse rather than only a DNS failure.

In 2012 Steve explained that DNS caching would blunt a root server attack, because records for TLD servers such as .com last many days, and site owners commonly use seven-day lifetimes, shortening them only when they need to move an IP address.

# Related

* [Border Gateway Protocol](bgp.md)
* [Facebook outage of October 2021](../entities/facebook-outage-2021.md)

# Mentioned in

* [SN 0839 - Something Went Wrong](../sources/sn-0839.md)
* [SN 0341 - Can "Anonymous" Take Down the Internet?](../sources/sn-0341.md)

# Citations

[1] [SN 0839 - Something Went Wrong](../sources/sn-0839.md)
[2] [SN 0341 - Can "Anonymous" Take Down the Internet?](../sources/sn-0341.md)
