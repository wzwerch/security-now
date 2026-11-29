---
type: Concept
title: "IPv6 transition"
description: "Slow migration to 128-bit Internet addresses."
aliases: ["IPv6"]
tags: [networking, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0998.md, ../sources/sn-0513.md, ../sources/sn-0539.md, ../sources/sn-0541.md, ../sources/sn-0304.md, ../sources/sn-0305.md, ../sources/sn-0320.md, ../sources/sn-0326.md, ../sources/sn-0358.md, ../sources/sn-0382.md, ../sources/sn-0396.md]
---

# IPv6 transition

# Summary

Only about a third of users reach IPv6-only services; US adoption flat since 2019; NAT and SNI let IPv4 scale.

Steve expects NAT-like filtering to persist even with IPv6.

Adoption reached about 10 percent by 2016; Steve expects stateful firewalls to replace NAT's accidental protection.

Episode 304 was recorded on World IPv6 Day, June 8, 2011, when Google, Facebook, Yahoo and others enabled IPv6 as a dry run. Steve explained that operating systems had supported IPv6 for years, but every router along a path must understand it, so tunneling and translation would be needed for a long time. He expected home routers to keep IPv4 and DHCP on the LAN side, and said GRC had needed a conference call with Level 3 to get IPv6.

Episode 305 (June 2011) reviewed World IPv6 Day. M-dot mobile sites that were IPv4-only broke redirects for IPv6 users, filters blocking ICMPv6 messages broke path MTU discovery, and much IPv6 traffic was tunneled over IPv4. Facebook saw about a million users (0.03 percent) arrive over IPv6, and Xbox.com kept its IPv6 DNS records afterwards.

Episode 320 explained why IPv6 follows IPv4: version 5 had been assigned in the 1970s to an experimental connection-oriented streaming protocol that IBM, NeXT, Apple and Sun toyed with but that never left the lab, so the number was consumed.

In 2011 Steve noted that IPv6 kept the 8-bit TTL, renamed the hop limit, because real Internet paths are only about 7 to 12 hops long, far from the 255-router diameter limit.

In June 2012 the FBI worried that IPv6's 128-bit address space would let ISPs go roughly 15 years between allocation requests, removing the justification process that kept whois records current, and floated legislation to compel record-keeping; Steve noted he was being offered a block equal to the whole 32-bit IPv4 space, while Leo argued the FBI simply wanted to avoid subpoenas.

In December 2012 (episode 382) the BBC reported that 6UK, a body set up to help UK ISPs and firms move to IPv6, had shut down in protest at government indifference; its director noted that no UK government website sat on an IPv6 address, unlike the US government's IPv6 mandate.

Episode 396 (2013) noted the Carna census author's point that scanning the whole Internet is only possible on IPv4's 4.3 billion addresses, and that 128-bit IPv6 space changes everything, though the vulnerable appliances won't move to IPv6.

# Related

* [NAT](network-address-translation.md)
* [Server Name Indication](server-name-indication.md)
* [APNIC](../entities/apnic.md)
* [IPv4 address exhaustion](ipv4-address-exhaustion.md)

# Mentioned in

* [SN 0998 - The Endless Journey to IPv6](../sources/sn-0998.md)
* [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
* [SN 0539 - Listener Feedback #226](../sources/sn-0539.md)
* [SN 0541 - New Year's News](../sources/sn-0541.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0305 - Ghostery](../sources/sn-0305.md)
* [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
* [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
* [SN 0358 - Listener Feedback #146](../sources/sn-0358.md)
* [SN 0382 - QR Codes](../sources/sn-0382.md)
* [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)

# Citations

[1] [SN 0998 - The Endless Journey to IPv6](../sources/sn-0998.md)
[2] [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
[3] [SN 0539 - Listener Feedback #226](../sources/sn-0539.md)
[4] [SN 0541 - New Year's News](../sources/sn-0541.md)
[5] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[6] [SN 0305 - Ghostery](../sources/sn-0305.md)
[7] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
[8] [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
[9] [SN 0358 - Listener Feedback #146](../sources/sn-0358.md)
[10] [SN 0382 - QR Codes](../sources/sn-0382.md)
[11] [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
