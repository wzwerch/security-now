---
type: Entity
title: "Openwall"
description: "Open source security project behind Openwall Linux, crypt_blowfish and John the Ripper."
aliases: ["Openwall Linux", "OWL", "John the Ripper"]
entity_type: organization
tags: [open-source, passwords, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0311.md]
---

# Openwall

# Summary

Openwall's crypt_blowfish, covered in episode 311 (July 2011), had carried a sign extension bug since about 1998 that reduced the strength of passwords containing bytes with the high bit set. It was found when John the Ripper's results didn't match expectations, and was fixed in version 1.1 with a flag to keep validating old hashes.

# Related

* [Sign extension bug](../concepts/sign-extension-bug.md)

# Mentioned in

* [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)

# Citations

[1] [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
