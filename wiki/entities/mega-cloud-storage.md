---
type: Entity
title: "MEGA"
description: "Encrypted cloud storage whose Chrome extension was trojaned."
aliases: ["MEGA Chrome extension"]
entity_type: service
tags: [extension, supply-chain]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0680.md, ../sources/sn-0419.md, ../sources/sn-0390.md]
---

# MEGA

# Summary

On September 4, 2018 an attacker used MEGA's Chrome Web Store account to publish a malicious extension update for about four hours that stole credentials and cryptocurrency keys.

Announced plans for encrypted email to fill Lavabit's gap.

In February 2013 (episode 390) Steve reviewed Mega's launch, rushed out on the anniversary of the Megaupload raid with a browser-only JavaScript client its developers admitted was their first JavaScript project. Problems: convergent encryption for deduplication leaks who stores identical files; weak browser randomness; 'Remember me' stores the master key unencrypted; CDN-served scripts are 'verified' with CBC-MAC, which is forgeable for variable-length files; passwords are stretched with 16,384 rounds of unsalted, fixed-key AES, enabling precomputed lookup tables; and confirmation emails carry the hashed password and encrypted master key. He agreed with SpiderOak: treat anything uploaded so far as unsafe and start over with a strong password once fixes are confirmed.

# Related

* [Chrome Web Store](chrome-web-store.md)
* [Browser extension security](../concepts/browser-extension-security.md)

# Mentioned in

* [SN 680 - Exploits & Updates](../sources/sn-0680.md)
* [SN 0419 - Listener Feedback #174](../sources/sn-0419.md)
* [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)

# Citations

[1] [SN 680 - Exploits & Updates](../sources/sn-0680.md)
[2] [SN 0419 - Listener Feedback #174](../sources/sn-0419.md)
[3] [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
