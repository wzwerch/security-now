---
type: Entity
title: "Juniper Networks"
description: "Router vendor whose Junos OS skipped validation for certain self-signed certificates in 2016."
aliases: ["Juniper"]
entity_type: organization
tags: [backdoor, certificates, network-equipment, routers]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0539.md, ../sources/sn-0569.md, ../sources/sn-0470.md, ../sources/sn-0300.md, ../sources/sn-0329.md]
---

# Juniper Networks

# Summary

Researchers analysing the patch found a hard-coded SSH/Telnet password and a modified Dual_EC_DRBG constant that enabled passive VPN decryption, apparently since 2012.

A Junos PKI daemon bug treated a self-signed certificate as valid if its issuer name matched a trusted CA, allowing a crafted certificate to bypass peer validation on core routers. No exploitation was known.

A Juniper VPN server still running vulnerable OpenSSL was the way attackers used Heartbleed against Community Health Systems.

Episode 300 (May 2011) quoted Juniper Networks' Mobile Threats Report for 2010-2011. Premium-SMS trojans caused 17 percent of infections, one in 20 customer devices was lost or stolen, and Android malware rose 400 percent. Steve read the findings as a sign of an immature phone security market.

In November 2011 a Juniper Networks blog, quoted by Bruce Schneier, reported a 472 percent rise in Android malware samples since July; Leo noted Juniper sells anti-malware products.

# Related

* [ScreenOS](screenos.md)
* [Dual EC DRBG and Extended Random](../concepts/dual-ec-drbg.md)
* [NSA](nsa.md)
* [Matthew Green](matthew-green.md)
* [Cisco](cisco.md)
* [Certificate pinning](../concepts/certificate-pinning.md)
* [Heartbleed](../concepts/heartbleed.md)

# Mentioned in

* [SN 0539 - Listener Feedback #226](../sources/sn-0539.md)
* [SN 0569 - Messenger, CryptoDrop, & Riffle](../sources/sn-0569.md)
* [SN 0470 - Listener Feedback #195](../sources/sn-0470.md)
* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0329 - BrowserID](../sources/sn-0329.md)

# Citations

[1] [SN 0539 - Listener Feedback #226](../sources/sn-0539.md)
[2] [SN 0569 - Messenger, CryptoDrop, & Riffle](../sources/sn-0569.md)
[3] [SN 0470 - Listener Feedback #195](../sources/sn-0470.md)
[4] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[5] [SN 0329 - BrowserID](../sources/sn-0329.md)
