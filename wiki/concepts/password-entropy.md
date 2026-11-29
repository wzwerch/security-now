---
type: Concept
title: "Password entropy"
description: "Measuring password strength in bits."
tags: [passwords]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0593.md, ../sources/sn-0594.md, ../sources/sn-0595.md, ../sources/sn-0596.md, ../sources/sn-0597.md, ../sources/sn-0302.md, ../sources/sn-0303.md, ../sources/sn-0305.md, ../sources/sn-0362.md, ../sources/sn-0366.md]
---

# Password entropy

# Summary

Bits per item equal log of dictionary size over log 2; only fully random choices are maximal (SN 595, 596).

In episode 302 (May 2011) Steve agreed that smart attackers tier their brute-force attempts. They start with lists of common passwords such as abc123, then dictionary words with simple variations, and only then search the full character space. Most real users never get past the early tiers.

In episode 303 (June 2011) Steve argued that "entropy doesn't matter" beyond a minimum. A low-entropy but long padded password such as "D0g" followed by 21 dots resists brute force better than 23 random characters. He cited statistics that 46.67 percent of passwords are all lowercase and that 123456, password and monkey top the lists from a 35-million-password leak.

A survey cited in episode 305 (June 2011) found the most common iPhone passcodes were 1234, 0000, 2580, 1111, 5555, 5683, 0852, 2222, 1212 and 1998. 2580 and 0852 are straight lines on the keypad, and years in the 1900s probably reflect birth years.

Episode 362 (2012) addressed whether knowing a minimum password length helps attackers: since each added character multiplies the search space by about 96, skipping all shorter lengths saves only about 1 percent, which the Password Haystacks page sums explicitly.

Episode 366 (2012) showed that a 12-character password drawn randomly from about 96 symbols has 96^12 (about 612.7 x 10^21) possibilities, but a capitalized eight-letter word plus four digits has only 26^8 x 10,000, which is why human patterns, not length alone, determine real strength. Steve recast Password Haystacks as a compromise for when a password manager cannot be used.

# Related

* [Password hashing](password-hashing.md)
* [Password-based key derivation](key-derivation-function.md)

# Mentioned in

* [SN 0593 - I'm Not a Robot!  (Really)](../sources/sn-0593.md)
* [SN 0594 - A Look Into PHP Malware](../sources/sn-0594.md)
* [SN 0595 - What's Up With WhatsApp?](../sources/sn-0595.md)
* [SN 0596 - Password Complexity Calculations](../sources/sn-0596.md)
* [SN 0597 - Traitors in Our Midst](../sources/sn-0597.md)
* [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
* [SN 0303 - Password Haystacks](../sources/sn-0303.md)
* [SN 0305 - Ghostery](../sources/sn-0305.md)
* [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
* [SN 0366 - Password Cracking Update: The Death of "Clever"](../sources/sn-0366.md)

# Citations

[1] [SN 0593 - I'm Not a Robot!  (Really)](../sources/sn-0593.md)
[2] [SN 0594 - A Look Into PHP Malware](../sources/sn-0594.md)
[3] [SN 0595 - What's Up With WhatsApp?](../sources/sn-0595.md)
[4] [SN 0596 - Password Complexity Calculations](../sources/sn-0596.md)
[5] [SN 0597 - Traitors in Our Midst](../sources/sn-0597.md)
[6] [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
[7] [SN 0303 - Password Haystacks](../sources/sn-0303.md)
[8] [SN 0305 - Ghostery](../sources/sn-0305.md)
[9] [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
[10] [SN 0366 - Password Cracking Update: The Death of "Clever"](../sources/sn-0366.md)
