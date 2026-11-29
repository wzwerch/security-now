---
type: Concept
title: "Onion routing"
description: "Layered encryption across multiple relays."
tags: [anonymity, security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0994.md, ../sources/sn-0998.md, ../sources/sn-0514.md, ../sources/sn-0518.md, ../sources/sn-0300.md, ../sources/sn-0381.md, ../sources/sn-0394.md, ../sources/sn-0395.md]
---

# Onion routing

# Summary

Recapped for Tor and used by Session.

Steve explains Tor circuits twice; HORNET proposes moving it to the network layer.

Episode 300 includes a recap of onion routing. The client encrypts its traffic in layers with each router's public key in reverse hop order. Each router can peel off only its own layer and learns only the next hop, and the final router releases the plaintext onto the Internet.

Episode 381 recapped onion routing: the client chooses a path, encrypts the packet in layers with each relay's public key in reverse order, and each relay can only peel its own layer and learn the next hop, so the exit node's traffic cannot be traced back to the sender.

Episode 394 (2013) contrasted Tor's original design, in which the client nested encryptions under each chosen router's public key and stateless routers peeled one layer each, with the redesign: the client builds a circuit link by link, doing a Diffie-Hellman exchange with each router (sent encrypted to its public key and confirmed by its signature) and extending through the links already built, typically three hops. Ephemeral session keys give perfect forward secrecy, which the old design lacked. Steve noted the remaining weakness of timing correlation when traffic is light, which Tor accepts rather than adding delays.

In episode 395 (2013) Steve explained how Tor replies return: each router keeps short-term state, like a NAT table, mapping the outgoing connection back to where it came from, adds its own layer of encryption, and the client peels the layers in sequence; Tor's directory relies on distributed hash tables, the next episode's topic.

# Related

* [Tor Project](../entities/tor.md)
* [Session](../entities/session-messenger.md)
* [Traffic correlation attack](traffic-correlation-attack.md)

# Mentioned in

* [SN 0994 - Recall's Re-Rollout](../sources/sn-0994.md)
* [SN 0998 - The Endless Journey to IPv6](../sources/sn-0998.md)
* [SN 0514 - Tor's Astoria Client](../sources/sn-0514.md)
* [SN 0518 - HORNET:  A Fix for TOR?](../sources/sn-0518.md)
* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
* [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)

# Citations

[1] [SN 0994 - Recall's Re-Rollout](../sources/sn-0994.md)
[2] [SN 0998 - The Endless Journey to IPv6](../sources/sn-0998.md)
[3] [SN 0514 - Tor's Astoria Client](../sources/sn-0514.md)
[4] [SN 0518 - HORNET:  A Fix for TOR?](../sources/sn-0518.md)
[5] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[6] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
[7] [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
[8] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
