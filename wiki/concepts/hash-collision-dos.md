---
type: Concept
title: "Hash collision denial of service"
description: "CPU-exhaustion attack that sends inputs crafted to collide in a server's hash tables."
aliases: ["HashDoS", "Hash flooding"]
tags: [ddos, web, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0334.md]
---

# Hash collision denial of service

# Summary

In January 2012 Steve explained the hash-collision denial-of-service attack demonstrated at the 28th Chaos Communication Congress: web platforms store submitted POST parameters in hash tables using fast, predictable non-cryptographic hashes, mostly variants of Dan Bernstein's, so an attacker can craft inputs that all hash to the same bucket. A single request could consume hours of CPU, 70 to 100 kbps could saturate an Intel i7 server, and a gigabit could take down 10,000. Java and Glassfish, ASP.NET, Python, Ruby, PHP 4 and 5, Tomcat, Geronimo, Jetty, Plone and V8 were vulnerable, although the problem was raised in 2003 and Perl fixed it then by randomizing its hash per instance.

# Related

* [DDoS attack](ddos-attack.md)
* [Daniel J. Bernstein](../entities/daniel-bernstein.md)

# Mentioned in

* [SN 0334 - Listener Feedback #134](../sources/sn-0334.md)

# Citations

[1] [SN 0334 - Listener Feedback #134](../sources/sn-0334.md)
