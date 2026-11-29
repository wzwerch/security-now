---
type: Entity
title: "GoDaddy"
description: "Registrar and hosting company with a multi-year undetected compromise."
entity_type: organization
tags: [breach, certificate-authority, hosting, pki]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0911.md, ../sources/sn-0706.md, ../sources/sn-0595.md, ../sources/sn-0312.md, ../sources/sn-0314.md, ../sources/sn-0333.md, ../sources/sn-0344.md, ../sources/sn-0369.md, ../sources/sn-0380.md]
---

# GoDaddy

# Summary

An SEC filing in February 2023 linked incidents from March 2020, September-November 2021 and December 2022 to one unidentified actor who stole source code and credentials and planted redirecting malware on cPanel hosting servers. Steve infers incomplete clean-up after the first breach.

GoDaddy had to replace about 1.8 million certificates with 63-bit serial numbers and said it could not do so within seven days.

A coding change in 2016 let GoDaddy's domain validation accept 404 pages echoing the challenge code, yielding thousands of improperly validated certificates; Steve praises its response (SN 595).

In episode 312 (August 2011) a GoDaddy social media staffer pointed out that its EV certificates cost 99.99 dollars. Steve replied that the expensive certificates he'd criticized were VeriSign's, and that he and Leo had sworn off GoDaddy after it tried, without his authorization, to charge his card for a renewal he could not decline. A PayPal one-time card number blocked the charge.

A listener in episode 314 (August 2011) reported that GoDaddy's 99.99 dollar EV certificate is a first-year price. The client was automatically charged 250 dollars at renewal, and avoiding that meant going through validation again, which reinforced Steve's switch to DigiCert.

In December 2011 upwards of 70,000 domains left GoDaddy in protest of its support for SOPA, and GoDaddy backpedaled; Leo said GoDaddy had helped craft the bill, and Steve recalled GoDaddy trying to auto-renew a domain he had declined, foiled because he had paid with a PayPal one-time card number.

In March 2012 the Wikimedia Foundation completed moving its domain portfolio away from GoDaddy, saying GoDaddy's initial support for SOPA reaffirmed its decision.

On September 10, 2012 GoDaddy's DNS servers, website and mail went dark for about six hours, taking down hosted sites and MX records. Someone claiming to be from Anonymous took credit, but interim CEO Scott Wagner said it was not a hack or DDoS but internal network events that corrupted router data tables; Steve was struck by how long that took to fix.

In November 2012 (episode 380) GoDaddy acknowledged that spear phishers impersonating GoDaddy had hijacked customer accounts and changed their hosted DNS records, sending visitors of those sites to servers running the Cool Exploit Kit, which installed Reveton ransomware; GoDaddy reset the passwords and restored the records.

# Related

* [Post-breach clean-up](../concepts/incident-response-cleanup.md)
* [EJBCA](ejbca.md)
* [Domain validation bypass](../concepts/domain-validation-bypass.md)

# Mentioned in

* [SN 0911 - A Clever Regurgitator](../sources/sn-0911.md)
* [SN 0706 - Open Source eVoting](../sources/sn-0706.md)
* [SN 0595 - What's Up With WhatsApp?](../sources/sn-0595.md)
* [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
* [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
* [SN 0333 - Holiday Science Fiction Special Edition](../sources/sn-0333.md)
* [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
* [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)

# Citations

[1] [SN 0911 - A Clever Regurgitator](../sources/sn-0911.md)
[2] [SN 0706 - Open Source eVoting](../sources/sn-0706.md)
[3] [SN 0595 - What's Up With WhatsApp?](../sources/sn-0595.md)
[4] [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
[5] [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
[6] [SN 0333 - Holiday Science Fiction Special Edition](../sources/sn-0333.md)
[7] [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
[8] [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
[9] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
