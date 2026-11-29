---
type: Entity
title: "Perspectives Project"
description: "Carnegie Mellon's network-notary system for verifying TLS server keys from multiple vantage points."
aliases: ["Perspectives", "network notaries"]
entity_type: software
tags: [certificates, tls, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0319.md]
---

# Perspectives Project

# Summary

In episode 319 (September 2011) Steve detailed Carnegie Mellon's Perspectives system (USENIX 2008, Firefox add-on, perspectives-project.org). A notary organizer whose key is built into the client lists geographically dispersed notaries by IP and public key. Notaries probe sites several times a day and keep each site's key history with first-seen and last-seen times. When a client sees an unfamiliar key, it sends UDP queries to about 4 to 10 random notaries and trusts the key if they consistently report the same one over a long period, with no single point of failure. The cost is that notaries learn which sites users check.

# Related

* [Convergence](convergence.md)

# Mentioned in

* [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)

# Citations

[1] [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
