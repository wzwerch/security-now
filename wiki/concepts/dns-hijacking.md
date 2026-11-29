---
type: Concept
title: "DNS and domain hijacking"
description: "Altering DNS records via compromised accounts to redirect traffic and obtain certificates."
aliases: ["Sitting Ducks"]
tags: [dns]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0987.md, ../sources/sn-0994.md, ../sources/sn-0878.md, ../sources/sn-0703.md, ../sources/sn-0711.md, ../sources/sn-0699.md, ../sources/sn-0354.md]
---

# DNS and domain hijacking

# Summary

Sitting Ducks lets attackers claim lame-delegated domains; Ether.fi lost registrar control for three hours; Steve urges MFA at the registrar.

A capability of the ZuoRAT router implant; with a certificate it can defeat TLS warnings.

Sea Turtle compromised registrars to redirect victims; ICANN urged DNSSEC.

SN 699 covered the Iran-linked campaign and CISA's emergency directive requiring audits, MFA and certificate transparency monitoring; automated Let's Encrypt issuance makes DNS the weak link.

Episode 354 (2012) explained that DNSChanger hijacked DNS at the machine or router level, which is worse than poisoning one server, since every lookup on the network could be answered by attackers; half a million machines were still pointed at the seized servers months later.

# Related

* [Certificate revocation (CRLite)](certificate-revocation.md)
* [ZuoRAT](../entities/zuorat.md)
* [Sea Turtle](../entities/sea-turtle.md)
* [ICANN](../entities/icann.md)
* [Let's Encrypt](../entities/lets-encrypt.md)
* [Certificate Transparency](certificate-transparency.md)
* [CISA](../entities/cisa.md)

# Mentioned in

* [SN 0987 - Rethinking Revocation](../sources/sn-0987.md)
* [SN 0994 - Recall's Re-Rollout](../sources/sn-0994.md)
* [SN 0878 - The ZuoRAT](../sources/sn-0878.md)
* [SN 0703 - Out in the Wild](../sources/sn-0703.md)
* [SN 0711 - DNSpionage](../sources/sn-0711.md)
* [SN 699 - Browser Extension Security](../sources/sn-0699.md)
* [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)

# Citations

[1] [SN 0987 - Rethinking Revocation](../sources/sn-0987.md)
[2] [SN 0994 - Recall's Re-Rollout](../sources/sn-0994.md)
[3] [SN 0878 - The ZuoRAT](../sources/sn-0878.md)
[4] [SN 0703 - Out in the Wild](../sources/sn-0703.md)
[5] [SN 0711 - DNSpionage](../sources/sn-0711.md)
[6] [SN 699 - Browser Extension Security](../sources/sn-0699.md)
[7] [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)
