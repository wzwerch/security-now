---
type: Entity
title: "TrueCrypt"
description: "Open-source whole-disk encryption tool abandoned by its anonymous authors in 2014."
entity_type: software
tags: [audit, encryption, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0502.md, ../sources/sn-0503.md, ../sources/sn-0504.md, ../sources/sn-0505.md, ../sources/sn-0507.md, ../sources/sn-0513.md, ../sources/sn-0553.md, ../sources/sn-0554.md, ../sources/sn-0582.md, ../sources/sn-0417.md, ../sources/sn-0419.md, ../sources/sn-0420.md, ../sources/sn-0423.md, ../sources/sn-0426.md, ../sources/sn-0428.md, ../sources/sn-0429.md, ../sources/sn-0430.md, ../sources/sn-0439.md, ../sources/sn-0440.md, ../sources/sn-0441.md, ../sources/sn-0451.md, ../sources/sn-0458.md, ../sources/sn-0461.md, ../sources/sn-0464.md, ../sources/sn-0304.md, ../sources/sn-0309.md, ../sources/sn-0310.md, ../sources/sn-0312.md, ../sources/sn-0322.md, ../sources/sn-0336.md, ../sources/sn-0338.md, ../sources/sn-0342.md, ../sources/sn-0344.md, ../sources/sn-0350.md, ../sources/sn-0351.md, ../sources/sn-0354.md, ../sources/sn-0360.md, ../sources/sn-0377.md, ../sources/sn-0379.md, ../sources/sn-0385.md, ../sources/sn-0391.md]
---

# TrueCrypt

# Summary

TrueCrypt was the popular volume encryption program whose developers abruptly shut down the project. A crowdfunded audit found no backdoor and four minor issues. Steve kept using the final 7.1a release, hosted an archive and hashes, and discussed forks, an OS X installer version bug, and keyfile behaviour.

A 2016 feature linked E4M's author to later TrueCrypt; Steve still prefers TrueCrypt 7.1a over VeraCrypt, which he said has long unlock times, and uses BitLocker on laptops.

VeraCrypt's audit showed several old TrueCrypt weaknesses, including weak key-derivation iteration counts, CRC-32 use and kernel driver issues. Steve advised new users to use VeraCrypt, which also supports UEFI.

Steve prefers it over BitLocker; hoax slides claimed backdoors; a public audit fundraiser began (426).

Community audit crowd-funding passed its goal; does not protect against ransomware on a mounted drive; key size and chained ciphers explained; audit progress tracked by IsTrueCryptAuditedYet.

Phase 1 audit found no backdoor but weak code quality.

SN 458 analysed the sudden 'not secure' notice and neutered 7.2 release; Steve concluded the anonymous developers retired, kept using 7.1a and archived it; an audit continued. SN 461 notes one passphrase can protect several volumes because each has its own random key.

In June 2011 (episode 304) listeners noted that Microsoft's bootable rootkit scanner could not examine TrueCrypt whole-disk-encrypted drives, which look like random noise from outside. Steve said the only workaround was to decrypt, scan and re-encrypt.

In episode 309 (July 2011) Steve contrasted TrueCrypt's benign use of the master boot record and the rest of the first track, where it prompts for the password and hooks INT 13 to decrypt the boot partition, with rootkits that use the same space maliciously.

In July 2011 (episode 310) Steve noted that TrueCrypt was asking for donations, aiming for 150,000 dollars and having raised about 10,000, and encouraged users of the free whole-drive encryption tool to contribute.

In episode 312 (August 2011) Steve endorsed a listener's approach of keeping sensitive data in a TrueCrypt file container on a drive backed up by Carbonite. Since TrueCrypt's ciphertext changes only in the sectors that change, incremental backups stay small.

In 2011 Steve noted that TrueCrypt lets users cascade several ciphers, such as AES, Blowfish and triple DES, so one broken cipher would not expose the data; he saw no point in more than two and measured no slowdown from TrueCrypt on CPUs with AES instructions. Tom Merritt also pointed to TrueCrypt hidden volumes as protection against customs inspections.

In January 2012 Steve explained TrueCrypt's warning about wear-leveling devices: encrypting an SSD that already holds sensitive data may leave the old plaintext in physically remapped blocks, so install TrueCrypt on a blank SSD before storing data. He also argued AES-256 is almost certainly secure and governments cannot stop TrueCrypt, though protocol or implementation mistakes always remain possible.

In February 2012 a listener suggested replacing TrueCrypt's boot prompt with text like "Missing ntoskrnl.exe" so an encrypted laptop looks broken rather than taunting; Steve liked the idea while noting forensic examiners would still recognize a TrueCrypt boot sector.

The Eleventh Circuit's February 2012 Fifth Amendment ruling turned partly on TrueCrypt: because it shows random characters for both files and empty space, the government could not know what, if anything, the encrypted drives contained.

A 2012 listener asked whether opening a document stored in a TrueCrypt volume leaks it; Steve confirmed that editors like Word write unencrypted temp files to disk and suggested a RAM-only viewer such as Notepad, while noting that paging can still push memory to disk.

In 2012 a listener suggested storing a large TrueCrypt container in Dropbox for TNO cloud storage; Steve noted Dropbox syncs only changed 4MB blocks of large files, so after the slow initial upload only modified regions are sent, though the container is fixed size and may need unmounting before it syncs.

Comparing approaches in 2012, Steve called a TrueCrypt container stored in the cloud perhaps the ultimate TNO, since nothing about its contents is visible, but noted it is fixed-size, costs its full size even when empty, and must be dismounted because TrueCrypt holds the file exclusively; he prefers file-by-file encryption that grows and shrinks despite leaking some metadata.

In 2012 Steve confirmed that cascading independent ciphers with unrelated keys, an option TrueCrypt offers, multiplies strength, but said he uses AES-256 alone because it is already enough and TrueCrypt accelerates it with Intel's AES instructions. He also noted TrueCrypt's open source code lets anyone examine it.

Asked in 2012 about rumored government backdoors in Symantec PGP Whole Disk Encryption, Steve dismissed the claim as forum noise but recommended TrueCrypt as open-source, cross-platform full-disk encryption that has "nailed it."

In 2012 Steve used TrueCrypt's well-documented header as the example of how a brute-forcer tests candidate keys: decrypt only the first block and check whether it looks like a valid header before going further.

In 2012 Steve explained TrueCrypt's cascaded ciphers (such as AES-Twofish), which encrypt with independent 256-bit keys so a breakthrough against one cipher still leaves the other; they make brute force about 2^256 times harder, but the realistic weakness remains a weak password used against the volume header.

In episode 385 (2013) Steve reassured listeners that ElcomSoft's decryptor had not broken TrueCrypt; it only extracts keys from memory, and TrueCrypt's option to wipe cached passwords and keys before sleep or hibernation defeats the hibernation-file route.

In episode 391 (2013) Steve said TrueCrypt full-disk encryption works the same on SSDs as on hard drives, and that he uses it; to avoid plaintext lingering in spared-out blocks, encrypt the empty drive first, then restore an image of the system onto it.

# Related

* [VeraCrypt](veracrypt.md)
* [Matthew Green](matthew-green.md)
* [BitLocker](bitlocker.md)
* [OSTIF](ostif.md)
* [Quarkslab](quarkslab.md)
* [iSEC Partners](isec-partners.md)
* [Open Crypto Audit Project](open-crypto-audit-project.md)
* [Full-disk encryption](../concepts/full-disk-encryption.md)

# Mentioned in

* [SN 0502 - The TrueCrypt Audit](../sources/sn-0502.md)
* [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
* [SN 0504 - Great Firewalls & Cannons](../sources/sn-0504.md)
* [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
* [SN 0507 - Listener Feedback #212](../sources/sn-0507.md)
* [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
* [SN 0553 - Too Much News](../sources/sn-0553.md)
* [SN 0554 - Listener Feedback #231](../sources/sn-0554.md)
* [SN 0582 - Listener Feedback #241](../sources/sn-0582.md)
* [SN 0417 - Listener Feedback #173](../sources/sn-0417.md)
* [SN 0419 - Listener Feedback #174](../sources/sn-0419.md)
* [SN 0420 - Bitmessage](../sources/sn-0420.md)
* [SN 0423 - Fingerprint Biometrics](../sources/sn-0423.md)
* [SN 0426 - SQRL: Anti-Phishing & Revocation](../sources/sn-0426.md)
* [SN 0428 - Listener Feedback #177](../sources/sn-0428.md)
* [SN 0429 - "Monkey" Was 26th!](../sources/sn-0429.md)
* [SN 0430 - Listener Feedback #178](../sources/sn-0430.md)
* [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
* [SN 0440 - Listener Feedback #182](../sources/sn-0440.md)
* [SN 0441 - Password Policies](../sources/sn-0441.md)
* [SN 0451 - TrueCrypt & Heartbleed Part 2](../sources/sn-0451.md)
* [SN 0458 - TrueCrypt: WTF?](../sources/sn-0458.md)
* [SN 0461 - Listener Feedback #190](../sources/sn-0461.md)
* [SN 0464 - Listener Feedback #192](../sources/sn-0464.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)
* [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
* [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
* [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
* [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)
* [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
* [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
* [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
* [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
* [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
* [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)
* [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
* [SN 0377 - Listener Feedback #154](../sources/sn-0377.md)
* [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
* [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
* [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)

# Citations

[1] [SN 0502 - The TrueCrypt Audit](../sources/sn-0502.md)
[2] [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
[3] [SN 0504 - Great Firewalls & Cannons](../sources/sn-0504.md)
[4] [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
[5] [SN 0507 - Listener Feedback #212](../sources/sn-0507.md)
[6] [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
[7] [SN 0553 - Too Much News](../sources/sn-0553.md)
[8] [SN 0554 - Listener Feedback #231](../sources/sn-0554.md)
[9] [SN 0582 - Listener Feedback #241](../sources/sn-0582.md)
[10] [SN 0417 - Listener Feedback #173](../sources/sn-0417.md)
[11] [SN 0419 - Listener Feedback #174](../sources/sn-0419.md)
[12] [SN 0420 - Bitmessage](../sources/sn-0420.md)
[13] [SN 0423 - Fingerprint Biometrics](../sources/sn-0423.md)
[14] [SN 0426 - SQRL: Anti-Phishing & Revocation](../sources/sn-0426.md)
[15] [SN 0428 - Listener Feedback #177](../sources/sn-0428.md)
[16] [SN 0429 - "Monkey" Was 26th!](../sources/sn-0429.md)
[17] [SN 0430 - Listener Feedback #178](../sources/sn-0430.md)
[18] [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
[19] [SN 0440 - Listener Feedback #182](../sources/sn-0440.md)
[20] [SN 0441 - Password Policies](../sources/sn-0441.md)
[21] [SN 0451 - TrueCrypt & Heartbleed Part 2](../sources/sn-0451.md)
[22] [SN 0458 - TrueCrypt: WTF?](../sources/sn-0458.md)
[23] [SN 0461 - Listener Feedback #190](../sources/sn-0461.md)
[24] [SN 0464 - Listener Feedback #192](../sources/sn-0464.md)
[25] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[26] [SN 0309 - How the Internet Works, Part 1](../sources/sn-0309.md)
[27] [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
[28] [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
[29] [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
[30] [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)
[31] [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
[32] [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
[33] [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
[34] [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
[35] [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
[36] [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)
[37] [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
[38] [SN 0377 - Listener Feedback #154](../sources/sn-0377.md)
[39] [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
[40] [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
[41] [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
