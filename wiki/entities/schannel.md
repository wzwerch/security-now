---
type: Entity
title: "Schannel"
description: "Windows TLS and SSL security package."
entity_type: software
tags: [security-now, tls, windows]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0481.md, ../sources/sn-0482.md, ../sources/sn-0483.md, ../sources/sn-0380.md]
---

# Schannel

# Summary

MS14-066 fixed a remote code execution bug in it; the first patch's new cipher suites were broken and reissued.

Episode 380 noted that Microsoft's SChannel library includes DTLS, which a listener was offered as an optional Windows 7 update; Steve guessed this relates to Microsoft's ownership of Skype.

# Related

* [Microsoft](microsoft.md)

# Mentioned in

* [SN 0481 - Certificate Transparency](../sources/sn-0481.md)
* [SN 0482 - Listener Feedback #201](../sources/sn-0482.md)
* [SN 0483 - Let's Encrypt](../sources/sn-0483.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)

# Citations

[1] [SN 0481 - Certificate Transparency](../sources/sn-0481.md)
[2] [SN 0482 - Listener Feedback #201](../sources/sn-0482.md)
[3] [SN 0483 - Let's Encrypt](../sources/sn-0483.md)
[4] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
