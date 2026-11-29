---
type: Entity
title: "BIND"
description: "The reference DNS server software."
entity_type: software
tags: [dns]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0519.md, ../sources/sn-0361.md]
---

# BIND

# Summary

In August 2015 a flaw in transaction-key record handling let remote attackers crash exposed BIND servers. Steve cites it as a legacy 'kitchen sink' codebase like OpenSSL that is giving way to leaner rewrites.

Episode 361 (2012) called BIND the gold standard that the big DNS servers run, noting Paul Vixie led it from 4.9 to 8.2, was primary architect of the BIND 8 rewrite and hired many of the people behind BIND 9 and BIND 10.

# Related

* [OpenSSL](openssl.md)
* [s2n](s2n.md)

# Mentioned in

* [SN 0519 - The Win10 Privacy Tradeoff](../sources/sn-0519.md)
* [SN 0361 - Paul Vixie & DNS Changer](../sources/sn-0361.md)

# Citations

[1] [SN 0519 - The Win10 Privacy Tradeoff](../sources/sn-0519.md)
[2] [SN 0361 - Paul Vixie & DNS Changer](../sources/sn-0361.md)
