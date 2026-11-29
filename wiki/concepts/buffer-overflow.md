---
type: Concept
title: "Buffer overflow"
description: "Writing past a buffer, often overwriting stack return addresses."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0513.md, ../sources/sn-0340.md]
---

# Buffer overflow

# Summary

Steve explains why mixing data and return addresses on the stack turns crashes into exploits.

Episode 340 used the 2012 pcAnywhere flaw as a textbook stack buffer overflow: an overlong username copied into a 264-byte buffer overwrites the saved return address, and even with a non-executable stack attackers can reuse existing code to take control.

# Related

* [Integer overflow](integer-overflow.md)

# Mentioned in

* [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)

# Citations

[1] [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
[2] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
