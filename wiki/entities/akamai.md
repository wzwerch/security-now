---
type: Entity
title: "Akamai"
description: "CDN and security vendor whose platform had a request-smuggling flaw and which publishes threat reports."
entity_type: organization
tags: [cdn, research, upnp]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0891.md, ../sources/sn-0892.md, ../sources/sn-0896.md, ../sources/sn-0704.md, ../sources/sn-0659.md, ../sources/sn-0396.md]
---

# Akamai

# Summary

Akamai's CDN was found to be vulnerable to HTTP request smuggling that allowed cache poisoning; the company had no bug bounty. Its Q3 2022 report documented phishing kits and growing DNS over TLS use among its customers.

Akamai reported billions of credential-stuffing attempts in its State of the Internet report.

Akamai found over 4.8 million routers exposing UPnP on the WAN and showed attackers chaining them as proxies.

Episode 396 (2013) noted that TD Canada Trust's failing SSL configuration was an IBM_HTTP_Server deployed by Akamai, apparently left at defaults that offered SSL 2.0 and weak ciphers.

# Related

* [HTTP request smuggling](../concepts/http-request-smuggling.md)
* [Bug bounty](../concepts/bug-bounty.md)
* [Phishing-as-a-service](../concepts/phishing-as-a-service.md)
* [DNS over TLS](../concepts/dns-over-tls.md)
* [Credential stuffing and spraying](../concepts/credential-stuffing.md)
* [UPnP exposure and CallStranger](../concepts/upnp-exposure.md)
* [Imperva](imperva.md)

# Mentioned in

* [SN 0891 - Poisoning Akamai](../sources/sn-0891.md)
* [SN 0892 - Source Port Randomization](../sources/sn-0892.md)
* [SN 0896 - Something for Everyone](../sources/sn-0896.md)
* [SN 0704 - Careers in Bug Hunting](../sources/sn-0704.md)
* [SN 659 - Never a Dull Moment](../sources/sn-0659.md)
* [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)

# Citations

[1] [SN 0891 - Poisoning Akamai](../sources/sn-0891.md)
[2] [SN 0892 - Source Port Randomization](../sources/sn-0892.md)
[3] [SN 0896 - Something for Everyone](../sources/sn-0896.md)
[4] [SN 0704 - Careers in Bug Hunting](../sources/sn-0704.md)
[5] [SN 659 - Never a Dull Moment](../sources/sn-0659.md)
[6] [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
