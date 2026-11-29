---
type: Entity
title: "Formspring"
description: "Social Q&A site that lost about 420,000 salted password hashes in 2012."
entity_type: service
tags: [password-breach, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0360.md]
---

# Formspring

# Summary

In July 2012 Formspring discovered about 420,000 of its password hashes posted to a security forum after an attacker moved from a development server into a production database. The hashes were salted SHA-256; Formspring switched to bcrypt and forced all users to reset passwords, which Steve considered a responsible response.

# Related

* [Password hashing](../concepts/password-hashing.md)

# Mentioned in

* [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)

# Citations

[1] [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
