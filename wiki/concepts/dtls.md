---
type: Concept
title: "DTLS"
description: "Datagram Transport Layer Security, TLS adapted for UDP."
aliases: ["Datagram Transport Layer Security"]
tags: [tls, cryptography, networking, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0379.md, ../sources/sn-0380.md, ../sources/sn-0383.md]
---

# DTLS

# Summary

In November 2012 a listener asked about an optional Windows 7 update adding Datagram Transport Layer Security; Steve described DTLS as TLS for UDP datagrams, giving lightweight protocols like DNS privacy and authentication without connection setup, and scheduled it as the next episode's topic.

Episode 380 (November 2012) explained DTLS, designed in 2006 by Nagendra Modadugu and Eric Rescorla to give UDP traffic such as VoIP and gaming the authentication and privacy of TLS. They reused OpenSSL's roughly 240,000 lines and added only about 7,000, adding handshake fields for fragmentation, sequencing and retransmission plus a little per-packet context, so lost or reordered datagrams are tolerated afterwards. RFC 4347 was replaced by RFC 6347 (DTLS 1.2, numbered to match TLS 1.2), and DTLS ships in OpenSSL, CyaSSL, GnuTLS and Microsoft's SChannel.

In episode 383 a listener asked why DTLS does not negotiate TLS over TCP and then move the key to UDP. Steve explained that load balancers may send the TCP and UDP flows to different servers and applications cannot choose matching ports, and suggested instead a TCP mode that turns off reliability once the connection is set up.

# Related

* [DNSCrypt](dnscrypt.md)
* [OpenSSL](../entities/openssl.md)
* [Schannel](../entities/schannel.md)
* [GnuTLS](../entities/gnutls.md)
* [Eric Rescorla](../entities/eric-rescorla.md)

# Mentioned in

* [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
* [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)

# Citations

[1] [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
[2] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
[3] [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
