---
type: Concept
title: "Blowfish"
description: "Bruce Schneier's 1993 64-bit block cipher with a deliberately slow key setup."
tags: [cryptography, ciphers, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0310.md, ../sources/sn-0311.md, ../sources/sn-0347.md]
---

# Blowfish

# Summary

In episode 310 (July 2011) Steve said GRC's eCommerce database uses Blowfish, "a very fast and secure cipher", to encrypt each block as it is written to and read from disk.

In episode 311 (July 2011) Steve described crypt_blowfish, a public-domain Blowfish-based password hashing library used across Linux distributions and PHP. A 13-year-old sign extension bug was found in it.

In 2012 Steve described Blowfish, designed by Bruce Schneier in 1993: it has withstood attack but its 64-bit block is now considered too small, and its deliberately expensive key setup, preprocessing about 4KB, slows brute-force guessing, which is why OpenBSD uses it. SplashID Safe undermined its use of Blowfish by encrypting the master password under a fixed built-in key, while mSecure used it well.

# Related

* [Bruce Schneier](../entities/bruce-schneier.md)
* [PBKDF2](pbkdf2.md)

# Mentioned in

* [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
* [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
* [SN 0347 - iOS Password Mis-Managers](../sources/sn-0347.md)

# Citations

[1] [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
[2] [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
[3] [SN 0347 - iOS Password Mis-Managers](../sources/sn-0347.md)
