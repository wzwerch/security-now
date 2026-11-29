---
type: Concept
title: "Distributed hash tables"
description: "Decentralized key-value storage that maps hashed keys onto a ring of nodes with replication and no central server."
aliases: ["DHT", "consistent hashing", "Amazon Dynamo"]
tags: [distributed-systems, p2p, databases, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0398.md]
---

# Distributed hash tables

# Summary

Episode 398 (April 2013) explained distributed hash tables, the indexing technique behind distributed databases used by BitTorrent, Tor's directory and Amazon's Dynamo. An object's name is hashed (Dynamo uses MD5, where speed matters and security does not) to a point on a ring of the hash's output space; each node claims many random positions on the ring, the first node clockwise from a key's position is its primary holder, and the next few nodes hold replicas, so lookups fall through if a node disappears. Nodes announce themselves through a relaxed 'gossip' protocol and copy data from upstream neighbors when they join, giving redundancy and no single point of failure, unlike Napster's central hub. Steve called it wacky, but it works.

# Related

* [Tor hidden services](tor-hidden-services.md)
* [Bitcoin](../entities/bitcoin.md)

# Mentioned in

* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)

# Citations

[1] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
