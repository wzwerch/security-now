---
type: Concept
title: "IPv4 address exhaustion"
description: "Scarcity and rising prices of IPv4 addresses."
tags: [networking, security, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0880.md, ../sources/sn-0881.md, ../sources/sn-0502.md, ../sources/sn-0503.md, ../sources/sn-0511.md, ../sources/sn-0515.md, ../sources/sn-0459.md, ../sources/sn-0460.md, ../sources/sn-0368.md, ../sources/sn-0370.md, ../sources/sn-0371.md, ../sources/sn-0379.md]
---

# IPv4 address exhaustion

# Summary

Prices reached $50 to $60 per address in 2022 while IPv6 stays free and unwanted.

Transfers fragment routing tables; the UK government and Romanian holders sold blocks.

ARIN began its unmet-requests policy in July 2015 with only /23 and /24 blocks left.

LACNIC and Microsoft Azure exhaustion stories.

In 2012 a listener saw BitTorrent peers in Russia with 5.x.x.x addresses; Steve explained that this block, long unallocated and used by Hamachi for its virtual network, had now been allocated, a sign of IPv4 depletion.

In 2012, with RIPE down to its last /8 and handing out about a thousand addresses at a time, John Graham-Cumming petitioned the UK Department for Work and Pensions to release 51.0.0.0/8, about 16.8 million public addresses it used like a private 10-dot network. Steve suggested it could renumber or compact into a few /16s; the department replied that IPv6 is the answer.

A 2012 listener argued that reclaiming the UK's 51.0.0.0/8 would delay IPv4 exhaustion only weeks; Steve replied that /8s are no longer consumed several per month, and predicted holders would keep or sell space while new allocations move to IPv6.

In November 2012 a listener found Hamachi, now owned by LogMeIn, had moved from the newly allocated 5.0.0.0/8 to 25.0.0.0/8, held by the UK Ministry of Defence and not publicly routed; the switch broke some static configurations, and Steve suggested using Hamachi's IPv6 support instead.

# Related

* [IPv6 transition](ipv6.md)
* [Border Gateway Protocol](bgp.md)

# Mentioned in

* [SN 0880 - RetBleed](../sources/sn-0880.md)
* [SN 0881 - The MV720](../sources/sn-0881.md)
* [SN 0502 - The TrueCrypt Audit](../sources/sn-0502.md)
* [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
* [SN 0511 - Listener Feedback #214](../sources/sn-0511.md)
* [SN 0515 - A Crazy News Week!](../sources/sn-0515.md)
* [SN 0459 - Listener Feedback #189](../sources/sn-0459.md)
* [SN 0460 - Authenticated Encryption](../sources/sn-0460.md)
* [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
* [SN 0370 - Mark Russinovich & Other News](../sources/sn-0370.md)
* [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
* [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)

# Citations

[1] [SN 0880 - RetBleed](../sources/sn-0880.md)
[2] [SN 0881 - The MV720](../sources/sn-0881.md)
[3] [SN 0502 - The TrueCrypt Audit](../sources/sn-0502.md)
[4] [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
[5] [SN 0511 - Listener Feedback #214](../sources/sn-0511.md)
[6] [SN 0515 - A Crazy News Week!](../sources/sn-0515.md)
[7] [SN 0459 - Listener Feedback #189](../sources/sn-0459.md)
[8] [SN 0460 - Authenticated Encryption](../sources/sn-0460.md)
[9] [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
[10] [SN 0370 - Mark Russinovich & Other News](../sources/sn-0370.md)
[11] [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
[12] [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
