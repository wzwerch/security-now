---
type: Entity
title: "GRC Fingerprints"
description: "GRC page listing sites' SSL certificate fingerprints so users can detect TLS interception."
aliases: ["SSL fingerprints", "certificate fingerprints"]
entity_type: service
tags: [grc, certificates, tls, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0389.md, ../sources/sn-0398.md]
---

# GRC Fingerprints

# Summary

In episode 389 (January 2013) Steve described his new GRC service, prompted by a listener: a page showing the SSL certificate fingerprints GRC's server sees for popular sites and GRC itself, which users compare with the fingerprint their browser shows to detect interception. A proxy can forge a certificate but not its fingerprint, which covers the real server's public key. JavaScript cannot read session certificate data, so comparison is manual; the first launch crashed GRC's e-commerce because of cryptlib's session resumption.

On April 3, 2013 (episode 398) Steve launched GRC Fingerprints at GRC.com/fingerprints: GRC's servers on Level 3's backbone fetch certificates from 11 popular sites or any site a user enters, and the user compares those fingerprints with what their browser shows; a match proves no interception, because a proxy cannot reproduce a certificate containing the real server's public key. The page includes browser-by-browser instructions and examples such as an appliance vendor removing an 'LGBT filtering' checkbox and Microsoft Forefront's HTTPS inspection.

# Related

* [Corporate TLS interception](../concepts/corporate-tls-interception.md)
* [Peter Gutmann](peter-gutmann.md)
* [Gibson Research Corporation](grc.md)

# Mentioned in

* [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)
* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)

# Citations

[1] [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)
[2] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
