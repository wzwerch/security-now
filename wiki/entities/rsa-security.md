---
type: Entity
title: "RSA Security"
description: "Crypto vendor whose BSAFE toolkit reportedly defaulted to Dual_EC_DRBG."
aliases: ["RSA"]
entity_type: organization
tags: [crypto-vendor]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0539.md, ../sources/sn-0423.md, ../sources/sn-0433.md, ../sources/sn-0437.md, ../sources/sn-0438.md, ../sources/sn-0449.md, ../sources/sn-0303.md, ../sources/sn-0304.md, ../sources/sn-0324.md, ../sources/sn-0373.md]
---

# RSA Security

# Summary

Episode 539 recalls the allegation that RSA was paid by the NSA to make the weak generator its default.

Revealed that its BSAFE toolkits defaulted to Dual_EC_DRBG.

Reuters reported RSA took 10 million dollars from the NSA to make Dual_EC_DRBG the default in BSAFE; speakers boycotted its 2014 conference, with Steve showing his old BSAFE copy and release notes.

Its BSAFE products default to Dual EC and implement the NSA-requested Extended Random TLS extension.

In episode 303 (June 2011) Steve reported that Lockheed Martin and L-3 Communications confirmed attacks using compromised SecurID credentials. That confirmed his view that the token seed keys stolen from RSA were what mattered, and that RSA's advice short of replacing tokens was weak.

In June 2011 (episode 304) RSA admitted that the SecurID seed keys had been compromised, as Steve had concluded in his March 17 blog post. Chairman Art Coviello offered security monitoring or token replacement for virtually every customer, about 40 million tokens, and Northrop Grumman was reported as another attacked defense contractor.

In October 2011 Brian Krebs published a list showing that more than 760 other organizations, including 20 percent of the U.S. Fortune 100, had networks phoning home to the more than 300 command-and-control servers, mostly near Beijing, used in the advanced persistent threat attack on RSA. Steve cautioned that the servers' location did not prove Chinese attribution.

In October 2012 RSA's cybercrime team publicized underground plans for the Gozi Prinimalka attack on 30 US banks, and RSA also announced distributed credential protection, which splits stored credentials across multiple servers, possibly on different operating systems, re-randomizing the split over time.

# Related

* [Dual EC DRBG and Extended Random](../concepts/dual-ec-drbg.md)
* [NSA](nsa.md)

# Mentioned in

* [SN 0539 - Listener Feedback #226](../sources/sn-0539.md)
* [SN 0423 - Fingerprint Biometrics](../sources/sn-0423.md)
* [SN 0433 - BULLRUN: Breaking SSL](../sources/sn-0433.md)
* [SN 0437 - New Year's News Catch-Up](../sources/sn-0437.md)
* [SN 0438 - NSA's ANT: What We've Learned](../sources/sn-0438.md)
* [SN 0449 - Listener Feedback #185](../sources/sn-0449.md)
* [SN 0303 - Password Haystacks](../sources/sn-0303.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
* [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)

# Citations

[1] [SN 0539 - Listener Feedback #226](../sources/sn-0539.md)
[2] [SN 0423 - Fingerprint Biometrics](../sources/sn-0423.md)
[3] [SN 0433 - BULLRUN: Breaking SSL](../sources/sn-0433.md)
[4] [SN 0437 - New Year's News Catch-Up](../sources/sn-0437.md)
[5] [SN 0438 - NSA's ANT: What We've Learned](../sources/sn-0438.md)
[6] [SN 0449 - Listener Feedback #185](../sources/sn-0449.md)
[7] [SN 0303 - Password Haystacks](../sources/sn-0303.md)
[8] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[9] [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
[10] [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
