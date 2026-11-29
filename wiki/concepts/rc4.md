---
type: Concept
title: "RC4"
description: "Stream cipher once recommended against BEAST, then phased out."
aliases: ["RC4"]
tags: [security, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0501.md, ../sources/sn-0503.md, ../sources/sn-0505.md, ../sources/sn-0506.md, ../sources/sn-0515.md, ../sources/sn-0517.md, ../sources/sn-0523.md, ../sources/sn-0478.md, ../sources/sn-0479.md, ../sources/sn-0321.md, ../sources/sn-0374.md, ../sources/sn-0392.md, ../sources/sn-0395.md, ../sources/sn-0399.md]
---

# RC4

# Summary

Banks kept it first as a BEAST mitigation; browsers and SSL Labs moved to disable it.

Improved bias attacks cut recovery effort to about 75 hours, and Chrome, Mozilla and Microsoft announced removal around early 2016; Firefox had already disabled it by default.

Biased early output made it weak; Spritz is its redesign.

In 2011 Steve defended RC4 as perfectly secure when used properly in SSL and TLS, saying WEP's problems came from misuse; Microsoft suggested servers prefer RC4 cipher suites over CBC to defeat BEAST, and Google had long done so.

In 2012 Steve recalled that WEP's failure was not RC4's fault but the implementers', who used its first output bytes without letting it churn for about 256 cycles, exposing a relationship between key and keystream.

In episode 392 (2013) Steve used an XOR picture demo to explain stream ciphers like RC4, which XOR plaintext with a key-dependent pseudorandom stream; RC4 has weak keys and poorly mixed early output, so it should be stirred a while before use, but used properly it is secure, and WPA2 can still use it.

In March 2013 (episode 395) Steve described research by a group including Dan Bernstein fully characterizing the bias in RC4's first 256 output bytes: with millions of connections repeating the same plaintext, such as request headers carrying an authentication cookie, an attacker could recover those early bytes. This mattered because servers had moved RC4 to the top of their cipher order to avoid BEAST, so about half of encrypted traffic used it; discarding the first 256 bytes would fix it but requires client updates. Steve reviewed RC4's single 256-byte array and two pointers, its weak keys and WEP's key-stream reuse.

Answering a listener in episode 399 (2013), Steve said discarding the first 256 bytes of RC4 output was assumed sufficient but never analyzed, unlike WEP's complete lack of warm-up; the listener uses 1,024. A random warm-up length would have to be sent to the other end, so the real fix is moving clients and servers to TLS 1.1 and 1.2 so RC4 no longer has to be preferred to avoid BEAST.

# Related

* [Cipher suite ordering](cipher-suite-ordering.md)
* [TLS 1.3](tls-1-3.md)
* [Spritz](../entities/spritz.md)

# Mentioned in

* [SN 0501 - Listener Feedback #209](../sources/sn-0501.md)
* [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
* [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
* [SN 0506 - Law Enforcement Backdoors](../sources/sn-0506.md)
* [SN 0515 - A Crazy News Week!](../sources/sn-0515.md)
* [SN 0517 - Listener Feedback #216](../sources/sn-0517.md)
* [SN 0523 - uBlock Origin](../sources/sn-0523.md)
* [SN 0478 - Poodle Bites](../sources/sn-0478.md)
* [SN 0479 - Listener Feedback #199](../sources/sn-0479.md)
* [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
* [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)
* [SN 0392 - The Internet Underworld](../sources/sn-0392.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
* [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)

# Citations

[1] [SN 0501 - Listener Feedback #209](../sources/sn-0501.md)
[2] [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
[3] [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
[4] [SN 0506 - Law Enforcement Backdoors](../sources/sn-0506.md)
[5] [SN 0515 - A Crazy News Week!](../sources/sn-0515.md)
[6] [SN 0517 - Listener Feedback #216](../sources/sn-0517.md)
[7] [SN 0523 - uBlock Origin](../sources/sn-0523.md)
[8] [SN 0478 - Poodle Bites](../sources/sn-0478.md)
[9] [SN 0479 - Listener Feedback #199](../sources/sn-0479.md)
[10] [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
[11] [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)
[12] [SN 0392 - The Internet Underworld](../sources/sn-0392.md)
[13] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
[14] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
