---
type: Entity
title: "Mozilla / Firefox"
description: "Maker of Firefox; also runs privacy research such as the Privacy Not Included reviews."
aliases: ["Firefox"]
entity_type: organization
tags: [browser, browsers, privacy, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1012.md, ../sources/sn-1021.md, ../sources/sn-1022.md, ../sources/sn-1034.md, ../sources/sn-1051.md, ../sources/sn-1069.md, ../sources/sn-1077.md, ../sources/sn-1080.md, ../sources/sn-0900.md, ../sources/sn-0906.md, ../sources/sn-0910.md, ../sources/sn-0930.md, ../sources/sn-0939.md, ../sources/sn-0947.md, ../sources/sn-0950.md, ../sources/sn-0986.md, ../sources/sn-0989.md, ../sources/sn-0995.md, ../sources/sn-0996.md, ../sources/sn-0999.md, ../sources/sn-0703.md, ../sources/sn-0705.md, ../sources/sn-0707.md, ../sources/sn-0711.md, ../sources/sn-0713.md, ../sources/sn-0716.md, ../sources/sn-0718.md, ../sources/sn-0720.md, ../sources/sn-0722.md, ../sources/sn-0723.md, ../sources/sn-0724.md, ../sources/sn-0732.md, ../sources/sn-0734.md, ../sources/sn-0736.md, ../sources/sn-0737.md, ../sources/sn-0739.md, ../sources/sn-0740.md, ../sources/sn-0759.md, ../sources/sn-0765.md, ../sources/sn-0770.md, ../sources/sn-0621.md, ../sources/sn-0623.md, ../sources/sn-0645.md, ../sources/sn-0646.md, ../sources/sn-0656.md, ../sources/sn-0658.md, ../sources/sn-0665.md, ../sources/sn-0678.md, ../sources/sn-0679.md, ../sources/sn-0685.md, ../sources/sn-0500.md, ../sources/sn-0502.md, ../sources/sn-0506.md, ../sources/sn-0509.md, ../sources/sn-0511.md, ../sources/sn-0512.md, ../sources/sn-0513.md, ../sources/sn-0533.md, ../sources/sn-0536.md, ../sources/sn-0537.md, ../sources/sn-0449.md, ../sources/sn-0454.md, ../sources/sn-0456.md, ../sources/sn-0475.md, ../sources/sn-0480.md, ../sources/sn-0482.md, ../sources/sn-0317.md]
---

# Mozilla / Firefox

# Summary

Episodes track Firefox 135 (CRLite rollout, PDF editing, AI sidebar), Firefox 137 tab groups and the address-bar calculator; Steve uses Firefox with uBlock Origin and Privacy Badger.

Supports XSLT removal, launched paid Firefox support for organizations, collaborated with Anthropic and opposes Chrome's Prompt API.

Mozilla distrusted TrustCor's roots in December 2022, followed by Microsoft, Chrome and Android. Steve also moved to Firefox as main browser.

Cited for the Cure53-audited Mastodon flaw, Firefox features, and the 2023 report finding every reviewed car brand fails on privacy.

Mozilla wrote its own open letter against Article 45 with Cloudflare, ISRG and others.

Mozilla developed CRLite (cascading Bloom filters), keeps supporting Manifest V2 in Firefox, patched an exploited animation-timeline zero-day in 25 hours, and drew criticism for its add-on review process which led uBlock Origin Lite to leave Firefox.

Mozilla's policy debates in 2019 covered DarkMatter, Australia's TOLA law, Windows root store use, letterboxing, and a banned-obfuscation rule for add-ons.

Mozilla shipped Firefox 67 with tracker, cryptominer and fingerprinter blocking, defended DNS-over-HTTPS against UK ISP criticism, distrusted DarkMatter's certificates and explored a Tor mode add-on.

Led the staged DoH rollout via Cloudflare, rebutted Comcast's lobbying, announced Firefox Private Network and OpenPGP in Thunderbird, and hardened internal about: pages.

Mozilla appeared for the Firefox Private Relay email alias service, reversing TLS 1.0/1.1 removal for COVID-19 sites and the DoH rollout that overloaded providers.

Firefox Quantum performance work and Firefox Send; trust policy actions against WoSign.

Mozilla proposed requiring secure contexts for new web features and, with Cloudflare, piloted encrypted DNS in Firefox.

Mozilla added DoH support and tracking-protection options.

Mozilla tracked sites still using Symantec-chained certificates and announced default tracker blocking and cross-site cookie stripping for Firefox, plus the joint TLS 1.0/1.1 deprecation.

Mozilla followed Google on CNNIC, added opportunistic encryption, planned to deprecate plain HTTP, disabled RC4, shipped tracking protection and joined the WebAssembly effort.

Episodes covered Firefox 42 private-browsing tracking protection, the end of its advertising Tiles experiment, the Focus content blocker for iOS and SHA-1 deprecation plans.

Sponsored new-tab tiles and libpkix work.

Decided in 2014 to support DRM video through an Adobe plugin in a sandbox.

Lost about 5 percent of downloads when mozilla.org switched to SHA-256 certificates, and co-founded Let's Encrypt.

In September 2011 (episode 317) Mozilla permanently removed DigiNotar from its trusted root program. Its stated reasons were DigiNotar's failure to notify (including about certificates for addons.mozilla.org), the unknown scope since an intermediate had issued certificates without proper logging, and confirmed attacks in the wild. It also withdrew the exemption for Dutch government PKIoverheid certificates once the Dutch government rescinded its assessment.

# Related

* [Certificate revocation (CRLite)](../concepts/certificate-revocation.md)
* [Thunderbird / Thunderbird Pro](thunderbird.md)
* [Firefox](firefox.md)
* [XSLT removal](../concepts/xslt.md)
* [TrustCor](trustcor.md)
* [Root certificate authority risk](../concepts/root-certificate-authority.md)
* [eIDAS Article 45 (QWACs)](../concepts/eidas-article-45.md)
* [uBlock Origin](ublock-origin.md)
* [CRLite](../concepts/crlite.md)
* [DarkMatter](darkmatter.md)
* [DNS over HTTPS](../concepts/dns-over-https.md)
* [Cloudflare](cloudflare.md)
* [NextDNS](nextdns.md)
* [Firefox Send](firefox-send.md)
* [Secure contexts](../concepts/secure-contexts.md)
* [Tracking protection](../concepts/tracking-protection.md)
* [Opportunistic encryption](../concepts/opportunistic-encryption.md)
* [WebAssembly](../concepts/webassembly.md)
* [Ad blocking](../concepts/ad-blocking.md)
* [SHA-1 collision attacks](../concepts/sha-1-collision-attacks.md)
* [DRM and Encrypted Media Extensions](../concepts/drm-and-eme.md)
* [Adobe](adobe.md)
* [Let's Encrypt](lets-encrypt.md)

# Mentioned in

* [SN 1012 - Hiding School Cyberattacks](../sources/sn-1012.md)
* [SN 1021 - Device Bound Session Credentials](../sources/sn-1021.md)
* [SN 1022 - Windows Sandbox](../sources/sn-1022.md)
* [SN 1034 - Introduction to Zero-Knowledge Proofs](../sources/sn-1034.md)
* [SN 1051 - Amazon Sues Perplexity](../sources/sn-1051.md)
* [SN 1069 - You can't hide from LLMs](../sources/sn-1069.md)
* [SN 1077 - A Browser AI API?](../sources/sn-1077.md)
* [SN 1080 - Vulnerability Debt Repayment](../sources/sn-1080.md)
* [SN 0900 - LastPass Again](../sources/sn-0900.md)
* [SN 0906 - The Rule of Two](../sources/sn-0906.md)
* [SN 0910 - Ascon](../sources/sn-0910.md)
* [SN 0930 - Rowhammer Indelible Fingerprinting](../sources/sn-0930.md)
* [SN 0939 - LastMess](../sources/sn-0939.md)
* [SN 0947 - Article 45](../sources/sn-0947.md)
* [SN 0950 - Leo Turns 67](../sources/sn-0950.md)
* [SN 0986 - How Revoking!](../sources/sn-0986.md)
* [SN 0989 - Cascading Bloom Filters](../sources/sn-0989.md)
* [SN 0995 - uBlock Origin & Manifest V3](../sources/sn-0995.md)
* [SN 0996 - BIMI (Up Scotty)](../sources/sn-0996.md)
* [SN 0999 - AI Vulnerability Discovery](../sources/sn-0999.md)
* [SN 0703 - Out in the Wild](../sources/sn-0703.md)
* [SN 0705 - Spoiler](../sources/sn-0705.md)
* [SN 0707 - Tesla, Pwned](../sources/sn-0707.md)
* [SN 0711 - DNSpionage](../sources/sn-0711.md)
* [SN 0713 - Post-Coinhive Cryptojacking](../sources/sn-0713.md)
* [SN 0716 - RDP:  Really Do Patch](../sources/sn-0716.md)
* [SN 0718 - Update Exim Now!](../sources/sn-0718.md)
* [SN 0720 - Bug Bounty Business](../sources/sn-0720.md)
* [SN 0722 - Gem Hack & Ghost Protocol](../sources/sn-0722.md)
* [SN 0723 - Encrypting DNS](../sources/sn-0723.md)
* [SN 0724 - Hide Your RDP Now!](../sources/sn-0724.md)
* [SN 0732 - Simjacking](../sources/sn-0732.md)
* [SN 0734 - The Joy of Sync](../sources/sn-0734.md)
* [SN 0736 - CheckM8](../sources/sn-0736.md)
* [SN 0737 - Biometric Mess](../sources/sn-0737.md)
* [SN 0739 - BlueKeep and DoH](../sources/sn-0739.md)
* [SN 0740 - Credential Delegation](../sources/sn-0740.md)
* [SN 0759 - TRRespass](../sources/sn-0759.md)
* [SN 0765 - An Authoritarian Internet?](../sources/sn-0765.md)
* [SN 0770 - Zoom's E2EE Debacle](../sources/sn-0770.md)
* [SN 621 - Crypto Tension](../sources/sn-0621.md)
* [SN 623 - Inching Forward](../sources/sn-0623.md)
* [SN 645 - The Speculation Meltdown](../sources/sn-0645.md)
* [SN 646 - The InSpectre](../sources/sn-0646.md)
* [SN 656 - TLS v1.3](../sources/sn-0656.md)
* [SN 658 - Deprecating TLS 1.0 & 1.1](../sources/sn-0658.md)
* [SN 665 - VPNFilter](../sources/sn-0665.md)
* [SN 678 - Never a Dull Moment](../sources/sn-0678.md)
* [SN 679 - SonarSnoop](../sources/sn-0679.md)
* [SN 685 - Good Samaritans?](../sources/sn-0685.md)
* [SN 0500 - Windows Secure Boot](../sources/sn-0500.md)
* [SN 0502 - The TrueCrypt Audit](../sources/sn-0502.md)
* [SN 0506 - Law Enforcement Backdoors](../sources/sn-0506.md)
* [SN 0509 - LOGJAM:  Imperfect Forward Secrecy](../sources/sn-0509.md)
* [SN 0511 - Listener Feedback #214](../sources/sn-0511.md)
* [SN 0512 - Mozilla's Tracking Protection](../sources/sn-0512.md)
* [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
* [SN 0533 - Listener Feedback #222](../sources/sn-0533.md)
* [SN 0536 - Listener Feedback #224](../sources/sn-0536.md)
* [SN 0537 - A Mega News Week](../sources/sn-0537.md)
* [SN 0449 - Listener Feedback #185](../sources/sn-0449.md)
* [SN 0454 - Certificate Revocation Part 2](../sources/sn-0454.md)
* [SN 0456 - Harvesting Entropy](../sources/sn-0456.md)
* [SN 0475 - Shocked by the Shell](../sources/sn-0475.md)
* [SN 0480 - Listener Feedback #200](../sources/sn-0480.md)
* [SN 0482 - Listener Feedback #201](../sources/sn-0482.md)
* [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)

# Citations

[1] [SN 1012 - Hiding School Cyberattacks](../sources/sn-1012.md)
[2] [SN 1021 - Device Bound Session Credentials](../sources/sn-1021.md)
[3] [SN 1022 - Windows Sandbox](../sources/sn-1022.md)
[4] [SN 1034 - Introduction to Zero-Knowledge Proofs](../sources/sn-1034.md)
[5] [SN 1051 - Amazon Sues Perplexity](../sources/sn-1051.md)
[6] [SN 1069 - You can't hide from LLMs](../sources/sn-1069.md)
[7] [SN 1077 - A Browser AI API?](../sources/sn-1077.md)
[8] [SN 1080 - Vulnerability Debt Repayment](../sources/sn-1080.md)
[9] [SN 0900 - LastPass Again](../sources/sn-0900.md)
[10] [SN 0906 - The Rule of Two](../sources/sn-0906.md)
[11] [SN 0910 - Ascon](../sources/sn-0910.md)
[12] [SN 0930 - Rowhammer Indelible Fingerprinting](../sources/sn-0930.md)
[13] [SN 0939 - LastMess](../sources/sn-0939.md)
[14] [SN 0947 - Article 45](../sources/sn-0947.md)
[15] [SN 0950 - Leo Turns 67](../sources/sn-0950.md)
[16] [SN 0986 - How Revoking!](../sources/sn-0986.md)
[17] [SN 0989 - Cascading Bloom Filters](../sources/sn-0989.md)
[18] [SN 0995 - uBlock Origin & Manifest V3](../sources/sn-0995.md)
[19] [SN 0996 - BIMI (Up Scotty)](../sources/sn-0996.md)
[20] [SN 0999 - AI Vulnerability Discovery](../sources/sn-0999.md)
[21] [SN 0703 - Out in the Wild](../sources/sn-0703.md)
[22] [SN 0705 - Spoiler](../sources/sn-0705.md)
[23] [SN 0707 - Tesla, Pwned](../sources/sn-0707.md)
[24] [SN 0711 - DNSpionage](../sources/sn-0711.md)
[25] [SN 0713 - Post-Coinhive Cryptojacking](../sources/sn-0713.md)
[26] [SN 0716 - RDP:  Really Do Patch](../sources/sn-0716.md)
[27] [SN 0718 - Update Exim Now!](../sources/sn-0718.md)
[28] [SN 0720 - Bug Bounty Business](../sources/sn-0720.md)
[29] [SN 0722 - Gem Hack & Ghost Protocol](../sources/sn-0722.md)
[30] [SN 0723 - Encrypting DNS](../sources/sn-0723.md)
[31] [SN 0724 - Hide Your RDP Now!](../sources/sn-0724.md)
[32] [SN 0732 - Simjacking](../sources/sn-0732.md)
[33] [SN 0734 - The Joy of Sync](../sources/sn-0734.md)
[34] [SN 0736 - CheckM8](../sources/sn-0736.md)
[35] [SN 0737 - Biometric Mess](../sources/sn-0737.md)
[36] [SN 0739 - BlueKeep and DoH](../sources/sn-0739.md)
[37] [SN 0740 - Credential Delegation](../sources/sn-0740.md)
[38] [SN 0759 - TRRespass](../sources/sn-0759.md)
[39] [SN 0765 - An Authoritarian Internet?](../sources/sn-0765.md)
[40] [SN 0770 - Zoom's E2EE Debacle](../sources/sn-0770.md)
[41] [SN 621 - Crypto Tension](../sources/sn-0621.md)
[42] [SN 623 - Inching Forward](../sources/sn-0623.md)
[43] [SN 645 - The Speculation Meltdown](../sources/sn-0645.md)
[44] [SN 646 - The InSpectre](../sources/sn-0646.md)
[45] [SN 656 - TLS v1.3](../sources/sn-0656.md)
[46] [SN 658 - Deprecating TLS 1.0 & 1.1](../sources/sn-0658.md)
[47] [SN 665 - VPNFilter](../sources/sn-0665.md)
[48] [SN 678 - Never a Dull Moment](../sources/sn-0678.md)
[49] [SN 679 - SonarSnoop](../sources/sn-0679.md)
[50] [SN 685 - Good Samaritans?](../sources/sn-0685.md)
[51] [SN 0500 - Windows Secure Boot](../sources/sn-0500.md)
[52] [SN 0502 - The TrueCrypt Audit](../sources/sn-0502.md)
[53] [SN 0506 - Law Enforcement Backdoors](../sources/sn-0506.md)
[54] [SN 0509 - LOGJAM:  Imperfect Forward Secrecy](../sources/sn-0509.md)
[55] [SN 0511 - Listener Feedback #214](../sources/sn-0511.md)
[56] [SN 0512 - Mozilla's Tracking Protection](../sources/sn-0512.md)
[57] [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
[58] [SN 0533 - Listener Feedback #222](../sources/sn-0533.md)
[59] [SN 0536 - Listener Feedback #224](../sources/sn-0536.md)
[60] [SN 0537 - A Mega News Week](../sources/sn-0537.md)
[61] [SN 0449 - Listener Feedback #185](../sources/sn-0449.md)
[62] [SN 0454 - Certificate Revocation Part 2](../sources/sn-0454.md)
[63] [SN 0456 - Harvesting Entropy](../sources/sn-0456.md)
[64] [SN 0475 - Shocked by the Shell](../sources/sn-0475.md)
[65] [SN 0480 - Listener Feedback #200](../sources/sn-0480.md)
[66] [SN 0482 - Listener Feedback #201](../sources/sn-0482.md)
[67] [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
