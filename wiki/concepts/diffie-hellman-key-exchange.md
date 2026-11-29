---
type: Concept
title: "Diffie-Hellman key exchange"
description: "Key agreement using discrete logarithm hardness."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0509.md, ../sources/sn-0472.md, ../sources/sn-0394.md]
---

# Diffie-Hellman key exchange

# Summary

Steve explains primes, generators and why fresh per-server primes matter; elliptic-curve variants were unaffected.

Steve explains it with exponentiation modulo a prime to answer how forward secrecy is possible.

In episode 394 (2013) Steve described how Tor 2.0 builds each circuit link with a Diffie-Hellman handshake: the client sends its half encrypted to the router's public key, the router completes it and returns a hash of the shared key signed with its private key, authenticating the router and giving a session key no observer can compute.

# Related

* [Perfect forward secrecy](perfect-forward-secrecy.md)
* [Logjam](logjam-attack.md)

# Mentioned in

* [SN 0509 - LOGJAM:  Imperfect Forward Secrecy](../sources/sn-0509.md)
* [SN 0472 - Listener Feedback #196](../sources/sn-0472.md)
* [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)

# Citations

[1] [SN 0509 - LOGJAM:  Imperfect Forward Secrecy](../sources/sn-0509.md)
[2] [SN 0472 - Listener Feedback #196](../sources/sn-0472.md)
[3] [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
