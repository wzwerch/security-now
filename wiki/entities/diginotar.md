---
type: Entity
title: "DigiNotar"
description: "Dutch certificate authority whose 2011 compromise led to its bankruptcy."
entity_type: organization
tags: [certificates, breach, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0316.md, ../sources/sn-0317.md, ../sources/sn-0319.md, ../sources/sn-0325.md]
---

# DigiNotar

# Summary

In September 2011 (episode 316) a fraudulent *.google.com certificate signed by the Dutch CA DigiNotar, part of VASCO and heavily used by the Dutch government, was found in the wild. Microsoft removed its roots from Windows, and Chromium blacklisted the DigiNotar Root, Cyber and Services 1024 CA keys and 257 certificate serial numbers. Firefox 6.0.1 refused certificates issued during a specific time window. Steve read the code changes as proof that much more than one certificate had been issued, and early claims of Iranian use were still unverified.

Episode 317 (September 2011) reported Fox-IT's findings. Intruders held administrative rights on DigiNotar servers from June 17 to July 22, 2011, and DigiNotar detected them on July 19 but told no one. 534 fraudulent certificates were issued, covering Google, Microsoft, Mozilla, Skype, Twitter, WordPress and even *.*.com. A *.google.com certificate was used against about 300,000 IP addresses, 99 percent in Iran, until its August 29 revocation. Mozilla, then Microsoft, removed all DigiNotar roots, including the Dutch government PKIoverheid CA, and Steve expected the company to go out of business.

In September 2011 (episode 319) DigiNotar, owned by VASCO Data Security and the main certificate provider for Dutch government domains, filed for bankruptcy. Steve called it a fantastic outcome: a CA that browsers stop trusting has no business left, and the lesson would push every other CA's board to fund security. He stressed that DigiNotar's weeks of silence, as much as its weak password and SQL injection exposure, sealed its fate.

By November 2011 DigiNotar, whose systems had been protected by ridiculously weak passwords, was bankrupt after its compromise, which Steve cited as proof that a CA's brand is essential and fragile.

# Related

* [Root certificate authority risk](../concepts/root-certificate-authority.md)
* [Comodo](comodo.md)
* [Fox-IT](fox-it.md)
* [Certificate revocation (CRLite)](../concepts/certificate-revocation.md)

# Mentioned in

* [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
* [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
* [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
* [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)

# Citations

[1] [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
[2] [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
[3] [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
[4] [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
