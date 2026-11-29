---
type: Concept
title: "Sender Policy Framework"
description: "DNS-published list of servers allowed to send email for a domain."
aliases: ["SPF"]
tags: [email, authentication, dns, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0353.md]
---

# Sender Policy Framework

# Summary

In 2012 Steve described SPF, which he had deployed at GRC for a decade without knowing whether anyone checked it: a domain lists its permitted sending IPs in a DNS TXT record and the receiving server compares them with the connecting IP, which TCP's handshake makes unspoofable. It conflicted with store-and-forward relaying, but now that open relays are treated as misconfigurations, SPF works.

# Related

* [SPF, DKIM and DMARC](email-authentication.md)
* [DMARC](dmarc.md)

# Mentioned in

* [SN 0353 - DMARC - eMail Security](../sources/sn-0353.md)

# Citations

[1] [SN 0353 - DMARC - eMail Security](../sources/sn-0353.md)
