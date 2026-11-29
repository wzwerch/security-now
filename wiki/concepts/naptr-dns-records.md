---
type: Concept
title: "NAPTR DNS records"
description: "Naming Authority Pointer DNS records that apply regular-expression rewriting to names."
aliases: ["NAPTR", "Naming Authority Pointer"]
tags: [dns, windows, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0313.md]
---

# NAPTR DNS records

# Summary

In August 2011 (episode 313) Microsoft patched a critical flaw in the DNS Server of Windows Server 2003 and 2008 in handling NAPTR (Naming Authority Pointer) records, which bring regular expressions into DNS. A malicious domain's NAPTR records could trigger a coding error when the server resolved them. Steve criticized adding regex complexity to a protocol that has worked for decades, contrasting it with DNSSEC, which only adds signing.

# Related

* [DNSSEC](dnssec.md)
* [ReDoS](regex-denial-of-service.md)

# Mentioned in

* [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)

# Citations

[1] [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
