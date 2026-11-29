---
type: Entity
title: "Certificate Patrol"
description: "Firefox add-on that caches site certificates and warns when they change."
entity_type: software
tags: [certificates, firefox, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0300.md, ../sources/sn-0304.md, ../sources/sn-0308.md, ../sources/sn-0311.md, ../sources/sn-0331.md]
---

# Certificate Patrol

# Summary

In episode 300 (May 2011) Steve said he was still using and liking the Firefox add-on Certificate Patrol. It caches each site's certificate and warns, with a side-by-side comparison, when a certificate or its issuing CA changes, so it would catch a man-in-the-middle even with a validly signed certificate.

In June 2011 (episode 304) Certificate Patrol gave Steve his first real alert, "Certificate exchanged," when docs.google.com replaced a 28-day-old certificate with a 13-day-old one. He praised its side-by-side comparison as exactly what would expose a man-in-the-middle by an employer, school or government.

In July 2011 (episode 308) Certificate Patrol raised its strongest alert yet for Steve, "Certificate exchanged, reason to worry!", when GitHub switched from a GoDaddy *.github.com certificate to a DigiCert High Assurance EV certificate for github.com. It flagged the early replacement, the host name change and the change of CA.

In July 2011 (episode 311), after upgrading to Firefox 5, Steve found Certificate Patrol suddenly noisy. He recommended turning off popups for newly accepted certificates and for wildcard certificates matching new host names, keeping popups for certificate changes, and optionally storing certificates in Private Browsing mode, at some privacy cost.

In December 2011 Steve suspected that a record drop in SpinRite sales after GRC switched from VeriSign to DigiCert was caused by listeners running Certificate Patrol in Firefox, as he had urged, since its scariest warning is that a site's certificate issuer has changed, exactly what a fraudulent certificate would look like; he added a banner explaining the change.

# Related

* [Man-in-the-middle attack](../concepts/man-in-the-middle-attack.md)
* [Certificate pinning](../concepts/certificate-pinning.md)
* [Firefox](firefox.md)

# Mentioned in

* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
* [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
* [SN 0331 - Mega Security News Update](../sources/sn-0331.md)

# Citations

[1] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[2] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[3] [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
[4] [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
[5] [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
