---
type: Concept
title: "BEAST attack"
description: "Browser Exploit Against SSL/TLS: a 2011 chosen-plaintext attack on the chained IVs of CBC cipher suites in SSL 3.0 and TLS 1.0."
aliases: ["BEAST", "Browser Exploit Against SSL/TLS"]
tags: [tls, cryptography, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0319.md, ../sources/sn-0321.md, ../sources/sn-0324.md, ../sources/sn-0336.md, ../sources/sn-0395.md, ../sources/sn-0396.md]
---

# BEAST attack

# Summary

In September 2011 (episode 319) Steve headed off panic over The Register's "Hackers break SSL" headline about BEAST (Browser Exploit Against SSL/TLS), to be demonstrated at a conference in Brazil. It exploits SSL and TLS 1.0 seeding each packet's CBC chain with the previous packet's last cipher block, a weakness known for about six years and fixed in TLS 1.1 and 1.2. Because it needs attacker JavaScript in the browser working with a network sniffer, Steve doubted it was broadly exploitable and promised a full episode.

Episode 321 (October 2011) was devoted to BEAST, Juliano Rizzo and Thai Duong's working exploit for a weakness in SSL 3.0 and TLS 1.0 CBC cipher suites known since about 2001: the last ciphertext block of one record serves as the initialization vector of the next, so a man in the middle who also runs an agent in the victim's browser can test guesses and recover a session cookie byte by byte in about 128 tries per byte. The demo stole a PayPal cookie in minutes using a Java applet and a Java same-origin bypass. Steve called it a sophisticated proof of concept rather than an urgent threat, but welcome pressure to move to TLS 1.1; mitigations included preferring RC4 suites on servers, Microsoft's Fix it to enable TLS 1.1, and NoScript.

In October 2011 a listener who disabled TLS 1.0 in Windows found iTunes could no longer reach the App Store. Steve advised enabling TLS 1.1 and 1.2 while leaving 1.0 on, so servers that support newer versions pick them, called BEAST a largely theoretical attack whose Java same-origin bypass had been patched, and noted servers could fall back to RC4 if it became a bigger concern.

Microsoft's January 2012 Patch Tuesday finally fixed the BEAST vulnerability in Windows, after a December fix was pulled over compatibility problems.

In episode 395 (2013) Steve explained that BEAST exploited SSL 3.0 and TLS 1.0's chaining of CBC initialization vectors from one packet to the next, letting an attacker who can inject and observe traffic gradually extract information; the standard fix was to prefer RC4, which is not a block cipher. TLS 1.1 and 1.2 fix the problem, but many clients didn't support them, and SSL Labs marked servers vulnerable unless RC4 came first.

Episode 396 (2013) repeated that BEAST exploits interpacket CBC chaining in SSL 2.0, SSL 3.0 and TLS 1.0, so servers that prefer CBC suites over RC4 are marked down by SSL Labs.

# Related

* [Cipher block chaining](cipher-block-chaining.md)
* [RC4](rc4.md)
* [Juliano Rizzo](../entities/juliano-rizzo.md)
* [Thai Duong](../entities/thai-duong.md)
* [SSL Labs](../entities/ssl-labs.md)

# Mentioned in

* [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
* [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
* [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
* [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
* [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)

# Citations

[1] [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
[2] [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
[3] [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
[4] [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)
[5] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
[6] [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
