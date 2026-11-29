---
type: Concept
title: "Password hashing"
description: "Storing passwords using slow salted hashes such as bcrypt."
tags: [authentication, security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0995.md, ../sources/sn-0997.md, ../sources/sn-0519.md, ../sources/sn-0526.md, ../sources/sn-0528.md, ../sources/sn-0429.md, ../sources/sn-0439.md, ../sources/sn-0441.md, ../sources/sn-0304.md, ../sources/sn-0306.md, ../sources/sn-0308.md, ../sources/sn-0310.md, ../sources/sn-0311.md, ../sources/sn-0342.md, ../sources/sn-0344.md, ../sources/sn-0356.md, ../sources/sn-0357.md, ../sources/sn-0358.md, ../sources/sn-0360.md, ../sources/sn-0366.md, ../sources/sn-0373.md, ../sources/sn-0381.md, ../sources/sn-0388.md, ../sources/sn-0394.md, ../sources/sn-0396.md]
---

# Password hashing

# Summary

Meta's plaintext storage fine illustrates why; passkeys avoid server-side secrets entirely.

PagerDuty used bcrypt with salt and pepper; Ashley Madison's legacy MD5 hashes let millions of passwords be cracked.

Patreon used bcrypt but the leak still exposed donor data.

Adobe's reversible scheme contrasted with salted hashes; Yahoo's similarity message implied plaintext storage; Scrypt chaining for SQRL.

In episode 304 (June 2011) Steve proposed that websites hash passwords in the browser with JavaScript so plaintext never crosses the wire. He noted rainbow tables are only practical for short passwords, because each added character multiplies storage 95 times. A maximum password length strongly hints that a site is not hashing.

A listener tip in episode 306 (June 2011): a site that emails you your actual password during account recovery cannot be hashing it. Mt. Gox's leak that week showed 1,765 accounts stored as plain unsalted MD5, already cracked via online lookups.

In episode 308 (July 2011) a listener asked why companies don't protect all personal data. Steve said there is no technical barrier, only lack of will. Names and addresses must be encrypted rather than hashed because they need to be read back, and he expected legislation would eventually require it.

In episode 310 (July 2011) listeners objected that encrypted names and emails can't be searched. Steve described GRC's eCommerce database, encrypted at the block level with Blowfish as data is read and written, so lookups are instant and only ciphertext sits on disk, with the key derived on the fly. He agreed with a German listener that a server holding the key cannot be perfectly secure, but said encryption at rest costs almost nothing.

Episode 311 (July 2011) dissected a 13-year-old bug in crypt_blowfish, the Blowfish-based password hashing used by Openwall Linux, SUSE, ALT Linux, PHP and others. Because of C sign extension, any password byte with its high bit set erased the preceding three characters, sharply weakening those hashes. Administrators were advised to force password changes, and version 1.1 added a compatibility flag for old hashes.

Asked in 2012 about storing per-user salts beside password hashes, Steve said it is not fatal but keeping the binary salt elsewhere or encrypted makes brute forcing far harder, since ASCII password guesses alone could almost never reproduce the salted hash.

Following up in 2012, listeners pointed out that per-user salts mainly defeat precomputed rainbow tables, so storing them beside the hash is acceptable; Steve agreed that a salt is far better than none and that separate storage is just an extra layer.

Using the 2012 LinkedIn leak, Steve explained that an unsalted SHA-1 hash can be looked up in precomputed tables or brute forced at enormous speed, so weak passwords are recovered quickly; a secret per-site salt customizes the hash so precomputation is useless, and it should be stored apart from the hashes.

In 2012 Steve clarified that salting alone is not enough because fast hashes like MD5 and SHA-1 are parallelizable and pipelinable in GPUs and FPGAs. His best practice: a random per-user salt stored with the hash, a sequestered system-wide salt kept elsewhere, and thousands of PBKDF2-style iterations, with Colin Percival's memory-hard functions as the next step. eHarmony had just lost 1.5 million unsalted MD5 hashes.

In 2012 Steve clarified why a system-wide salt kept outside the database matters even with per-user salts: many breaches are SQL injection dumps of a single database without broader network access, so a sequestered salt stays secret, while per-user salts make each hash unique.

In episode 360 (2012) Steve used the Formspring breach to explain that random salts plus SHA-256 is good practice, and that bcrypt or PBKDF2 iteration adds no secrecy but multiplies brute-force time by the iteration factor, as WPA's 4,096 PBKDF2 iterations do. He recommended the CrackStation/Defuse.ca page on salted password hashing as a one-page best-practice guide.

In 2012 Steve concluded that fast hashes were never the right tool for passwords, since GPU crackers test billions of guesses per second; unsalted hashes like LinkedIn's offer little long-term protection once a database escapes.

Asked in 2012 whether the faster SHA-3 weakens password storage, Steve said no: sites should iterate the hash and can store the iteration count with it, raising it as hardware gets faster; bcrypt uses Blowfish's deliberately slow key setup and is designed to scale.

At the Passwords^12 conference in December 2012 (episode 381), Jeremy Gosney showed a Virtual OpenCL cluster of 25-GPU servers that tries 20 billion LanMan, 348 billion NTLM, 180 billion MD5 and 63 billion SHA-1 hashes per second, cracking any Windows XP LanMan password in six minutes and an 8-character NTLM password in about 5.5 hours. Steve concluded that sites storing a single SHA-1 hash are 'toast' if their database leaks, while 1,000 iterations of key derivation turn 5.5 hours into 5,500 hours.

In episode 388 (2013) Steve answered a listener who asked why strong passwords matter if a bank locks accounts after three misses: the real threat is the bank losing its hash database, after which GPU rigs can test millions of guesses per second offline. Hashes are one-way, lossy fingerprints designed to be fast, which is exactly wrong for passwords, and a random per-user salt keeps identical passwords from producing identical hashes.

In episode 394 (2013) Steve explained why Evernote's salted MD5 hashes plus an immediate service-wide reset made its stolen data nearly useless: attackers must hash dictionary guesses with the salt, if they even know it, and a per-account salt rules out precomputed lookups; resetting every password and app token invalidated the rest.

Episode 396 (2013) cited Cisco IOS's Type 4 passwords, a single unsalted SHA-256 replacing salted, 1,000-iteration MD5, as a dramatic weakening, since SHA-256 is designed for speed and parallel GPU computation.

# Related

* [Meta](../entities/meta.md)
* [Passkeys](passkeys.md)
* [PagerDuty](../entities/pagerduty.md)
* [Ashley Madison](../entities/ashley-madison.md)
* [Patreon](../entities/patreon.md)
* [Chained Scrypt (EnScrypt)](scrypt-key-derivation.md)

# Mentioned in

* [SN 0995 - uBlock Origin & Manifest V3](../sources/sn-0995.md)
* [SN 0997 - Credential Exchange Protocol](../sources/sn-0997.md)
* [SN 0519 - The Win10 Privacy Tradeoff](../sources/sn-0519.md)
* [SN 0526 - iOS Content Filters](../sources/sn-0526.md)
* [SN 0528 - Breaches & Vigilante Worms](../sources/sn-0528.md)
* [SN 0429 - "Monkey" Was 26th!](../sources/sn-0429.md)
* [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
* [SN 0441 - Password Policies](../sources/sn-0441.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0306 - Listener Feedback #120](../sources/sn-0306.md)
* [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
* [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
* [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
* [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
* [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
* [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
* [SN 0357 - Flame On!](../sources/sn-0357.md)
* [SN 0358 - Listener Feedback #146](../sources/sn-0358.md)
* [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
* [SN 0366 - Password Cracking Update: The Death of "Clever"](../sources/sn-0366.md)
* [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
* [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
* [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
* [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)

# Citations

[1] [SN 0995 - uBlock Origin & Manifest V3](../sources/sn-0995.md)
[2] [SN 0997 - Credential Exchange Protocol](../sources/sn-0997.md)
[3] [SN 0519 - The Win10 Privacy Tradeoff](../sources/sn-0519.md)
[4] [SN 0526 - iOS Content Filters](../sources/sn-0526.md)
[5] [SN 0528 - Breaches & Vigilante Worms](../sources/sn-0528.md)
[6] [SN 0429 - "Monkey" Was 26th!](../sources/sn-0429.md)
[7] [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
[8] [SN 0441 - Password Policies](../sources/sn-0441.md)
[9] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[10] [SN 0306 - Listener Feedback #120](../sources/sn-0306.md)
[11] [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
[12] [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
[13] [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
[14] [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
[15] [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
[16] [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
[17] [SN 0357 - Flame On!](../sources/sn-0357.md)
[18] [SN 0358 - Listener Feedback #146](../sources/sn-0358.md)
[19] [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
[20] [SN 0366 - Password Cracking Update: The Death of "Clever"](../sources/sn-0366.md)
[21] [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
[22] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
[23] [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
[24] [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
[25] [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
