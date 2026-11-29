---
type: Concept
title: "RSA key length"
description: "1024 versus 2048-bit keys."
tags: [rsa, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0406.md, ../sources/sn-0411.md, ../sources/sn-0412.md, ../sources/sn-0338.md, ../sources/sn-0340.md, ../sources/sn-0342.md, ../sources/sn-0344.md, ../sources/sn-0346.md, ../sources/sn-0348.md, ../sources/sn-0357.md, ../sources/sn-0362.md, ../sources/sn-0374.md]
---

# RSA key length

# Summary

Estimated million-dollar break machine; Google and Facebook migration.

In February 2012 Steve explained why a rainbow table of primes cannot threaten public-key crypto: primes are far more plentiful than intuition suggests, which he saw firsthand when his code spat out safe primes (2P+1 where P is a Sophie Germain prime) while searching for a 21-bit one for Off The Grid's PRNG, and there are too many 1024-bit primes ever to tabulate.

In 2012 Thawte announced it would soon stop issuing 1024-bit certificates. Steve explained in episode 340 that 512- and 768-bit RSA moduli had been factored, that 1024 bits was expected to follow eventually, that EV certificates already required 2048 bits, and that he expected 4096-bit keys before long.

In episode 342 (2012) Steve explained why not everyone jumps to 4096-bit keys: doubling RSA from 1024 to 2048 bits costs 5 to 30 times more computation, which historically made sites use HTTPS only for login. He expected faster multicore machines and SSL session reuse to absorb the cost.

In March 2012 Steve explained why keys of 4096 or 8192 bits are not routinely used: each doubling costs about five times more computation, so 8192 bits would be about 125 times costlier than 1024, a real burden on smartcards and busy SSL servers, for security far beyond what is needed. A listener added that RSA is used only in the handshake and SSL session caching avoids repeating it.

In 2012 a listener called ever-longer keys security theater once brute force is infeasible, since attackers target weaker links like buggy software and phishing. Steve agreed but added future-proofing, citing the NSA archiving old traffic: 128-bit keys suffice for session data in motion and 256 bits for data at rest.

Answering a 2012 listener, Steve explained that SSL uses both large asymmetric server keys (1024 or 2048 bits) and much shorter symmetric session keys, so the familiar "128-bit SSL" label describes only the session cipher.

In June 2012 Microsoft announced a Windows update that would treat any certificate with an RSA key shorter than 1024 bits as invalid, even if currently valid and signed by a trusted CA, which Steve welcomed while warning it would break some forgotten systems.

Episode 362 (2012) noted that EV certificates already required 2048-bit RSA keys and that Microsoft would remove support for RSA keys shorter than 1024 bits, from XP SP3 on, in August 2012.

Episode 374 (2012) noted that most websites still used 1024-bit RSA, which remained strong, while EV certificates moved to 2048 bits; 160-bit ECC gives the equivalent of 1024-bit RSA.

# Mentioned in

* [SN 0406 - Chatting Off the Record With OTR](../sources/sn-0406.md)
* [SN 0411 - Listener Feedback #171](../sources/sn-0411.md)
* [SN 0412 - SSL & Perfect Forward Secrecy](../sources/sn-0412.md)
* [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
* [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
* [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
* [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
* [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
* [SN 0357 - Flame On!](../sources/sn-0357.md)
* [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
* [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)

# Citations

[1] [SN 0406 - Chatting Off the Record With OTR](../sources/sn-0406.md)
[2] [SN 0411 - Listener Feedback #171](../sources/sn-0411.md)
[3] [SN 0412 - SSL & Perfect Forward Secrecy](../sources/sn-0412.md)
[4] [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
[5] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
[6] [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
[7] [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
[8] [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
[9] [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
[10] [SN 0357 - Flame On!](../sources/sn-0357.md)
[11] [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
[12] [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)
