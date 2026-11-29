---
type: Concept
title: "DKIM"
description: "Cryptographic signing of outgoing email by domain."
aliases: ["DomainKeys Identified Mail"]
tags: [email]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0627.md, ../sources/sn-0353.md, ../sources/sn-0375.md]
---

# DKIM

# Summary

Allows leaked email to be authenticated, subject to the signing server not having been compromised.

In 2012 Steve explained DKIM as public key signing of each outgoing message's envelope by the sending SMTP server, with receivers fetching the domain's public key from a DNS TXT record; he showed a Facebook notification carrying a=rsa-sha256 and d=facebookmail.com, and noted that cheap modern computing removed DKIM's old performance concern.

In October 2012 mathematician Zach Harris, receiving a suspicious recruiting email, noticed Google signed mail with a 512-bit DKIM key published in DNS; he factored it, spoofed email between Larry Page and Sergey Brin, and Google moved to 2048 bits the next day. PayPal, Yahoo, Amazon, eBay, Apple, Dell, LinkedIn, Twitter, HP, HSBC and others also used weak keys although the standard requires 1024 bits; Steve suggested ECC would reduce the signing cost.

# Related

* [WikiLeaks](../entities/wikileaks.md)

# Mentioned in

* [SN 627 - Sharknado](../sources/sn-0627.md)
* [SN 0353 - DMARC - eMail Security](../sources/sn-0353.md)
* [SN 0375 - Listener Feedback #153](../sources/sn-0375.md)

# Citations

[1] [SN 627 - Sharknado](../sources/sn-0627.md)
[2] [SN 0353 - DMARC - eMail Security](../sources/sn-0353.md)
[3] [SN 0375 - Listener Feedback #153](../sources/sn-0375.md)
