---
type: Concept
title: "iMessage key directory trust"
description: "Apple's directory could add a key."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0448.md, ../sources/sn-0449.md, ../sources/sn-0399.md]
---

# iMessage key directory trust

# Summary

iMessage crypto is sound but Apple supplies public keys, so users cannot detect an added device key.

In April 2013 (episode 399) Steve and Leo discussed CNET's misreading of a DEA memo as showing iMessage is unbreakable. Bruce Schneier noted it only meant carrier wiretaps miss iMessages, that end-to-end encryption is easy but Apple never documented its protocol, and the real question is whether Apple holds copies of the keys; since Apple stores messages for offline devices and can recover account passwords, Leo argued it does. A Mac reverse-engineering had found a complex certificate-laden protocol.

# Related

* [Threema](../entities/threema.md)

# Mentioned in

* [SN 0448 - iOS Security Part 3](../sources/sn-0448.md)
* [SN 0449 - Listener Feedback #185](../sources/sn-0449.md)
* [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)

# Citations

[1] [SN 0448 - iOS Security Part 3](../sources/sn-0448.md)
[2] [SN 0449 - Listener Feedback #185](../sources/sn-0449.md)
[3] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
