---
type: Concept
title: "iOS data protection classes"
description: "Four file-key protection levels."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0447.md, ../sources/sn-0350.md]
---

# iOS data protection classes

# Summary

Complete, Unless Open, Until First Authentication and No Protection, with per-file keys and effaceable storage.

In 2012 Steve relayed a TidBITS article: an iOS device has full data protection only if its Passcode Lock screen says "Data protection is enabled." Devices whose passcode was set under iOS 3 and then upgraded may lack it, and the fix is to remove the passcode, back up to iTunes, restore with the summary-screen Restore button, and re-enable the passcode; many security professionals in one audience were caught out.

# Related

* [iOS Secure Enclave](ios-secure-enclave.md)

# Mentioned in

* [SN 0447 - iOS Security Part 2](../sources/sn-0447.md)
* [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)

# Citations

[1] [SN 0447 - iOS Security Part 2](../sources/sn-0447.md)
[2] [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
