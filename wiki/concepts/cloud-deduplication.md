---
type: Concept
title: "Cloud storage deduplication"
description: "Storing identical files or blocks once across users by hash, and the privacy and abuse issues that creates."
aliases: ["Dropship", "client-side deduplication"]
tags: [cloud, privacy, hashing, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0308.md, ../sources/sn-0318.md]
---

# Cloud storage deduplication

# Summary

Episode 308 (July 2011) explained Dropbox's deduplication. The client hashes each 4 MB block with SHA-256 and, if Dropbox already holds that block, links it to the account instead of uploading it. The reverse-engineered Dropship tool exploited this: a tiny list of block hashes could make any file appear in anyone's Dropbox without uploading it. Dropbox disabled it and sent DMCA notices. Steve noted the server-side design means deduplicated data cannot be encrypted with user-held keys.

In episode 318 (September 2011) Steve worked out how a service like Bitcasa could deduplicate data it cannot read. It indexes plaintext block hashes and distributes each block's random encryption key from an existing holder to new holders, encrypted under their public keys. The cost is that the provider knows who shares which blocks.

# Related

* [Dropbox](../entities/dropbox.md)
* [Pre-Internet encryption](pre-internet-encryption.md)

# Mentioned in

* [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
* [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)

# Citations

[1] [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
[2] [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
