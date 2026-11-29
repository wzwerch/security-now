---
type: Concept
title: "Full-disk encryption"
description: "Encrypting entire storage so wiped keys leave noise."
tags: [encryption, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0505.md, ../sources/sn-0511.md, ../sources/sn-0528.md, ../sources/sn-0533.md, ../sources/sn-0536.md, ../sources/sn-0379.md, ../sources/sn-0381.md, ../sources/sn-0385.md, ../sources/sn-0399.md]
---

# Full-disk encryption

# Summary

Advice for phones and SSD warranty returns; hardware assist matters for speed.

Covered via Android Marshmallow's hardware-backed default, TrueCrypt/VeraCrypt, and the point that disk encryption uses tweakable ciphers resistant to known-plaintext attacks.

After an unencrypted, password-protected laptop with personal data was stolen on October 31, 2012, NASA's second such theft that year, NASA barred removing computers from its facilities without whole-disk encryption by November 21 and required encryption on all laptops by December 21; a 2011 theft had exposed International Space Station command algorithms. Steve noted a boot password does nothing once the drive is moved to another machine.

In episode 381 (2012) Steve said cascading two ciphers is equivalent to a longer key and mainly helps if one cipher is broken, since 256 bits is already ample and the password is usually the weak point. Asked whether full-disk encryption is worth it, he reported no measurable slowdown with TrueCrypt and noted that without it anyone can mount a stolen drive in another computer.

In episode 385 (2013) Steve explained that TrueCrypt, PGP whole-disk encryption and self-encrypting drives encrypt the disk with a high-quality random master key and store that key encrypted under the user's password, a level of indirection that allows password changes and lets PGP offer a second decryption key by storing a second wrapped copy; more passwords mean more ways in, but no change to the underlying security.

In episode 399 (2013) Steve called VUDU's stolen hard drives the best possible case study for whole-drive encryption: with TrueCrypt, the physical theft would have had zero impact.

# Related

* [Authenticated encryption](authenticated-encryption.md)
* [VeraCrypt](../entities/veracrypt.md)

# Mentioned in

* [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
* [SN 0511 - Listener Feedback #214](../sources/sn-0511.md)
* [SN 0528 - Breaches & Vigilante Worms](../sources/sn-0528.md)
* [SN 0533 - Listener Feedback #222](../sources/sn-0533.md)
* [SN 0536 - Listener Feedback #224](../sources/sn-0536.md)
* [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
* [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
* [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)

# Citations

[1] [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
[2] [SN 0511 - Listener Feedback #214](../sources/sn-0511.md)
[3] [SN 0528 - Breaches & Vigilante Worms](../sources/sn-0528.md)
[4] [SN 0533 - Listener Feedback #222](../sources/sn-0533.md)
[5] [SN 0536 - Listener Feedback #224](../sources/sn-0536.md)
[6] [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
[7] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
[8] [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
[9] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
