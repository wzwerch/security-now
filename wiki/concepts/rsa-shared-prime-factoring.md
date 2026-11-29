---
type: Concept
title: "RSA shared-prime factoring"
description: "Recovering RSA private keys when moduli share a prime."
aliases: ["batch GCD"]
tags: [entropy, rsa]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0745.md, ../sources/sn-0340.md, ../sources/sn-0341.md]
---

# RSA shared-prime factoring

# Summary

Keyfactor found that 1 in 172 certificates share a factor with another, mostly from low-entropy IoT devices; computing the GCD of two moduli reveals the prime and both keys.

In February 2012 (episode 340) Steve covered a paper, released early ahead of an August conference, that examined about 7 million SSL and PGP public keys and found far more shared primes than chance allows, leaving roughly two in every thousand keys insecure. He stressed that this was an implementation failure of poorly seeded random number generators, not a flaw in SSL or RSA, that the problem was concentrated in 1024-bit keys, and that the researchers notified key owners and withheld their more detailed paper.

Episode 341 (February 2012) corrected Steve's earlier claim that certificate authorities generate the weak primes: servers generate their own key pairs and only send a signing request, so the poor entropy is spread across countless machines. Steve also explained, crediting listener Paul Byford, that Euclid's greatest common divisor algorithm instantly reveals a prime shared by two different moduli, which is why the paper was titled "Ron was wrong, Whit is right".

# Related

* [Pseudorandom number generators](pseudorandom-number-generator.md)
* [IoT random number generator failures](iot-random-number-failure.md)

# Mentioned in

* [SN 0745 - Plundervolt](../sources/sn-0745.md)
* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
* [SN 0341 - Can "Anonymous" Take Down the Internet?](../sources/sn-0341.md)

# Citations

[1] [SN 0745 - Plundervolt](../sources/sn-0745.md)
[2] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
[3] [SN 0341 - Can "Anonymous" Take Down the Internet?](../sources/sn-0341.md)
