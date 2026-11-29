---
type: Concept
title: "HTTP/2"
description: "IETF successor to HTTP/1.1 derived from Google's SPDY."
aliases: ["SPDY"]
tags: [performance, security-now, web-protocol]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0484.md, ../sources/sn-0489.md, ../sources/sn-0490.md, ../sources/sn-0494.md, ../sources/sn-0495.md, ../sources/sn-0496.md, ../sources/sn-0499.md, ../sources/sn-0323.md, ../sources/sn-0342.md, ../sources/sn-0343.md, ../sources/sn-0344.md, ../sources/sn-0346.md, ../sources/sn-0351.md]
---

# HTTP/2

# Summary

One connection per server, binary frames with stream IDs, multiplexing, priorities, header compression and server push; browsers and servers were adopting it in early 2015, with encryption optional in the spec but universal in practice, and SPDY to be dropped from Chrome in 2016.

In 2011 Steve introduced SPDY, Google's Chromium-project protocol for faster web page delivery, as the encrypted single-connection protocol Amazon Silk uses between the Kindle Fire and Amazon's cloud.

In February 2012 Steve promised an upcoming episode on Google's SPDY protocol, presented as Google's tweak to HTTP to reduce the cost of many TCP and SSL connections as the web moves toward HTTPS everywhere.

Episode 343 (March 2012) was a full explainer of SPDY, the Chromium project's experimental protocol that later evolved into HTTP/2. SPDY inserts a framing layer between SSL and HTTP so many prioritized request streams share one TCP connection, always compresses and de-duplicates headers, always runs over SSL, and lets servers push resources or hint at them; Google's benchmark of the top 25 sites cut average load time from 2.348 to 0.856 seconds.

In March 2012 Steve caught up on SPDY's deployment: it had been in Chrome since April 2011 and across Google's services, Twitter had just added it, Firefox 11 shipped it disabled with Firefox 13 to enable it, Amazon's Silk browser used it, and Apache had a mod_spdy module. He cautioned that merely supporting the protocol does not deliver Google's benchmark gains without server push and hints, and expected HTTP 2.0 to incorporate SPDY.

In March 2012 Microsoft joined the HTTP 2.0 effort, calling SPDY a nice effort but proposing something more oriented to mobile devices and application-level features akin to WebSockets; SPDY's developer replied that nothing about SPDY was un-mobile. Steve also noticed Twitter apparently no longer serving SPDY.

With Firefox 13 enabling SPDY by default in 2012, Steve noted both Firefox and Chrome now shipped SPDY debugged and enabled, which would pressure other browsers and encourage server-side support.

# Related

* [ALPN (Application-Layer Protocol Negotiation)](alpn.md)
* [HTTP Strict Transport Security](http-strict-transport-security.md)

# Mentioned in

* [SN 0484 - Listener Feedback #202](../sources/sn-0484.md)
* [SN 0489 - Listener Feedback #204](../sources/sn-0489.md)
* [SN 0490 - The Enigma Machine](../sources/sn-0490.md)
* [SN 0494 - Listener Feedback #206](../sources/sn-0494.md)
* [SN 0495 - HTTP/2](../sources/sn-0495.md)
* [SN 0496 - Listener Feedback #207](../sources/sn-0496.md)
* [SN 0499 - Listener Feedback #208](../sources/sn-0499.md)
* [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
* [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
* [SN 0343 - HTTP & SPDY](../sources/sn-0343.md)
* [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
* [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
* [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)

# Citations

[1] [SN 0484 - Listener Feedback #202](../sources/sn-0484.md)
[2] [SN 0489 - Listener Feedback #204](../sources/sn-0489.md)
[3] [SN 0490 - The Enigma Machine](../sources/sn-0490.md)
[4] [SN 0494 - Listener Feedback #206](../sources/sn-0494.md)
[5] [SN 0495 - HTTP/2](../sources/sn-0495.md)
[6] [SN 0496 - Listener Feedback #207](../sources/sn-0496.md)
[7] [SN 0499 - Listener Feedback #208](../sources/sn-0499.md)
[8] [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
[9] [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
[10] [SN 0343 - HTTP & SPDY](../sources/sn-0343.md)
[11] [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
[12] [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
[13] [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
