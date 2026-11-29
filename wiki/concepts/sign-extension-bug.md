---
type: Concept
title: "Sign extension bug"
description: "Errors caused when a signed narrow value is implicitly widened, copying its sign bit into the upper bits."
aliases: ["crypt_blowfish bug", "signed char bug"]
tags: [secure-coding, c-language, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0311.md, ../sources/sn-0312.md]
---

# Sign extension bug

# Summary

In episode 311 (July 2011) Steve used the crypt_blowfish bug to show how subtle coding errors hide. The loop shifted a 32-bit word left eight bits and ORed in each password byte. Because C's char is signed by default, a byte with its high bit set was sign-extended to 0xFFFFFFxx, overwriting the three previous characters with ones. A single (unsigned char) cast fixed it. Steve explained two's complement first and argued that code must be tested and watched in a debugger, not just read, noting that in assembler zero or sign extension (MOVZX or MOVSX) must be chosen explicitly.

Listener follow-ups in episode 312 (August 2011): ASCII is 7-bit, but crypt_blowfish took 8-bit input, so the bug was real. Bruce Schneier's site preserves a 1996 message describing the very same Blowfish sign-extension bug and both fixes. A compiler veteran explained that early Bell Labs C compilers preserved sign while ANSI and Borland chose to preserve value, so signed and unsigned behavior varied across compilers and versions and old code could break when recompiled.

# Related

* [Integer overflow](integer-overflow.md)
* [Password hashing](password-hashing.md)
* [Blowfish](blowfish.md)

# Mentioned in

* [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
* [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)

# Citations

[1] [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
[2] [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
