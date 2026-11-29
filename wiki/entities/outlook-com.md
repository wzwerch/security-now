---
type: Entity
title: "Outlook.com"
description: "Microsoft's webmail service launched in 2012 as the successor to Hotmail."
aliases: ["Hotmail"]
entity_type: service
tags: [email, microsoft, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0363.md, ../sources/sn-0371.md]
---

# Outlook.com

# Summary

When Microsoft launched Outlook.com in 2012 it capped passwords at 16 characters, and it emerged that Hotmail had silently truncated longer ones; Steve noted that only an unhashed store cares about input length, and Microsoft said it would fix the limit.

In September 2012 Hotmail told users that Microsoft account passwords can contain up to 16 characters and that those with longer passwords should enter only the first 16, which Steve said proves the full passwords were never hashed: they were stored in plaintext or only 16 characters were hashed.

# Related

* [Microsoft](microsoft.md)
* [Password hashing](../concepts/password-hashing.md)

# Mentioned in

* [SN 0363 - Ali Baba's Cave ... and Zero-Knowledge Interactive Proofs](../sources/sn-0363.md)
* [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)

# Citations

[1] [SN 0363 - Ali Baba's Cave ... and Zero-Knowledge Interactive Proofs](../sources/sn-0363.md)
[2] [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
