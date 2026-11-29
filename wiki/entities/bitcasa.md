---
type: Entity
title: "Bitcasa"
description: "Cloud storage startup that offered unlimited encrypted storage through cross-user deduplication."
entity_type: service
tags: [cloud, encryption, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0318.md, ../sources/sn-0321.md]
---

# Bitcasa

# Summary

In September 2011 (episode 318) listeners asked how Bitcasa could promise unlimited cloud storage that is encrypted client-side, unreadable even under subpoena, and yet deduplicated across users. Steve sketched one way: hash each plaintext block, encrypt it with a random key, and when another user uploads the same hash, have an existing holder encrypt that block key under the newcomer's public key. He and Leo noted the weakness that authorities could upload a known file and subpoena the list of everyone sharing it.

Episode 321 explained, thanks to listeners, how Bitcasa could offer unlimited storage while being unable to read files: each file is encrypted with the hash of its own plaintext, and the hash of the ciphertext serves as a token, so identical files deduplicate across users. Steve noted this does not hide who holds a known file, and changing one metadata bit defeats the deduplication.

# Related

* [Cloud storage deduplication](../concepts/cloud-deduplication.md)
* [Pre-Internet encryption](../concepts/pre-internet-encryption.md)
* [Convergent encryption](../concepts/convergent-encryption.md)

# Mentioned in

* [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
* [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)

# Citations

[1] [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
[2] [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
