---
type: Entity
title: "Comcast"
description: "US ISP that became a default Firefox DoH resolver partner in 2020."
entity_type: organization
tags: [dns, isp]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0739.md, ../sources/sn-0740.md, ../sources/sn-0773.md, ../sources/sn-0442.md, ../sources/sn-0444.md, ../sources/sn-0472.md, ../sources/sn-0473.md, ../sources/sn-0398.md, ../sources/sn-0399.md]
---

# Comcast

# Summary

Circulated a lobbying deck against browser DNS-over-HTTPS that Mozilla and Steve rebutted.

Mozilla's Trusted Recursive Resolver program added Comcast, which Steve criticised given the ISP's history of ad injection and lobbying against DoH, though Comcast promised not to track or sell DNS data.

Criticized for enabling public Xfinity hotspots on customer routers without opt-in, and for Netflix throttling and peering disputes.

Injected JavaScript notices into pages on its XFINITY hotspots and was accused of telling customers not to use Tor.

In April 2013 (episode 398) Comcast was found using deep packet inspection to inject JavaScript into the web pages customers received, to warn them at 90 percent of their monthly data allowance. Steve said the code was badly written, using global variables without closures that could collide with sites' scripts, reusing others' code apparently against their licenses, and polling Comcast every five seconds from every open page; an interstitial notice page would be the right way, and HTTPS everywhere prevents such tampering.

In episode 399 (2013) Steve reviewed Comcast's published port blocks: SMTP 25, DHCP 68, NetBIOS 135-139, SNMP, 445, RIP and the SOCKS proxy port 1080, but not UPnP's 1900, which he wished they blocked.

# Related

* [DNS over HTTPS](../concepts/dns-over-https.md)
* [Mozilla / Firefox](mozilla.md)
* [Netflix](netflix.md)

# Mentioned in

* [SN 0739 - BlueKeep and DoH](../sources/sn-0739.md)
* [SN 0740 - Credential Delegation](../sources/sn-0740.md)
* [SN 0773 - Ripple20 Too](../sources/sn-0773.md)
* [SN 0442 - Listener Feedback #183](../sources/sn-0442.md)
* [SN 0444 - Goto: Fail](../sources/sn-0444.md)
* [SN 0472 - Listener Feedback #196](../sources/sn-0472.md)
* [SN 0473 - Google vs. SHA-1](../sources/sn-0473.md)
* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
* [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)

# Citations

[1] [SN 0739 - BlueKeep and DoH](../sources/sn-0739.md)
[2] [SN 0740 - Credential Delegation](../sources/sn-0740.md)
[3] [SN 0773 - Ripple20 Too](../sources/sn-0773.md)
[4] [SN 0442 - Listener Feedback #183](../sources/sn-0442.md)
[5] [SN 0444 - Goto: Fail](../sources/sn-0444.md)
[6] [SN 0472 - Listener Feedback #196](../sources/sn-0472.md)
[7] [SN 0473 - Google vs. SHA-1](../sources/sn-0473.md)
[8] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
[9] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
