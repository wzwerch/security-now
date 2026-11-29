---
type: Concept
title: "Convergent encryption"
description: "Encrypting a file with a key derived from its own hash so identical files produce identical ciphertext and can be deduplicated."
aliases: ["Hash-keyed encryption"]
tags: [encryption, cloud-storage, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0321.md, ../sources/sn-0390.md]
---

# Convergent encryption

# Summary

In 2011 Steve called convergent encryption beautiful crypto: hash a file's plaintext with SHA-256 to get an AES-256 key, encrypt the file with it, and hash the ciphertext to get a token, so only someone holding the identical file can derive the key. It enables deduplication of encrypted files but lets anyone holding a file, such as a rights holder, prove who else has it.

In episode 390 (2013) Steve explained that Mega deduplicates with convergent encryption: each file is encrypted under a key derived from its own hash, so identical files produce identical ciphertext and only one copy is stored. This leaks information, since anyone holding a file, such as a movie studio, can learn whether others stored it, and a reference count could be subpoenaed. Steve noted modern analyses find only about 0.1 percent savings for typical cloud data, so heavy dedup suggests many identical large files, and that changing a single bit in a file defeats the match.

# Related

* [Bitcasa](../entities/bitcasa.md)
* [MEGA](../entities/mega-cloud-storage.md)
* [Trust No One (TNO) encryption](trust-no-one-encryption.md)

# Mentioned in

* [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
* [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)

# Citations

[1] [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
[2] [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
