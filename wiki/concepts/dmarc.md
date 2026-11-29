---
type: Concept
title: "DMARC"
description: "Email authentication policy and reporting standard built on SPF and DKIM."
aliases: ["Domain-based Message Authentication, Reporting and Conformance"]
tags: [email, authentication, phishing, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0353.md, ../sources/sn-0354.md]
---

# DMARC

# Summary

Steve introduced DMARC (Domain-based Message Authentication, Reporting and Conformance) in May 2012 as the step that could finally make email authentication enforceable: it unifies SPF and DKIM, uses an ordinary DNS TXT record so no DNS software changes are needed, lets senders request monitoring, quarantine or rejection of failing mail, and closes the loop with failure reports and privacy-redacted daily aggregate reports. He expected major providers to adopt it and foresaw an "authenticated" inbox that would pressure holdouts.

Following up in 2012, Steve explained that DMARC works between mail servers, so Google Apps users need do nothing, while PHP scripts that act as SMTP servers must implement SPF and DKIM themselves; he agreed that lookalike domains like "paypai" can be fully authenticated, and clarified that SPF or DKIM covers about 80 percent of legitimate mail but receivers do not yet enforce it.

# Related

* [SPF, DKIM and DMARC](email-authentication.md)
* [DKIM](dkim.md)
* [Phishing](phishing.md)

# Mentioned in

* [SN 0353 - DMARC - eMail Security](../sources/sn-0353.md)
* [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)

# Citations

[1] [SN 0353 - DMARC - eMail Security](../sources/sn-0353.md)
[2] [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)
