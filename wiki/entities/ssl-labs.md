---
type: Entity
title: "SSL Labs"
description: "Qualys service that grades TLS server configuration."
entity_type: service
tags: [security-now, tls]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0501.md, ../sources/sn-0512.md, ../sources/sn-0430.md, ../sources/sn-0439.md, ../sources/sn-0450.md, ../sources/sn-0395.md, ../sources/sn-0396.md, ../sources/sn-0397.md]
---

# SSL Labs

# Summary

Used on air to expose Bank of America's RC4-first cipher order and to review Wikipedia.

Dropped its BEAST emphasis and now rewards HSTS; GRC rates A+.

Added a Heartbleed test within a day.

In episode 395 (2013) Steve explained that SSL Labs probes a server by offering one cipher at a time to learn everything it supports. GRC used to get a 'D' on its Windows 2000 stack; after moving to Windows Server 2008 R2 for TLS 1.1 and 1.2 and putting RC4 first to avoid BEAST, it got an 'A', though not 100 percent because the site wants 4096-bit keys.

In episode 396 (2013) Steve explained SSL Labs' four scores (certificate, protocol support, key exchange, cipher strength) after a listener's bank, TD Canada Trust, got an F: its Akamai-hosted IBM server still accepted SSL 2.0, enabling a man-in-the-middle downgrade, preferred BEAST-vulnerable CBC suites, and offered 40- and 56-bit ciphers, typical of a default configuration. Leo found Bank of America and Wells Fargo at A and Chase at C, and Steve urged listeners to complain to banks with low grades.

In episode 397 (2013) a listener reported that after he emailed his credit union about its SSL Labs grade, its network administrator fixed the BEAST exposure to reach an A, leaving only RC4 in use until Apple's browsers got the fix; meanwhile TD Canada Trust's easywebsoc.td.com had been offline for a week with an 'external interruption'.

# Related

* [Cipher suite ordering](../concepts/cipher-suite-ordering.md)
* [HTTP Strict Transport Security](../concepts/http-strict-transport-security.md)
* [Heartbleed](../concepts/heartbleed.md)

# Mentioned in

* [SN 0501 - Listener Feedback #209](../sources/sn-0501.md)
* [SN 0512 - Mozilla's Tracking Protection](../sources/sn-0512.md)
* [SN 0430 - Listener Feedback #178](../sources/sn-0430.md)
* [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
* [SN 0450 - How the Heartbleeds](../sources/sn-0450.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
* [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
* [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)

# Citations

[1] [SN 0501 - Listener Feedback #209](../sources/sn-0501.md)
[2] [SN 0512 - Mozilla's Tracking Protection](../sources/sn-0512.md)
[3] [SN 0430 - Listener Feedback #178](../sources/sn-0430.md)
[4] [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
[5] [SN 0450 - How the Heartbleeds](../sources/sn-0450.md)
[6] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
[7] [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
[8] [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)
