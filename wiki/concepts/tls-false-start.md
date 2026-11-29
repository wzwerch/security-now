---
type: Concept
title: "TLS False Start"
description: "Google's TLS optimization that sends application data before the server's Finished message."
aliases: ["SSL False Start", "False Start"]
tags: [tls, chrome, performance, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0303.md]
---

# TLS False Start

# Summary

In episode 303 (June 2011) Steve examined Google's SSL False Start, used in Chrome since v9 and submitted to the IETF. The client sends application data right after its own Finished message, before receiving the server's, saving a round trip for about a 30 percent speedup. It is limited to whitelisted cipher suites and key exchanges, and Chrome carries a list of incompatible sites. Steve worried that skipping the verification of the handshake's integrity invites attacks.

# Related

* [Chrome](../entities/chrome.md)
* [Man-in-the-middle attack](man-in-the-middle-attack.md)

# Mentioned in

* [SN 0303 - Password Haystacks](../sources/sn-0303.md)

# Citations

[1] [SN 0303 - Password Haystacks](../sources/sn-0303.md)
