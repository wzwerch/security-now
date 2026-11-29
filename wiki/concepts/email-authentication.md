---
type: Concept
title: "SPF, DKIM and DMARC"
description: "DNS-based controls to prevent email spoofing."
aliases: ["email authentication"]
tags: [email]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0996.md, ../sources/sn-0998.md, ../sources/sn-0339.md, ../sources/sn-0353.md]
---

# SPF, DKIM and DMARC

# Summary

SPF lists authorized sending IPs, DKIM signs messages, DMARC sets enforcement policy; bulk senders to Google and Yahoo must use them; sender reputation drives delivery.

In February 2012 Google, Microsoft, Facebook, LinkedIn, AOL, PayPal, Yahoo and others formed DMARC (Domain-based Message Authentication, Reporting and Conformance) at dmarc.org to unify SPF and DKIM, letting senders publish DNS records that receivers use to verify mail really came from the domain; Steve noted GRC had published an SPF record for years, planned to add DKIM, and said it is another reason DNS must not be spoofable.

Episode 353 (May 2012) explained the history: SPF lets a domain publish its valid sending IPs in DNS TXT records, DKIM lets sending servers sign messages with a key published in DNS, and both stalled because of complex sending environments, fear of false rejections and no feedback, even though about half of domains and 85 percent of mail volume used one of them. DMARC, finalized in January 2012 by Google, Facebook, Microsoft, Yahoo!, PayPal, Bank of America and others and submitted to the IETF, adds a DNS policy record (alignment, monitor, quarantine or reject) and daily aggregate XML reports, so senders can monitor first, then enforce, while learning which IPs spoof them.

# Related

* [BIMI](bimi.md)
* [nuevoMailer](../entities/nuevomailer.md)

# Mentioned in

* [SN 0996 - BIMI (Up Scotty)](../sources/sn-0996.md)
* [SN 0998 - The Endless Journey to IPv6](../sources/sn-0998.md)
* [SN 0339 - "ScriptNo" for Chrome](../sources/sn-0339.md)
* [SN 0353 - DMARC - eMail Security](../sources/sn-0353.md)

# Citations

[1] [SN 0996 - BIMI (Up Scotty)](../sources/sn-0996.md)
[2] [SN 0998 - The Endless Journey to IPv6](../sources/sn-0998.md)
[3] [SN 0339 - "ScriptNo" for Chrome](../sources/sn-0339.md)
[4] [SN 0353 - DMARC - eMail Security](../sources/sn-0353.md)
