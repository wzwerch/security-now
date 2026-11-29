---
type: Concept
title: "Root certificate authority risk"
description: "Software installing its own trusted root with a recoverable key."
tags: [pki, security, tls]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1071.md, ../sources/sn-0900.md, ../sources/sn-0906.md, ../sources/sn-0911.md, ../sources/sn-0703.md, ../sources/sn-0713.md, ../sources/sn-0316.md, ../sources/sn-0319.md, ../sources/sn-0325.md, ../sources/sn-0386.md, ../sources/sn-0389.md]
---

# Root certificate authority risk

# Summary

H&R Block's embedded root private key lets anyone forge trusted certificates; Steve sketches ephemeral constrained roots.

TrustCor's removal illustrates that a trusted CA could enable TLS interception, and why root stores prune untrustworthy CAs. Fake Emsisoft code-signing certificates show signing is necessary but not sufficient.

DarkMatter's request and Mozilla's expired intermediate illustrate chain-of-trust issues.

In episode 316 (September 2011) Steve used DigiNotar to show how fragile the CA model had become. Some 600 CAs, up from about seven a decade earlier and including the Hong Kong Post Office, can sign a certificate for any domain that every browser will trust, so one compromised Dutch CA could impersonate Google worldwide.

In episode 319 (September 2011) Steve argued that the CA trust model is failing because about 600 CAs can each sign a certificate for any site and every one of them must be perfect. He called Internet trust a probably intractable problem, like terrorism, since you always have to trust someone, and surveyed notary-based alternatives such as Perspectives and Convergence.

In 2011 Steve repeated that browsers trust more than 600 certificate authorities and that every one must do a perfect job for the system to work, recalling his shock when the list grew from about a dozen names like VeriSign and Thawte. SANS editors added that the system trusts corporations simply because they claim to be trustworthy.

Episode 386 (2013) called the trust anchor the Achilles heel of the SSL system after TurkTrust's mistaken intermediate certificates came to light, and Steve recalled discovering years earlier that browsers had gone from a handful of trusted CAs to hundreds, including the Hong Kong Post Office.

In episode 389 (2013) Steve explained that Firefox has its own NSS library and root store, while IE and, according to Google's Root Security Policy, Chrome use the operating system's root store, so new CAs must ask Microsoft, Apple, Linux distributions and Android for inclusion.

# Related

* [H&R Block](../entities/h-r-block.md)
* [Code signing](code-signing.md)
* [TrustCor](../entities/trustcor.md)
* [Mozilla / Firefox](../entities/mozilla.md)
* [DarkMatter](../entities/darkmatter.md)

# Mentioned in

* [SN 1071 - Bucketsquatting](../sources/sn-1071.md)
* [SN 0900 - LastPass Again](../sources/sn-0900.md)
* [SN 0906 - The Rule of Two](../sources/sn-0906.md)
* [SN 0911 - A Clever Regurgitator](../sources/sn-0911.md)
* [SN 0703 - Out in the Wild](../sources/sn-0703.md)
* [SN 0713 - Post-Coinhive Cryptojacking](../sources/sn-0713.md)
* [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
* [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
* [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
* [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
* [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)

# Citations

[1] [SN 1071 - Bucketsquatting](../sources/sn-1071.md)
[2] [SN 0900 - LastPass Again](../sources/sn-0900.md)
[3] [SN 0906 - The Rule of Two](../sources/sn-0906.md)
[4] [SN 0911 - A Clever Regurgitator](../sources/sn-0911.md)
[5] [SN 0703 - Out in the Wild](../sources/sn-0703.md)
[6] [SN 0713 - Post-Coinhive Cryptojacking](../sources/sn-0713.md)
[7] [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
[8] [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
[9] [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
[10] [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
[11] [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)
