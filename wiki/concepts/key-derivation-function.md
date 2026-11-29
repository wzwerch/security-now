---
type: Concept
title: "Password-based key derivation"
description: "Slowing guessing of master passwords."
aliases: ["PBKDF2", "EnScrypt"]
tags: [cryptography]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0624.md, ../sources/sn-0625.md, ../sources/sn-0300.md, ../sources/sn-0301.md, ../sources/sn-0380.md, ../sources/sn-0381.md, ../sources/sn-0388.md, ../sources/sn-0390.md]
---

# Password-based key derivation

# Summary

ElcomSoft's rates show iteration counts matter; Steve contrasts SQRL's memory-hard EnScrypt at one guess per five seconds.

In episode 300 (May 2011) Steve explained password stretching as hashing many times rather than once, so each brute-force guess costs as many hashes as the iteration count. WPA salts with the access point's SSID and iterates 4,096 times, and LastPass was talking about 100,000 iterations.

In episode 301 (May 2011) Steve noted that GPUs, already used for Bitcoin mining, compute SHA-256 very fast. He explained that LastPass's planned 100,000 iterations would slow every brute-force guess by the same factor.

Episode 380 described CloudBerry Backup's key derivation: the password is run through 1,000 iterations of HMAC-SHA1 with an 8-byte random salt per file, slowing guessing and giving every file a unique key even under the same password.

In episode 381 (2012), after record GPU cracking speeds, Steve stressed that thousands of iterations of password-based key derivation are increasingly important, noting that iOS and LastPass use it and that older LastPass accounts had to raise their iteration count manually.

Episode 388 (2013) explained PBKDF2's salt and thousands of iterations, which force attackers to repeat the work for each guess, but showed its weakness: the iterations can be unrolled into a pipeline of hardware hash units, a hundred per wafer, that outputs results as fast as a single hash once full, so iterative stretching alone does not scale against hardware.

In episode 390 (2013) Steve criticized Mega's password stretching: 16,384 rounds of AES under one fixed key shared by all users, with no salt, fast on hardware AES instructions, so attackers can precompute a reverse lookup table of common passwords; bcrypt's slow Blowfish key setup or a salted function would have been appropriate.

# Related

* [Password managers and TOTP storage](password-managers.md)

# Mentioned in

* [SN 624 - Twelve and Counting](../sources/sn-0624.md)
* [SN 625 - Security Politics](../sources/sn-0625.md)
* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0301 - Going Random, Part 2 of 2](../sources/sn-0301.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
* [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
* [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)

# Citations

[1] [SN 624 - Twelve and Counting](../sources/sn-0624.md)
[2] [SN 625 - Security Politics](../sources/sn-0625.md)
[3] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[4] [SN 0301 - Going Random, Part 2 of 2](../sources/sn-0301.md)
[5] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
[6] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
[7] [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
[8] [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
