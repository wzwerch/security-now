---
type: Entity
title: "Convergence"
description: "Moxie Marlinspike's Firefox add-on implementing notary-based certificate validation as an alternative to certificate authorities."
aliases: ["convergence.io"]
entity_type: software
tags: [certificates, tls, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0319.md, ../sources/sn-0320.md]
---

# Convergence

# Summary

In episode 319 (September 2011) Steve explained Moxie Marlinspike's Convergence (convergence.io), a Firefox add-on from his Black Hat talk that replaces CA validation with notaries the user chooses. It offers trust agility (choose and revise your notaries), anyone can run a notary, consensus among several notaries can be required, it works with existing certificates, self-signed warnings disappear, and there is a mode to shield the user's IP from notaries. Steve saw it as the most mature alternative and especially valuable for making self-signed SSL painless.

Episode 320 read the Chrome team's "Why Not Convergence?" post: since 99.99 percent of users never change defaults, Google would end up running the notaries, which amounts to Chrome phoning home for certificate validation, and captive portals and internal servers stay unsolved. Steve added that Convergence cannot work inside corporate networks that block outbound UDP or vouch for intranet servers, and likened Moxie's two-notary relay, which hides the queried domain from the first notary, to a one-layer onion.

# Related

* [Moxie Marlinspike](moxie-marlinspike.md)
* [Perspectives Project](perspectives-project.md)
* [Root certificate authority risk](../concepts/root-certificate-authority.md)
* [Web PKI and certificate authority trust](../concepts/web-pki.md)

# Mentioned in

* [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
* [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)

# Citations

[1] [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
[2] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
