---
type: Concept
title: "Telex anti-censorship"
description: "End-to-middle proxying that hides redirection requests inside ordinary TLS handshakes to evade censorship."
aliases: ["Telex", "end-to-middle proxy", "decoy routing"]
tags: [censorship, tls, privacy, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0312.md, ../sources/sn-0314.md]
---

# Telex anti-censorship

# Summary

In August 2011 (episode 312) Steve explained Telex, a USENIX Security paper describing an "end-to-middle" anti-censorship proxy with no IP address. A client inside a censored network opens a normal SSL connection to an allowed site but embeds a cryptographic tag in the handshake's random value. A cooperating ISP outside the censored network recognizes the tag and quietly redirects the connection to the blocked destination. Censors cannot tell it from ordinary SSL, but it requires cooperating ISPs on every exit path and fails if the censor forces its own certificate and proxies SSL.

In episode 314 (August 2011) a reader in Shanghai asked how to install Telex to get past the Great Firewall. Steve said it was so far only a research paper showing the technique works, not a ready-to-use service.

# Related

* [Tor Project](../entities/tor.md)
* [Onion routing](onion-routing.md)

# Mentioned in

* [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
* [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)

# Citations

[1] [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
[2] [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
