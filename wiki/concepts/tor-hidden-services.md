---
type: Concept
title: "Tor hidden services"
description: "Servers reachable only inside Tor."
aliases: ["onion services"]
tags: [tor]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0596.md, ../sources/sn-0416.md, ../sources/sn-0426.md, ../sources/sn-0382.md, ../sources/sn-0393.md, ../sources/sn-0394.md, ../sources/sn-0398.md]
---

# Tor hidden services

# Summary

Next-generation design hides addresses behind derived keys (SN 596).

Freedom Hosting and SecureDrop rely on them.

In December 2012 (episode 382) Steve reported a botnet called Skynet whose command-and-control servers could not be found because they ran as Tor hidden services, which give servers the anonymity Tor normally gives clients; he flagged how a hidden service can still be found as a future podcast topic.

In episode 393 (2013) a listener recommended TorMail, a free email service run as a Tor hidden service that knows nothing about its users and avoids exit-node exposure; Steve promised an episode explaining how hidden services work.

Episode 394 (March 2013) explained how Tor hidden services work: the service picks three introduction points and keeps circuits open to them, publishes its long-term public key and those points in a Tor directory, and is addressed by a 16-character token derived from that entry plus .onion. A client builds a circuit to a randomly chosen rendezvous point, asks an introduction point to tell the service, passing a one-time cookie; if the service accepts, it builds its own multi-hop circuit to the rendezvous point and returns the cookie signed with its private key, after which traffic flows with neither side learning the other's location. The standard Tor client includes this capability, and TorMail is an example.

Episode 398 (2013) explained that the directory Tor hidden services publish into is a distributed hash table, so there is no central index any authority could seize.

# Related

* [Tor Project](../entities/tor.md)

# Mentioned in

* [SN 0596 - Password Complexity Calculations](../sources/sn-0596.md)
* [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
* [SN 0426 - SQRL: Anti-Phishing & Revocation](../sources/sn-0426.md)
* [SN 0382 - QR Codes](../sources/sn-0382.md)
* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
* [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)

# Citations

[1] [SN 0596 - Password Complexity Calculations](../sources/sn-0596.md)
[2] [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
[3] [SN 0426 - SQRL: Anti-Phishing & Revocation](../sources/sn-0426.md)
[4] [SN 0382 - QR Codes](../sources/sn-0382.md)
[5] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
[6] [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
[7] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
