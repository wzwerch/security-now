---
type: Concept
title: "Secure erase"
description: "Firmware-level drive wipe."
aliases: ["ATA Secure Erase"]
tags: [security-now, storage]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0472.md, ../sources/sn-0480.md, ../sources/sn-0342.md, ../sources/sn-0348.md, ../sources/sn-0385.md]
---

# Secure erase

# Summary

Enhanced variant reaches hidden areas; wear levelling complicates SSDs, so encrypt first.

In 2012 Steve called the need to overwrite drives 35 times an urban legend from Peter Gutmann's 1996 paper on old MFM and RLL drives; modern drives transform data through several encoding stages, so two passes of pseudorandom data suffice. His planned Beyond Recall wipe in a future SpinRite would also address protected areas and relocated sectors.

Asked in 2012 whether secure deletion is needed on a FileVault-encrypted Mac, Steve said yes: the operating system sees decrypted data, so ordinarily deleted files and temp-file debris remain recoverable by anyone who obtains the key.

Episode 385 (2013) noted that the ATA committee added a low-level wipe command because overwriting a drive cannot reach sectors that were spared out of service but still hold data; manufacturers were slow to implement it.

# Mentioned in

* [SN 0472 - Listener Feedback #196](../sources/sn-0472.md)
* [SN 0480 - Listener Feedback #200](../sources/sn-0480.md)
* [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
* [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
* [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)

# Citations

[1] [SN 0472 - Listener Feedback #196](../sources/sn-0472.md)
[2] [SN 0480 - Listener Feedback #200](../sources/sn-0480.md)
[3] [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
[4] [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
[5] [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
