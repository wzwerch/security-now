---
type: Concept
title: "DNSCrypt"
description: "Early encrypted-DNS protocol using Curve25519, never an IETF standard."
tags: [dns]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0722.md, ../sources/sn-0723.md, ../sources/sn-0605.md, ../sources/sn-0607.md, ../sources/sn-0611.md, ../sources/sn-0330.md, ../sources/sn-0345.md, ../sources/sn-0352.md, ../sources/sn-0375.md]
---

# DNSCrypt

# Summary

Pioneered by OpenDNS, it is lightweight but outpaced by standardized DoH and DoT; DNSCrypt-Proxy supports both.

Steve recommends it for hiding lookups from ISPs and protecting DNS integrity.

In December 2011 OpenDNS released a Mac-only beta of DNSCrypt, which encrypts DNS queries and replies between a client on the Mac and OpenDNS's servers; Steve explained that this gives privacy against sniffing on open WiFi, which DNSSEC does not provide since it only authenticates records. The beta had to be re-enabled after every reboot, and Steve questioned its claimed man-in-the-middle protection.

Episode 345 (2012) highlighted OpenDNS's encrypted DNS and a newly documented Windows client for it, explaining that standard DNS offers no encryption at all, so lookups leak which domains a user visits.

In May 2012 OpenDNS released DNSCrypt officially for Windows after a Mac-first launch; Steve explained that DNS is the privacy leak left when all traffic is over SSL, since every domain a page pulls from is otherwise looked up in the clear.

A listener noted in 2012 that OpenDNS's DNSCrypt uses elliptic curve crypto (Curve25519) rather than SSL; Steve explained that ECC lets a single encrypted UDP query and reply provide authentication and privacy without TCP and TLS handshake overhead.

# Related

* [DNS over HTTPS](dns-over-https.md)
* [DNS over TLS](dns-over-tls.md)
* [Server Name Indication](server-name-indication.md)
* [ISP traffic monitoring](isp-traffic-monitoring.md)

# Mentioned in

* [SN 0722 - Gem Hack & Ghost Protocol](../sources/sn-0722.md)
* [SN 0723 - Encrypting DNS](../sources/sn-0723.md)
* [SN 605 - Google vs. Symantec](../sources/sn-0605.md)
* [SN 607 - Proactive Privacy, Really!](../sources/sn-0607.md)
* [SN 611 - Go FCC Yourself](../sources/sn-0611.md)
* [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
* [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
* [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
* [SN 0375 - Listener Feedback #153](../sources/sn-0375.md)

# Citations

[1] [SN 0722 - Gem Hack & Ghost Protocol](../sources/sn-0722.md)
[2] [SN 0723 - Encrypting DNS](../sources/sn-0723.md)
[3] [SN 605 - Google vs. Symantec](../sources/sn-0605.md)
[4] [SN 607 - Proactive Privacy, Really!](../sources/sn-0607.md)
[5] [SN 611 - Go FCC Yourself](../sources/sn-0611.md)
[6] [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
[7] [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
[8] [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
[9] [SN 0375 - Listener Feedback #153](../sources/sn-0375.md)
