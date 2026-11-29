---
type: Entity
title: "TurkTrust"
description: "Turkish certificate authority that mistakenly issued intermediate CA certificates, discovered in 2013."
aliases: ["TURKTRUST"]
entity_type: organization
tags: [certificates, rogue-certificates, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0386.md]
---

# TurkTrust

# Summary

In early January 2013 (episode 386) Chrome detected a fraudulent Google certificate traced to TurkTrust, a Turkish root CA, which two years earlier had mistakenly issued one customer two intermediate CA certificates instead of an end-entity certificate, letting that customer sign trusted certificates for any domain. Google blocked the certificate in Chrome, informed TurkTrust and other browser makers, and all browsers dropped trust in the intermediates.

# Related

* [Root certificate authority risk](../concepts/root-certificate-authority.md)
* [Chrome](chrome.md)

# Mentioned in

* [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)

# Citations

[1] [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
